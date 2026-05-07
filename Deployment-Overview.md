# Deployment Overview

Attune can run with Docker Compose for local/single-host deployments or with Helm/Kubernetes for production-style environments.

## Required infrastructure

- PostgreSQL 16+ with TimescaleDB 2.17+.
- RabbitMQ 3.12+.
- Redis 7+ is optional; Docker Compose and Helm include it by default, while production config can point at an external Redis or omit it.
- Shared storage for packs, artifacts, and runtime environments. Docker Compose also uses an `agent_bin` volume; Kubernetes agent pools copy agent binaries into pod-local `emptyDir` volumes with an init container.
- TLS termination and trusted network routing for API/Web UI/notifier.

## Service deployment order

```text
database + message queue
  -> migrations
  -> bootstrap/init jobs (user, packs, pack binaries, agent binaries)
  -> API
  -> executor
  -> workers/agent workers
  -> sensor
  -> notifier
  -> web UI
  -> optional MCP service
```

## Images and builds

Active Dockerfiles include:

- `docker/Dockerfile.optimized` for the API, executor, and notifier Rust services.
- `docker/Dockerfile.web` for the Web UI.
- `docker/Dockerfile.mcp` for MCP.
- `docker/Dockerfile.agent` for statically linked agent, sensor-agent, CLI, and MCP binaries.
- `docker/Dockerfile.pack-binaries` for pack-native binaries.

Rust Dockerfiles use BuildKit cache mounts and set a larger `RUST_MIN_STACK` during release compilation.

## Volumes

| Volume | Purpose |
| --- | --- |
| `postgres_data` | PostgreSQL data. |
| `rabbitmq_data` | RabbitMQ state. |
| `redis_data` | Redis state. |
| `packs_data` | Installed pack files. |
| `runtime_envs` | Isolated runtime environments. |
| `artifacts_data` | File-backed artifacts. |
| `agent_bin` | Docker Compose volume for statically linked `attune`, `attune-agent`, `attune-sensor-agent`, and `attune-mcp`. Kubernetes uses pod-local `emptyDir` instead. |
| `*_logs` | Service logs. |

## Environments

| Environment | Typical deployment |
| --- | --- |
| Development | Docker Compose with local source and default user. |
| Staging | Docker Compose or Kubernetes with production-like secrets. |
| Production | Kubernetes/Helm or managed orchestration with external PostgreSQL/RabbitMQ. |

## Production readiness checklist

- Non-default `JWT_SECRET` and `ENCRYPTION_KEY`.
- Database backups and restore test.
- RabbitMQ durability and monitoring.
- Artifact and pack volume backups.
- TLS and CORS configured.
- Identity provider configured.
- Admin roles limited.
- Audit logs reviewed.
- Worker capacity matches expected action runtime needs.
- Notifier WebSocket authentication verified.
- Pack sources reviewed and pinned.

## Related

- [Docker Operations](Docker-Operations.md)
- [Kubernetes Operations](Kubernetes-Operations.md)
- [Security Operations](Security-Operations.md)
