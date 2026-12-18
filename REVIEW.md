# Code Review: Agent Worker Execution Service

**Reviewer:** Varun Kumar (`varunk04122001@gmail.com`)
**Date:** 2026-12-18

I traced the full request lifecycle from `src/http/server.ts` down through `src/permissions.ts`, `src/runtime/workerRuntime.ts`, `src/runtime/scheduler.ts`, and `src/db/postgresClient.ts`.

The module split is solid: `DatabaseClient` isolates SQL, `HttpToolClient` isolates external HTTP calls, and `withBackoff` in `src/runtime/retry.ts` is clean. Before this handles real customer traffic across multiple worker nodes, there are several tenant-isolation bugs and worker concurrency races we need to fix first.

---

## 1. Security and Data Integrity Findings

### 1.1 Cross-tenant worker hijacking and stale permission checks (`src/permissions.ts`, `src/runtime/workerRuntime.ts`)

`authorizeWorkerAction()` (`src/permissions.ts`, lines 13 to 41) loads the worker and checks three things: worker exists, worker is not disabled, and workspace exists. It never checks whether the worker actually belongs to that workspace (`worker.workspaceId === workspaceId`).

**Concrete attack:**
Company A (`ws-acme`) sends `POST /v1/tasks`:
```json
{
  "workspaceId": "ws-acme",
  "workerId": "worker-from-beta-corp",
  "action": "docs.read"
}
```
Both records exist in Postgres, and Beta Corp's worker is enabled with `"docs.read"`. `authorizeWorkerAction()` returns `{ allowed: true }`. Company A runs actions through Company B's worker identity and scopes, and `audit_logs` records misleading tenant attribution.

There is also a second gap: the JSDoc in `src/permissions.ts` says authorization runs before enqueue and again before execution, but `processNextQueuedTask()` (`src/runtime/workerRuntime.ts`, line 79) never calls `authorizeWorkerAction()` before `tool.call()`. Disabling a worker while its task sits in `QUEUED` does not stop that task from running.

**Fix:**
1. Verify ownership in `authorizeWorkerAction()`:
   ```ts
   if (worker.workspaceId !== workspaceId) {
     return { allowed: false, reason: "worker_workspace_mismatch" };
   }
   ```
2. Query workers with `WHERE id = $1 AND workspace_id = $2`.
3. Re-run `authorizeWorkerAction()` right after claiming a task in `processNextQueuedTask()`. If it was revoked, mark the task `FAILED` and write an audit log with `outcome: "denied"`.

---

### 1.2 Substring scope check (`action.includes(scope)`) allows permission bypass (`src/permissions.ts`)

Line 34 checks permissions with `worker.allowedScopes.some((scope) => action.includes(scope))`.

**Why it breaks:**
A worker restricted to `"read"` also passes `"read_and_delete_workspace"` and `"admin.wipe?source=read"`. Worse, if `allowedScopes` contains an empty string `""`, `"anything".includes("")` evaluates to `true` in JavaScript and grants access to every action.

**Fix:**
Use exact matching (or structured `resource:verb` matching) and strip empty scopes:
```ts
const scopes = new Set(worker.allowedScopes.map((s) => s.trim()).filter(Boolean));
const [resource] = action.split(":");
const hasScope = scopes.has(action) || (resource ? scopes.has(`${resource}:*`) : false);
```

---

### 1.3 Unscoped `idempotencyKey` leaks tasks across workspaces and collides on empty keys (`src/db/postgresClient.ts`, `src/http/server.ts`)

`findTaskByIdempotencyKey()` (`src/db/postgresClient.ts`, lines 65 to 71) queries `WHERE idempotency_key = $1 LIMIT 1` without `workspace_id`, and `submitTask()` (`src/runtime/workerRuntime.ts`, lines 40 to 43) returns `existing` directly to the HTTP caller. There are two failure modes:

