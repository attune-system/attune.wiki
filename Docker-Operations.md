# Docker Operations

Docker Compose is the standard way to run Attune locally and is useful for single-host testing.

## Start and stop

```bash
docker compose up -d
docker compose ps
docker compose down
```

Follow logs:

```bash
docker compose logs -f api
docker compose logs -f executor worker-shell sensor notifier
```

## Optional MCP service

```bash
docker compose --profile mcp up -d mcp
```

## Agent workers

The default compose stack runs agent-based `worker-shell`, `worker-python`, `worker-node`, and `worker-full` services. Extra agent worker examples live in the compose override:

```bash
docker compose -f docker-compose.yaml -f docker-compose.agent.yaml up -d
```

Use the override when you want additional workers for arbitrary runtime images without building a dedicated worker image.

## Pack binary initialization

The `init-pack-binaries` service builds and copies static pack binaries into the `packs_data` volume before `init-packs` registers packs. It preserves generated ELF binaries when copying host pack files.

## Common commands

```bash
# Rebuild services
docker compose build

# Recreate a service after config/image changes
docker compose up -d --force-recreate api

# Inspect logs from a failed init job
docker compose logs migrations
docker compose logs init-packs

# Remove all containers but keep named volumes
docker compose down
```

## Volume rules

- Packs are mounted through volumes, not copied into service images.
- Runtime environments live in `runtime_envs`.
- File artifacts live in `artifacts_data`.
- Workers need read-only pack access and read/write runtime/artifact access.
- API needs read/write pack/artifact access, write access to `runtime_envs`, and read-only agent binary access.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| API cannot find packs | `packs_data` volume, `init-packs` logs, `packs_base_dir`. |
| Worker cannot import dependency | `runtime_envs` volume and runtime setup logs. |
| Pack binary missing | `init-pack-binaries` logs and target architecture env. |
| Web UI cannot call API | CORS config, service URL, container port mapping. |
| WebSocket fails | Notifier logs, JWT secret parity with API, browser subprotocol auth. |

## Related

- [Admin Quick Start](Admin-Quick-Start.md)
- [Runtime Environments](Runtime-Environments.md)
- [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md)
