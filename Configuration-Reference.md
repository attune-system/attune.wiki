# Configuration Reference

This page summarizes common Attune configuration keys. Exact defaults can vary by environment file.

## Loader behavior

```text
config.yaml -> config.<environment>.yaml -> ATTUNE__... env overrides
```

Set `ATTUNE_CONFIG` to choose the base config file. Set `ATTUNE__ENVIRONMENT` to select the `config.<environment>.yaml` overlay.

## Common keys

| Key | Purpose |
| --- | --- |
| `database.url` | PostgreSQL connection URL. |
| `database.max_connections` | Pool size. |
| `server.host` | API bind host. |
| `server.port` | API port. |
| `server.cors_origins` | Allowed Web UI/API origins. |
| `log.level` | Tracing/log level. |
| `message_queue.url` | RabbitMQ connection URL. |
| `redis.url` | Optional Redis URL. |
| `packs_base_dir` | Installed pack directory. |
| `runtime_envs_dir` | Runtime environment root. |
| `artifacts_dir` | File artifact root. |
| `security.jwt_secret` | JWT signing/verification secret. |
| `security.encryption_key` | Key encryption secret. |
| `security.oidc` | OIDC provider settings. |
| `security.ldap` | LDAP provider settings. |
| `security.login_page` | Login method visibility. |
| `agent.binary_dir` | Agent binary directory served by API. |
| `agent.bootstrap_token` | Required token when agent binary downloads are enabled. |
| `pack_upload` | Upload extraction safety limits. |
| `worker.labels` | Worker scheduling labels. |
| `worker.taints` | Worker scheduling taints. |

## Environment variable examples

```bash
ATTUNE__DATABASE__URL=postgresql://attune:attune@postgres:5432/attune
ATTUNE__MESSAGE_QUEUE__URL=amqp://attune:attune@rabbitmq:5672
ATTUNE__SERVER__PORT=8080
ATTUNE__SERVER__CORS_ORIGINS=http://localhost:3000
ATTUNE__SECURITY__JWT_SECRET=...
ATTUNE__SECURITY__ENCRYPTION_KEY=...
ATTUNE__AGENT__BINARY_DIR=/opt/attune/agent
```

Some legacy environment names may be supported by specific binaries, but new deployments should prefer the `ATTUNE__...` nested format.

See [SSO Configuration](SSO-Configuration.md) for `security.oidc`, `security.ldap`, and `security.login_page` examples for Docker Compose and Kubernetes.

## Production required settings

- Strong JWT secret.
- Strong encryption key.
- Production database URL.
- RabbitMQ URL.
- TLS/CORS appropriate for public endpoints.
- Identity provider settings if local login is not the main auth path.
- Persistent pack/artifact storage.

## Related

- [Configuration](Configuration.md)
- [Security Operations](Security-Operations.md)
- [Deployment Overview](Deployment-Overview.md)