1. **Cross-tenant data leak:** Company A creates a task with `idempotencyKey: "nightly-sync"`. Later, Company B sends `"nightly-sync"`. `submitTask()` finds Company A's row and returns Company A's `TaskRecord` (`input`, `result`, `error`, `workspaceId`) to Company B.
2. **Empty-string collision:** `src/http/server.ts` line 41 defaults missing keys to `""` (`String(body.idempotencyKey ?? "")`). The first caller who omits `idempotencyKey` inserts a row with `idempotency_key = ""`. Every subsequent caller across *any* workspace who omits `idempotencyKey` gets that first task back instead of queueing their own work.

**Fix:**
- Scope lookups and constraints per tenant: `WHERE workspace_id = $1 AND idempotency_key = $2`, backed by `UNIQUE (workspace_id, idempotency_key)`.
- Reject empty `idempotencyKey` values with HTTP `400` (or generate a `randomUUID()` if optional).
- Hash `(workerId, action, input)` alongside the key and return `409 Conflict` if the same key is reused with different parameters.

---

### 1.4 Missing HTTP auth, weak JWT fallback, and cross-tenant IDOR (`src/http/server.ts`, `src/config.ts`)

`config.ts` line 14 defines `jwtSecret` (defaulting to `"dev-secret"`), yet `buildServer()` (`src/http/server.ts`, lines 29 to 62) never reads or verifies an `Authorization` header or API key:
- Anyone who reaches port `8080` can submit tasks for any `workspaceId` and `workerId` via `POST /v1/tasks`.
- `GET /v1/tasks/:id` (line 49) calls `db.getTask(taskMatch[1])` with no workspace filter. Knowing or guessing a `taskId` exposes another tenant's task payload and output.
- Defaulting `jwtSecret` to `"dev-secret"` means a missing env var in production silently lets attackers forge tokens.

**Fix:**
Add auth middleware on all routes, derive `workspaceId` strictly from the verified token (never from the JSON body), scope `getTask(workspaceId, taskId)` with `WHERE id = $1 AND workspace_id = $2`, and fail startup immediately if `JWT_SECRET` or `DATABASE_URL` is unset outside local dev.

---

### 1.5 Unvalidated JSON payloads and missing tenant context in `HttpToolClient` (`src/http/server.ts`, `src/tools/toolClient.ts`)

- In `src/http/server.ts` lines 36 to 42, `String(body.workspaceId)` turns missing fields into `"undefined"`. Sending JSON `null` throws a `TypeError` (`500` instead of `400`), malformed JSON returns `500` instead of `400`, and `readJson()` buffers request chunks with no byte limit (unbounded memory DoS).
- In `src/tools/toolClient.ts` lines 20 to 37, `tool.call(task.action, task.input)` never sends `workspaceId`, `workerId`, or `taskId`, so the tool gateway cannot enforce per-tenant limits, isolate credentials, or trace calls back to a workspace.

**Fix:**
Enforce a max body size (for example 256 KB) in `readJson()`, return `400` for invalid JSON or schema validation failures, and pass `workspaceId`, `workerId`, `taskId`, and a request/idempotency header in `HttpToolClient.call()`.

---

## 2. Concurrency and Reliability Findings

### 2.1 Non-atomic task claiming runs the same task on multiple workers (`src/db/postgresClient.ts`, `src/runtime/workerRuntime.ts`)

`getNextQueuedTask()` (`src/db/postgresClient.ts`, lines 102 to 107) runs a plain `SELECT ... WHERE status = 'QUEUED' ORDER BY created_at ASC LIMIT 1` with no row lock. `processNextQueuedTask()` (`src/runtime/workerRuntime.ts`, lines 83 to 91) then runs a separate `updateTaskStatus(task.id, "RUNNING", ...)` query.

