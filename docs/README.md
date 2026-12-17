---
hide:
  - navigation
---

# inceptools for Go

**An opinionated application framework for Go services.**

Modules, dependency injection, guards, interceptors, typed errors, structured
observability, a scoped data layer, scheduling, caching, locks, idempotency and
a transactional outbox — plus a CLI that scaffolds all of it, migrates your
database, and then checks you kept to it.

[First steps :material-arrow-right:](first-steps.md){ .md-button .md-button--primary }
[Introduction](introduction.md){ .md-button }

---

<div class="grid cards" markdown>

-   :material-rocket-launch: **First steps**

    ---

    From `go mod init` to a running service with one resource.

    [:material-arrow-right: Start building](first-steps.md)

-   :material-cube-outline: **Modules and DI**

    ---

    Apps, modules, the two-phase descriptor, and the container behind them.

    [:material-arrow-right: Modules](modules.md) · [Providers](providers.md)

-   :material-web: **HTTP pipeline**

    ---

    Controllers, middleware, guards, interceptors, pipes and exception filters.

    [:material-arrow-right: Controllers](controllers.md)

-   :material-database: **Data**

    ---

    The scoped repository, migrations across five dialects, pagination.

    [:material-arrow-right: Database](database.md)

-   :material-chart-timeline-variant: **Observability**

    ---

    OpenTelemetry traces and metrics on every request, job, queue and event.

    [:material-arrow-right: Telemetry](telemetry.md)

-   :material-console: **The icpt CLI**

    ---

    Scaffold, lint, dump routes, doctor and migrate.

    [:material-arrow-right: CLI reference](cli.md)

</div>

---

These pages go deeper than the [README](https://github.com/IncepTools/go#readme),
and each explains the reasoning as much as the API — a convention whose reason
nobody remembers is a convention that gets dropped the first time it is
inconvenient.

## Choose a path

| You are… | Start here |
|---|---|
| Evaluating inceptools | [Introduction](introduction.md), then [First steps](first-steps.md) |
| Building an HTTP service | [Modules](modules.md), [Controllers](controllers.md), [Middleware](middleware.md) |
| Deploying server or serverless | [Lifecycle](lifecycle.md), [Health checks](health-checks.md), [Serverless](serverless.md) |
| Adding persistence | [Database](database.md), [Migrations](migrations.md), [Pagination](pagination.md) |
| Operating background work | [Lifecycle](lifecycle.md), [Task scheduling](task-scheduling.md), [Queues](queues.md) |
| Hardening production traffic | [Security](security.md), [Resilience](resilience.md), [Health checks](health-checks.md) |
| Contributing to the framework | [Architecture](architecture.md), [Testing](testing.md), [CLI](cli.md) |

## Overview

| | |
|---|---|
| [Introduction](introduction.md) | What this is, what it decides for you, and when not to use it. |
| [First steps](first-steps.md) | From `go mod init` to a running service with one resource. |
| [Modules](modules.md) | Apps, modules, the two-phase descriptor, what a module declares. |
| [Controllers](controllers.md) | Routes as values, and the route registry you can assert over. |
| [Providers](providers.md) | The DI container: lazy construction, cycles, ordered teardown. |
| [Middleware](middleware.md) | The standard chain, and why its order is not a style choice. |
| [Guards](guards.md) | Authorization per route, and why it is not an `if` in the handler. |
| [Interceptors](interceptors.md) | Around-the-handler concerns, composed outside in. |
| [Pipes](pipes.md) | Typed parameter extraction with errors that name the field. |
| [Exception filters](exception-filters.md) | Typed errors, the response funnel, and the leak check. |

## Fundamentals

| | |
|---|---|
| [Configuration](configuration.md) | Environment into a struct, validated at boot. |
| [Validation](validation.md) | Binding, rules, normalisation, defaults, cross-field checks. |
| [Logging](logging.md) | Structured logs with the request's identity attached. |
| [OpenTelemetry](telemetry.md) | Traces and metrics for HTTP, jobs, queues, events, and functions. |
| [Lifecycle](lifecycle.md) | Init, ready, reload, shutdown — and draining properly. |
| [Testing](testing.md) | Module tests through the real pipeline, and structural tests. |
| [Architecture](architecture.md) | The three levels, the layering rules, and the request pipeline. |

## Data

| | |
|---|---|
| [Database](database.md) | The scoped repository, query scopes, transactions. |
| [Pagination](pagination.md) | Bounded pages and allow-listed sorting. |
| [Migrations](migrations.md) | Versioned SQL across five dialects, and the failure modes. |

## Techniques

| | |
|---|---|
| [Caching](caching.md) | Memory and Redis, and why a cache failure is never a request failure. |
| [Events](events.md) | Typed in-process events, detached contexts, contained panics. |
| [Event emitter example](event-emitter.md) | A complete module/controller example using the typed event bus. |
| [Task scheduling](task-scheduling.md) | Cron and intervals, singleton across replicas, overlap-safe. |
| [Queues](queues.md) | Retrying in-process workers, backpressure, dead letters and draining. |
| [Webhooks](webhooks.md) | Raw-body HMAC verification, replay protection and durable acceptance. |
| [Server-sent events](sse.md) | Framing, heartbeats, reconnects, disconnects and scale. |
| [Distributed locks](locks.md) | Locks that only release their own, and what they cannot promise. |
| [Idempotency](idempotency.md) | `Idempotency-Key`, so a retried POST does not act twice. |
| [Transactional outbox](outbox.md) | A side effect as durable as the write that caused it. |
| [Resilience](resilience.md) | Retry with jitter, and a circuit breaker. |
| [Health checks](health-checks.md) | Liveness and readiness as the different questions they are. |
| [Serverless](serverless.md) | Reuse the application in Lambda and other `net/http` adapters. |
| [Security](security.md) | Scoping, authorization, headers, CORS, rate limiting, leak prevention. |

## Tooling

| | |
|---|---|
| [CLI](cli.md) | `icpt`: scaffold, lint, routes, doctor, migrate. |
| [`icpt.json`](project-config.md) | Project configuration: layout, rules, generator, databases. |

---

Every package also carries a doc comment explaining what it is for and which
failure it exists to prevent. `go doc github.com/IncepTools/go/src/data/repo` is
often faster than this directory.
