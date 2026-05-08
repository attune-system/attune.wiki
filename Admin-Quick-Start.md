# Admin Quick Start

Use this page to bring up a local Attune environment and perform the first administrative checks.

![Attune dashboard showing first-check system status](screenshots/Admin-Quick-Start.png)

## Start Docker Compose

From the repository root:

```bash
docker compose up -d
```

Core services include PostgreSQL/TimescaleDB, RabbitMQ, Redis, migrations, core-pack initialization, API, executor, workers, sensor, notifier, and web UI.

Open:

- Web UI: `http://localhost:3000`
- API: `http://localhost:8080`
- Notifier WebSocket: `ws://localhost:8081/ws` (`http://localhost:8081/health` for health)

Default local login:

```text
test@attune.local
TestPass123!
```

## First checks

```bash
docker compose ps
docker compose logs --tail=100 api executor worker-shell sensor notifier
```

Then confirm the core pack and actions are available:

```bash
cargo run -p attune-cli -- auth login --username test@attune.local --password 'TestPass123!'
cargo run -p attune-cli -- pack list
cargo run -p attune-cli -- action list --pack core
```

## Optional MCP service

The MCP HTTP service is optional:

```bash
docker compose --profile mcp up -d mcp
```

It serves MCP over HTTP on port `8090` and can also run over stdio through the `attune-mcp` binary.

## Agent workers

To run agent-based workers using arbitrary runtime images:

```bash
docker compose -f docker-compose.yaml -f docker-compose.agent.yaml up -d
```

Agent workers download or mount the statically linked `attune-agent`, auto-detect interpreters, and register worker runtime capabilities.

## Common admin tasks

| Task | Page |
| --- | --- |
| Configure secrets and paths | [Configuration](Configuration.md) |
| Configure auth providers | [Authentication and Identity](Authentication-and-Identity.md) |
| Grant access | [Permissions and RBAC](Permissions-and-RBAC.md) |
| Install packs | [Pack Administration](Pack-Administration.md) |
| Operate queues | [Queue Administration](Queue-Administration.md) |
| Inspect artifacts | [Artifact Administration](Artifact-Administration.md) |

## Shutdown

```bash
docker compose down
```

Named volumes preserve database, RabbitMQ, Redis, packs, artifacts, runtime environments, and agent binaries unless explicitly removed.
