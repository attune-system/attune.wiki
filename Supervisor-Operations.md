# Supervisor Operations

`attune-supervisor` owns platform maintenance jobs that should not run inside request or execution workers. It manages runtime database retention for events, executions, enforcements, audit rows, queue runtime rows, worker state, and related history tables. It also manages Data Cache generation cleanup and performs cross-cutting maintenance checks such as time-based artifact version cleanup, stuck runtime-state monitoring, and retention-lag monitoring.

## Deployment coverage

The supervisor is deployed as a first-class Attune service:

| Surface | How it is included |
| --- | --- |
| Docker Compose | `docker-compose.yaml` defines the `supervisor` service using `SERVICE=supervisor`. |
| Distributable Compose | `docker/distributable/docker-compose.yaml` includes the published `attune/supervisor` image. |
| Docker build | `docker/Dockerfile.optimized` builds `attune-supervisor` with the other Rust service binaries. |
| Helm | The chart includes a supervisor Deployment controlled by `supervisor.enabled` and `supervisor.replicaCount`. |
| Image publishing | `.gitea/workflows/publish.yml` publishes `attune/supervisor` images and includes the binary in release bundles. |
| Linux packages | `attune-supervisor` has an nfpm package and systemd unit. |

Multiple supervisor instances are safe: each maintenance cycle takes a PostgreSQL advisory lock, so only one instance performs the cycle.

## Boot recovery and dirty shutdown detection

On startup, the supervisor records a durable row in `supervisor_run` after it acquires the maintenance advisory lock. The row starts with `clean_shutdown = false` and is marked clean only during graceful supervisor shutdown. If a later supervisor boot sees an older row for the same service name where `clean_shutdown = false`, it treats the first cycle as `dirty_shutdown_recovery`.

Dirty shutdown recovery runs the same guarded maintenance/remediation checks as a normal cycle, but is logged distinctly so operators can identify that the cycle followed an unclean stop. These checks include stale non-terminal executions, unavailable-worker executions, stale workflow state, stale work-queue leases/dispatches, stale execution-admission entries, artifact cleanup, and retention lag. Corrective actions still use status predicates and stale thresholds before mutating rows, and each mutation emits the canonical `core.alert` event plus a semantic audit record.

## Runtime retention configuration

Retention configuration is stored in PostgreSQL and is managed through Attune. The migration that creates the retention tables seeds a singleton runtime config plus one row per target. Defaults are 30 days for all runtime metadata targets except `audit_events`, which defaults to 90 days.

The supervisor reloads this database configuration every retention cycle. Updating retention in the API or web client automatically applies on the next cycle; no supervisor restart is required.

Use `enabled: false` to disable one target. Use `max_age_seconds: null` to keep a target forever while leaving it visible in config. `dry_run: true` reports candidates without deleting rows or dropping chunks.

## Runtime changes

Platform administrators can manage retention in the web client at **Runtime Retention** (`/retention`). The same configuration is available through the API:

| Operation | Endpoint | Permission |
| --- | --- | --- |
| Read current retention config | `GET /api/v1/retention-config` | `retention:read` |
| Update retention config | `PUT /api/v1/retention-config` | `retention:update` |

`core.admin` includes both `retention:read` and `retention:update`. Operators who only need evidence of purge activity need `audit_log:read` to query the audit records.

The legacy shared config `retention` block is no longer the operational management surface for live deployments; it is only a startup fallback for the supervisor loop if database config cannot be loaded. The database-backed settings are the source of truth.

## Retention targets and guardrails

| Target | Default | Guardrail |
| --- | ---: | --- |
| `events` | 30 days | Timescale chunk drop. |
| `enforcements` | 30 days | Only non-`created` rows. |
| `executions` | 30 days | Only terminal statuses: `completed`, `failed`, `cancelled`, `timeout`, `abandoned`. |
| `execution_history` | 30 days | Timescale chunk drop. |
| `worker_history` | 30 days | Timescale chunk drop. |
| `sensor_process_history` | 30 days | Timescale chunk drop. |
| `audit_events` | 90 days | Timescale chunk drop. |
| `continuous_aggregates` | 30 days | Drops aggregate chunks. |
| `notifications` | 30 days | Rows older than cutoff. |
| `webhook_event_logs` | 30 days | Rows older than cutoff. |
| `inquiries` | 30 days | Only `responded`, `timeout`, or `cancelled`; never `pending`. |
| `work_queue_items` | 30 days | Only terminal items; never `queued`, `leased`, or `retry`. |
| `work_queue_dispatches` | 30 days | Only terminal dispatches; never `leased` or `dispatched`. |
| `pack_test_executions` | 30 days | Rows older than cutoff. |
| `execution_admission` | 30 days | Only orphan admission states with no entries. |
| `workers` | 30 days | Only stale `inactive`/`error` workers that are not cordoned and do not own active sensor processes. |
| `sensor_processes` | 30 days | Only `stopped`/`failed` processes with `active_rule_count = 0`. |

Purging an execution does not automatically delete artifact metadata or artifact content. Artifact rows are controlled by their own per-artifact retention policy.

## Additional maintenance jobs

These jobs run under the same supervisor advisory lock after the runtime retention pass.