With `workerConcurrency = 16` across multiple pods, concurrent loops race like this:
1. Worker 1 and Worker 2 both call `getNextQueuedTask()` and both read Task `T1` (`status = 'QUEUED'`, `attempts = 0`).
2. Worker 1 writes `status = 'RUNNING'`, `attempts = 1`.
3. Worker 2 writes `status = 'RUNNING'`, `attempts = 1` (stale overwrite because it read `attempts = 0` before Worker 1 updated it).
4. Both workers call `tool.call(T1)` in parallel, executing external mutations twice.

**Fix:**
Claim and lock atomically in one SQL statement using `FOR UPDATE SKIP LOCKED`:
```sql
WITH next_task AS (
  SELECT id
  FROM tasks
  WHERE status = 'QUEUED'
  ORDER BY created_at ASC
  FOR UPDATE SKIP LOCKED
  LIMIT 1
)
UPDATE tasks
SET status = 'RUNNING',
    attempts = attempts + 1,
    updated_at = $1
FROM next_task
WHERE tasks.id = next_task.id
RETURNING id, workspace_id, worker_id, action, input, status, attempts,
          idempotency_key, result, error, created_at, updated_at;
```
Pair this with a partial index `CREATE INDEX idx_tasks_queued ON tasks (created_at) WHERE status = 'QUEUED'` so claims stay `O(1)` as completed rows grow.

---

### 2.2 Infinite `while (true)` retry loop causes retry storms and ignores `retry.ts` (`src/runtime/workerRuntime.ts`)

`src/runtime/retry.ts` defines `withBackoff()` with exponential backoff and full jitter, but `workerRuntime.ts` never imports it. Instead, lines 96 to 110 run an unbounded `while (true)` loop with zero delay:
1. **Permanent `4xx` hangs a worker forever:** When the tool gateway returns `400`, `401`, `403`, or `404` (`response.statusCode >= 400`), line 100 hits `continue` infinitely. One bad request freezes that worker slot and floods the gateway.
2. **Retry storm:** If the gateway stalls or returns `503`, every worker loop across every pod retries immediately at full speed.
3. **Timeout duplicate execution:** Retrying after `ETIMEDOUT` or `AbortError` sends no idempotency header, so timed-out requests that actually reached the gateway run again.

**Fix:**
Stop retrying permanent `4xx` errors (`400`, `401`, `403`, `404`, `422`). Retry only timeouts, `429` (honoring `Retry-After`), and `5xx` using `withBackoff()` with a `maxAttempts` cap (or reschedule via `next_run_at` in Postgres so the worker loop stays free), and pass an idempotency key to the tool gateway.

---

### 2.3 Broken state machine: `FAILED` is unreachable (`src/runtime/workerRuntime.ts`, `src/db/postgresClient.ts`)

- In `processNextQueuedTask()` (lines 111 to 128), if `tool.call()` throws a non-timeout error, `catch (e)` logs via `console.error` and execution falls through to line 115: `updateTaskStatus(task.id, "COMPLETED", { result: result?.body, ... })`, plus an audit log with `outcome: "executed"`. `status = "FAILED"` and `outcome = "failed"` are dead states that can never be reached.
- In `postgresClient.ts` lines 118 to 119, `COALESCE($5, error)` keeps a stale `error` message if a retried task later finishes with `COMPLETED` (`patch.error` undefined passes `null`). Also, `rowToTask(res.rows[0])` throws a `TypeError` if `UPDATE ... RETURNING` matches zero rows.

**Fix:**
Transition to `"FAILED"` with `error` and `outcome: "failed"` whenever execution fails or retries exhaust. Only write `"COMPLETED"` when the tool returned `2xx` (clearing `error = NULL`), guard the `UPDATE` with `WHERE id = $1 AND status = 'RUNNING'`, and throw explicitly when `rowCount === 0`.

---

### 2.4 Check-then-insert race on `idempotencyKey` and non-atomic audit writes (`src/runtime/workerRuntime.ts`)

