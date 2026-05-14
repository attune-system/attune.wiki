# API Reference

The Attune API is the authoritative service interface used by the Web UI, CLI, MCP server, workers, sensors, and external integrations.

## Access

Local Docker default:

```text
http://localhost:8080
```

Protected endpoints require:

```http
Authorization: Bearer <access-token>
```

Execution-scoped actions may use `ATTUNE_API_TOKEN` when present.

## Response shape

Many single-resource and mutation responses use a standard wrapper:

```json
{
  "data": {}
}
```

Paginated list responses return:

```json
{
  "items": [],
  "pagination": {}
}
```

Errors include an error message/code and appropriate HTTP status.

## Endpoint families

| Family | Purpose |
| --- | --- |
| Auth | Login, refresh, current user, OIDC/LDAP flows. |
| Health | Liveness, readiness, and detailed health checks. |
| Packs | List, show, create, configure, upload, register, install, download, test, delete. |
| Pack indices | Configure and browse registry/index sources. |
| Actions | List, show, create/update/delete, search, queue stats. |
| Executions | Request action execution, lifecycle, search, cancel, parent filtering, logs, history. |
| Workflows | Upload/save workflow files, list/show/delete workflow actions. |
| Rules | Link triggers to actions/workflows. |
| Triggers, sensors, and webhooks | Define event types, sensor components, and webhook receivers. |
| Events and enforcements | Event stream and rule-firing records. |
| Inquiries | Human approval/input responses. |
| Keys | Scoped secret/config storage. |
| Artifacts | Metadata, versions, uploads, downloads, streams, retention. |
| Queues | Queue definitions and items. |
| Runtimes and workers | Runtime definitions, worker status, health fields, and cordon operations. |
| Permissions and identities | Identities, permission sets, grants, role assignments. |
| Audit events | Security/compliance event queries. |
| Analytics/history | TimescaleDB rollups and entity history. |
| Agent | Binary download and agent info. |

## OpenAPI

This wiki stores a versioned snapshot of the API contract:

- [openapi.json](openapi.json)

The running API also serves Swagger UI at `/docs` and live OpenAPI JSON at `/api-spec/openapi.json`. Refresh the wiki snapshot from a running local API with:

```bash
curl -fsSL http://localhost:8080/api-spec/openapi.json -o wiki/openapi.json
```

The Web UI client can be regenerated from the running API.

Do not hand-edit generated clients. Update API DTOs/routes and regenerate.

## Auth and RBAC expectations

- Use `RequireAuth` on protected API routes.
- Use repository-layer access for database operations.
- Apply authorization checks before returning private packs, keys, artifacts, queues, or audit data.
- Execution tokens authorize only through their embedded permission refs, not the triggering user's full role set.

## Pagination and filtering

List endpoints should filter in SQL where possible, then post-filter any security-sensitive rows that require per-row authorization decisions.

## Operational visibility endpoints

Worker list responses include operational fields such as role, observed status, cordon state, heartbeat age, stale-heartbeat flag, health state, runtime support, and load. Worker list filters can be used to retrieve action workers, sensor workers, cordoned workers, or unhealthy workers.

Worker cordon endpoints:

```http
POST /api/v1/workers/{id}/cordon
POST /api/v1/workers/{id}/uncordon
```

Sensor log endpoints:

```http
GET /api/v1/sensors/{sensor_ref}/logs
GET /api/v1/sensors/{sensor_ref}/logs/{stdout|stderr}?tail=200
```

The wiki `openapi.json` file is a snapshot. Regenerate it from a running API after route or schema changes:

```bash
curl -fsSL http://localhost:8080/api-spec/openapi.json -o wiki/openapi.json
```

## WebSocket protocol

The notifier WebSocket endpoint is `/ws` on the notifier service (local Docker default `http://localhost:8081`). It requires a JWT via `Authorization: Bearer <token>` or the browser subprotocol pair `attune.v1`, `attune.jwt.<token>`.

Notifier WebSocket client messages:

```json
{"type":"subscribe","filter":"entity:execution:42"}
```

Common filters:

```text
all
entity_type:<type>
entity:<type>:<id>
user:<id>
notification_type:<type>
```

Server messages are tagged with `type`, such as `welcome`, `notification`, or `error`.

## Related

- [CLI Reference](CLI-Reference.md)
- [Authentication and Identity](Authentication-and-Identity.md)
- [Permissions and RBAC](Permissions-and-RBAC.md)