| Job | Default | Behavior |
| --- | --- | --- |
| Time-based artifact cleanup | Enabled | Deletes expired `artifact_version` rows for artifacts whose `retention_policy` is `minutes`, `hours`, or `days`; removes file-backed content from `artifacts_dir`; deletes empty artifact metadata rows that have no versions and no structured data. Version-count retention remains enforced by the database trigger. |
| Data Cache lifecycle cleanup | Enabled | Expires abandoned staging generations, removes expired retired generations and entries in bounded batches, and completes cleanup for tombstoned namespaces while preserving active and still-readable snapshots. |
| Stuck runtime monitoring | Enabled | Detects old non-terminal executions, expired leased queue items, and stale leased/dispatched queue dispatches. It emits deduplicated canonical `core.alert` events using the core pack trigger contract in `packs/core/triggers/alert.yaml`. |
| Corrective runtime remediation | Enabled | After a larger grace window, marks stale non-terminal executions terminal (`canceling` -> `cancelled`, stale requested/scheduling/scheduled/running -> `abandoned`), releases stale queue leases/dispatches, reconciles terminal execution admission entries, promotes queued admission entries when capacity opens, and synchronizes stale workflow rows whose parent/children are already terminal. |
| Retention-lag monitoring | Enabled | After retention runs, checks whether retention-eligible rows remain older than each target's configured retention window plus a grace threshold. It emits deduplicated canonical `core.alert` events for lagging targets. |

The shared config `maintenance` block controls these jobs:

```yaml
maintenance:
  enabled: true
  artifact_cleanup_enabled: true
  artifact_cleanup_batch_size: 100
  monitoring_enabled: true
  corrective_actions_enabled: true
  stuck_execution_seconds: 3600
  execution_remediation_seconds: 7200
  stuck_queue_seconds: 900
  queue_remediation_seconds: 1800
  admission_remediation_seconds: 1800
  retention_lag_alert_seconds: 86400
  alert_limit_per_cycle: 25
  alert_cooldown_seconds: 3600
```

Unlike runtime retention settings, these maintenance thresholds are service configuration and require a supervisor restart to change. Runtime retention target windows remain database-backed and hot-applied from `/retention`.

Corrective remediation is idempotent and guarded by current status predicates so it does not overwrite active worker/executor progress. Alerting uses normal Attune events: the supervisor inserts an `event` row for trigger `core.alert` with the payload shape defined by `packs/core/triggers/alert.yaml`, and when RabbitMQ is configured it also publishes the corresponding `EventCreated` message. The supervisor also publishes normal execution lifecycle wakeups after corrective execution/admission changes so downstream workflow, queue, and policy processing can continue. If RabbitMQ is unavailable, it still corrects database state and writes the canonical `core.alert` event plus audit records, but logs that lifecycle wakeups could not be published.

## Data Cache lifecycle

Data Cache cleanup is asynchronous and bounded so large datasets do not create
long maintenance transactions.

- Abandoned `staging` generations expire after the configured staging window.
- The `active` generation is always preserved.
- Retired generations remain readable until `readable_until`; cursor and
  explicit generation reads fail with `snapshot_expired` after that point.
- Expired generation entries are deleted in batches before generation metadata
  is removed.
- Namespace deletion tombstones the namespace immediately. The supervisor
  removes entries, generations, and finally the namespace.
- Owner rows remain referenced until cleanup completes. Pack or component
  teardown should wait for the tombstoned namespace to disappear.

Quota planning must account for the active generation, still-readable retired
generations, and one or more staging generations. A retention policy that
cannot fit those states will block refresh publication with
`cache_quota_exceeded`.

Run at least one supervisor instance wherever Data Caches are enabled. Monitor
stale/unpopulated namespaces, failed or old staging generations, retained
bytes, and supervisor cycle failures. See [Data Caches](Data-Caches) for the
publication and traversal contracts.

## Audit visibility

The supervisor writes audit events for retention work so operators can verify when purging occurred:

| Event type | Outcome | Meaning |
| --- | --- | --- |
| `maintenance.retention.target_completed` | `success` | A target had candidates/deletions, or dry-run mode reported candidates. |
| `maintenance.retention.target_failed` | `failure` | A target failed during a retention cycle. |
| `maintenance.retention.config_updated` | `success` | A user changed runtime retention configuration through the API/web client. |
| `maintenance.artifact.cleanup_completed` | `success` | The supervisor deleted expired time-based artifact versions and/or empty artifact metadata. |
| `maintenance.corrective_action.applied` | `success` | The supervisor made a corrective runtime mutation, such as terminalizing a stale execution, releasing queue leases, reconciling admission entries, or synchronizing workflow state. |

Audit rows use:

| Field | Value |
| --- | --- |
| `category` | `admin` |
| `actor_login` | `attune-supervisor` for target purge events; the authenticated user for config updates. |
| `actor_token_type` | `system` for target purge events; token type from the authenticated user for config updates. |
| `resource_type` | `runtime_retention` |
| `resource_ref` | Target name, such as `executions` or `audit_events`. |
| `details` | Target, cutoff, max age, candidate count, deleted row/chunk count, dry-run flag, service name, environment, batch size, advisory lock key, and failure error when applicable. |

Example audit-log query:

```bash
attune audit list --event-type maintenance.retention.target_completed
```

No audit row is emitted for a retention target with zero candidates in normal mode to avoid hourly noise. Stuck-state and retention-lag monitoring use canonical `core.alert` events instead of audit rows because they are operational alerts, not purge activity. Corrective remediation emits both a canonical `core.alert` event and `maintenance.corrective_action.applied` audit row so operators can see that Attune automatically changed runtime state.

## Related

- [Configuration Reference](Configuration-Reference)
- [Data Caches](Data-Caches)
- [Operational Visibility](Operational-Visibility)
- [Docker Operations](Docker-Operations)
- [Kubernetes Operations](Kubernetes-Operations)