In `submitTask()` (lines 40 to 68), two concurrent `POST /v1/tasks` calls with the same `idempotencyKey` can both see `null` from `findTaskByIdempotencyKey()` and both call `insertTask()`. With a unique index, the second request fails with Postgres error `23505` (`500` instead of returning the existing task); without one, duplicate rows run twice. Additionally, `insertTask()` and `appendAuditLog()` run outside a transaction, so a partial failure leaves tasks without audit records.

**Fix:**
Use `INSERT ... ON CONFLICT (workspace_id, idempotency_key) DO NOTHING RETURNING ...` (falling back to `SELECT` on conflict), and wrap task state mutations + `appendAuditLog()` inside one Postgres transaction.

---

### 2.5 Tight error loop in `scheduler.ts`, zombie `RUNNING` tasks, and missing shutdown drain (`src/runtime/scheduler.ts`)

1. In `runWorkerLoop()` (lines 10 to 26), `await sleep(pollIntervalMs)` is inside `if (!task)` and skipped in `catch (e)`. If Postgres is unreachable, 16 loops per instance spin continuously with zero delay, burning CPU and flooding logs.
2. Crashed or OOM-killed worker pods leave tasks stuck in `RUNNING` permanently because there is no worker lease or timeout reaper.
3. All worker loops start in lockstep at `t = 0`, and there is no `SIGTERM`/`SIGINT` handler to drain in-flight HTTP and tool requests cleanly.

**Fix:**
Add jittered backoff in `catch (e)`, stagger initial worker start delays, add `lease_expires_at` + `locked_by` columns with a periodic reaper for expired `RUNNING` tasks, and handle `SIGTERM` to stop polling and drain active tasks before exit.

---

## 3. Production Recommendations for 10M+ Users

To scale this cleanly to 10M+ users and high-concurrency agent workloads:

- **Replace Postgres polling with a dedicated queue or durable workflow engine:** Polling Postgres every 250ms from `N * 16` worker loops creates heavy DB read pressure even when idle. Dispatch tasks via SQS, Kafka/Redpanda, Redis Streams/BullMQ, or Temporal (especially once agent tasks become multi-step), and keep Postgres strictly as the system of record for task state and audit logs.
- **Isolate tenants to prevent noisy neighbors:** One shared FIFO queue lets a single large customer submitting 50,000 tasks starve everyone else. Add per-workspace rate limits at the gateway and enforce per-workspace concurrency caps tied to `workspace.plan` (`free`, `team`, `enterprise`).
- **Separate transient vs permanent failures and add a DLQ:** Schedule `5xx`/timeout retries on delayed retry queues rather than blocking worker loops in `while (true)`, fail `4xx` immediately, and route exhausted tasks into a Dead Letter Queue (`FAILED`) for inspection and replay.
- **Harden tool execution and apply backpressure:** Derive `workspaceId` from verified edge auth, isolate tool execution (enforce SSRF egress rules blocking `169.254.169.254` and private ranges if tools fetch URLs), add per-tool circuit breakers so one dead upstream API does not tie up the whole worker pool, and shed load (`429` / `503 Retry-After`) when queue depth crosses safe thresholds.
- **Propagate trace IDs end-to-end:** Mint a `traceId` on `POST /v1/tasks` and forward it through logs, queue metadata, `HttpToolClient` headers, and `audit_logs`, alongside metrics for queue lag, execution latency (P95/P99), retry rate, and stale-lease recoveries.

---

## Notes / Questions for the Author

- `createPgClient` in `src/index.ts` is an ambient declaration without an implementation (expected for this prototype review), and `postgresClient.ts` assumes the Postgres schema and indexes live outside this repo.
- Three quick questions to clarify before moving forward:
  1. Should `idempotencyKey` be required on `POST /v1/tasks`, or auto-generated when a client omits it?
  2. Does the external tool gateway honor an `X-Idempotency-Key` header so timed-out requests can be retried safely?
  3. Are tasks staying single tool calls, or are multi-step agent loops planned soon?
