# Agent Worker Execution Service — Code Review

## Overview & Context

A junior engineer opened a PR with a first prototype of our **Custom Agent Worker
Execution Service**. The service runs automated tasks inside customer workspaces:
a workspace submits a `TaskRequest` over HTTP, the request is queued, and a pool
of agent workers later picks tasks up and executes them against an external tool
gateway (for example a page fetch, a database write, or a third-party API call).
Every workspace is a separate tenant, and workers are scoped to the actions they
are allowed to take.

The PR is a prototype, but it is the skeleton we would grow the real service
from, so we care a lot about whether the foundations are correct. The author is
sharp but relatively new to distributed systems, and this is exactly the kind of
code we want a senior engineer to catch problems in before it ever reaches
production.

This is a **read-only** review. You do not need to install anything, compile the
code, or run it. Just read it the way you would review a teammate's PR.

## Time Limit

Budget about **3 days** of calendar time, though most people spend a few focused
hours. Depth and judgement matter far more than volume — we would rather read
five findings you clearly understand than twenty you skimmed.

## What's in the PR

```
src/
  index.ts                  process entry point; wires everything together
  config.ts                 environment configuration
  logger.ts                 structured logging
  errors.ts                 shared error types
  types.ts                  domain types and the DatabaseClient interface
  permissions.ts            authorizeWorkerAction() — the scope/permission check
  db/
    sql.ts                  thin SqlClient surface over the Postgres driver
    postgresClient.ts       DatabaseClient implementation (the real queries)
  runtime/
    workerRuntime.ts        submitTask() and processNextQueuedTask() — hot path
    scheduler.ts            runs N worker loops that poll for work
    retry.ts                backoff helper
  tools/
    toolClient.ts           HTTP client for the external tool gateway
  http/
    server.ts              HTTP API (submit a task, read a task)
```

Assume the queries in `db/postgresClient.ts` run against a real Postgres
instance, and that `scheduler.ts` runs on **many service instances at once**,
each with `workerConcurrency` loops, continuously, across several machines.

## Your Task

Please structure your review around three areas.

### 1. Critical Security & Data Integrity Bugs

Look for tenant-isolation flaws, permission bypasses, and race conditions that
could corrupt data or leak information from one workspace into another. A single
one of these in production is an incident, so call out anything here explicitly,
with the concrete attack or failure it enables. Pay attention to how identity and
workspace ownership flow from the HTTP edge down into the permission check and
the database.

### 2. Reliability & Distributed Systems Flaws

Look for concurrency bugs, retry storms, missing idempotency guarantees, and
broken or unreachable state transitions. Think about what happens when two
workers race for the same task, when the external tool is slow or flaky, and when
the same request arrives twice. The database layer and the worker hot path are
the places to look hardest.

### 3. Production Architecture Recommendations

Step back from the line-level bugs. Concisely, how would you redesign this
service to safely handle **10M+ users** and high-concurrency agent workloads?
Cover the things you would insist on before this carried real traffic — queueing,
claiming work, idempotency, isolation, backpressure, and observability are all
fair game. We are looking for pragmatic judgement, not a textbook.

## Submission

Write your findings directly in **`REVIEW.md`** (a template is included with the
sections above already laid out) and send us back the updated file. A link to a
fork or a gist is also fine if you prefer.

For each finding, we find it most useful when you note **where** it is (file and
rough location), **why** it matters (impact), and **how** you would fix it. A
short proof-of-concept or sequence of events for the race conditions is a bonus,
not a requirement.

Good luck, and thank you for taking the time.
