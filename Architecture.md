# Architecture

Attune is a distributed service platform built around PostgreSQL/TimescaleDB, RabbitMQ, and independently scalable Rust services.

## Services

| Service | Role |
| --- | --- |
| `attune-api` | REST API gateway, authentication, RBAC checks, pack management, and client interactions. |
| `attune-executor` | Execution lifecycle, rule processing, scheduling, policy enforcement, workflow orchestration, and work queue dispatch. |
| `attune-worker` | Executes actions in configured runtimes such as shell, Python, Node.js, or native binaries. |
| `attune-sensor` | Runs sensors and creates events. |
| `attune-notifier` | Streams real-time notifications over authenticated WebSockets using PostgreSQL LISTEN/NOTIFY. |
| Web UI | React/Vite application for users and admins. |
| `attune-mcp` | Optional MCP server exposing curated Attune API tools to agents and harnesses. |

`attune-agent` and `attune-sensor-agent` are not separate platform services. They are statically linked entrypoint binaries copied into arbitrary action-worker or sensor-worker containers. An action-worker container running `attune-agent` registers and behaves as an Attune worker; a sensor-worker container running `attune-sensor-agent` registers and behaves as an Attune sensor worker. This is how Docker Compose and Kubernetes support agent-based workers without building a custom Attune worker image for every runtime.

## Infrastructure

| Component | Use |
| --- | --- |
| PostgreSQL 16+ with TimescaleDB | Primary data store, event and history hypertables, audit data, workflow/queue state, and LISTEN/NOTIFY. |
| RabbitMQ 3.12+ | Asynchronous work dispatch between API, executor, worker, and sensor services. |
| Redis 7+ | Optional cache. |
| Shared volumes | Pack files, runtime environments, artifacts, agent binaries, and service logs. Optional for workers/sensors — see [Standalone Workers and Sensors](Standalone-Workers-and-Sensors.md). |

## Runtime flow

### Event-triggered action

```text
Sensor emits event
  -> event stored in PostgreSQL
  -> executor evaluates matching rules
  -> enforcement record is created/resolved
  -> execution record is requested
  -> executor schedules to an eligible worker
  -> worker runs action
  -> worker writes result/artifacts
  -> notifications update UI/CLI clients
```

### Workflow action

```text
Execution requested for workflow action
  -> executor detects action.workflow_def
  -> parent execution becomes running
  -> workflow_execution row stores variables/state
  -> executor creates child executions for ready tasks
  -> child completions trigger transition evaluation
  -> publish directives update workflow variables
  -> successor tasks are scheduled
  -> parent completes with output_map result
```

### Work queue dispatch

```text
Queue item enqueued
  -> executor polls enabled queues
  -> ready items are leased by priority/age/id
  -> execution is created for dispatch action
  -> work_queue_dispatch links items to execution
  -> completion queue_ack finalizes or retries items
```

## Data model highlights

- IDs are `BIGINT`/`i64`.
- `event`, `execution_history`, `worker_history`, and `audit_event` are TimescaleDB hypertables; `execution` and `enforcement` remain regular mutable tables.
- Historical execution rows preserve text refs where possible; references to hypertables are plain `BIGINT` rather than foreign keys.
- Entity history is append-only for mutable execution and worker fields.
- Artifacts split metadata from immutable versions; file artifacts are stored on the shared artifact volume.
- Packs own most declarative components and can be system/global or user-created.

## Worker scheduling

The executor filters workers by:

1. Runtime compatibility.
2. Runtime version constraints.
3. Action-level required worker runtimes.
4. Worker labels, selectors, taints/tolerations, affinity, and anti-affinity.
5. Availability and heartbeat health.

Manual executions and workflow tasks can override placement fields. Omitted override fields inherit action defaults; explicit empty objects/arrays clear them.

## Notifications

The notifier subscribes to PostgreSQL channels in a single batch and sends typed WebSocket messages. WebSocket clients authenticate at connection time using either:

- `Authorization: Bearer <jwt>` for non-browser clients.
- Browser subprotocols `attune.v1` and `attune.jwt.<jwt>`.

Tokens in query strings are intentionally not accepted. Mid-connection token expiration closes the socket with code `4401`.

## Deployment shapes

- **Docker Compose** is the standard local and single-host orchestration path.
- **Helm/Kubernetes** supports production-style deployments, hook jobs, and agent workers.
- **Agent workers** allow Attune to run actions inside arbitrary container images without building a custom worker image for every runtime.

## Next

- [Core Concepts](Core-Concepts.md)
- [Deployment Overview](Deployment-Overview.md)
- [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md)
