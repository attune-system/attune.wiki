# Writing Sensors

Sensors monitor external systems or internal schedules and emit Attune events. Rules consume those events and request executions.

![Sensor detail page showing ref, pack, entrypoint, and status](screenshots/Writing-Sensors.png)

## Sensor files

Typical pack layout:

```text
triggers/ticket_created.yaml
sensors/ticket_poller.yaml
sensors/ticket_poller.py
```

The trigger defines payload shape. The sensor implementation emits payloads matching that shape.

## Trigger definition

Triggers are deployable metadata under `triggers/*.yaml`. A minimal payload-only trigger looks like this:

```yaml
ref: my_pack.ticket_created
label: Ticket Created
description: Emitted when a new ticket is found
output:
  ticket_id:
    type: string
    required: true
  priority:
    type: string
```

Use flat schema format.

A configurable trigger declares `parameters` for each trigger instance and `output` for the event payload emitted by the sensor:

```yaml
ref: my_pack.ticket_poll
label: Ticket Poll
description: Periodic ticket polling trigger.
enabled: true
parameters:
  query:
    type: string
    description: Search query to poll.
    required: true
  interval_seconds:
    type: integer
    description: Polling interval for this rule/trigger instance.
    default: 60
    minimum: 5
output:
  ticket_id:
    type: string
    required: true
  status:
    type: string
  priority:
    type: string
  source:
    type: string
    default: ticket-system
tags:
  - tickets
  - polling
```

## Sensor metadata

Sensors are deployable metadata under `sensors/*.yaml`. Use `trigger_type` for one emitted trigger or `trigger_types` for several.

```yaml
ref: my_pack.ticket_poller
label: Ticket Poller
description: Polls the ticket API
enabled: true
runner_type: python
runtime_version: ">=3.12"
entry_point: ticket_poller.py
trigger_type: my_pack.ticket_created
parameters:
  check_interval_seconds:
    type: integer
    default: 30
    minimum: 1
config:
  page_size: 100

# Optional log artifact retention override.
log_retention_policy: versions
log_retention_limit: 4
```

Native sensors can use compiled binaries. Python/Node/shell sensors use runtime definitions and runtime environments like actions.

Sensors may also declare placement constraints so they only run on suitable sensor workers:

```yaml
worker_selector:
  location: edge-site-nyc
worker_tolerations:
  - key: dedicated
    operator: equal
    value: sensors
    effect: no_schedule
worker_affinity:
  required:
    - match_labels:
        network: internal
```

Sensor workers advertise matching labels and taints through `sensor.labels` and `sensor.taints` configuration.

Multi-trigger native sensor example:

```yaml
ref: my_pack.ticket_sensor
label: Ticket Sensor
description: Emits ticket lifecycle events from a compiled sensor binary.
enabled: true
runner_type: native
entry_point: my-pack-ticket-sensor
trigger_types:
  - my_pack.ticket_created
  - my_pack.ticket_updated
  - my_pack.ticket_closed
parameters:
  check_interval_seconds:
    type: integer
    default: 10
    minimum: 1
poll_interval: 10
tags:
  - tickets
  - native
meta:
  owner: sre
  external_system: ticket-system
```

## Event payloads

Events should be small, structured, and sufficient for rule/action parameter rendering:

```json
{
  "ticket_id": "INC-123",
  "priority": "high",
  "source": "ticket-system"
}
```

Store large external payloads in artifacts or external storage and include a pointer.

## Authentication

Sensors should use configured service credentials or pack-scoped keys. Do not hardcode API keys in sensor code or YAML.

Sensor-generated events use sensor-specific auth/event-emission paths rather than a user's interactive token.

## Live rule updates (WebSocket, not AMQP)

Managed sensor processes receive live rule lifecycle updates from `attune-notifier` over an authenticated WebSocket stream, not a direct AMQP/RabbitMQ connection.

- Use `ATTUNE_NOTIFIER_WS_URL` (for example, `ws://localhost:8081/ws`).
- Subscribe to the sensor's trigger refs and handle `rule.created`, `rule.enabled`, `rule.disabled`, and `rule.deleted` updates.
- Reconnect with backoff on disconnect and treat duplicate lifecycle messages idempotently.

## Rules consume sensor events

Rule action parameters can render from event data:

```yaml
action_params:
  ticket_id: "{{ event.payload.ticket_id }}"
  priority: "{{ event.payload.priority }}"
```

Use `event.payload.*`, not legacy `trigger.payload.*`.

## Lifecycle and reliability

Sensors should:

- Start cleanly when the sensor service starts.
- Handle transient external failures with backoff.
- Include stable source identifiers in payloads when possible so rules/actions can be idempotent.
- Log enough context to debug failed polling. Sensor stdout/stderr are written to rotating file-backed artifact versions and can be tailed from the sensor detail page.
- Shut down cleanly on service termination.
- Avoid blocking unrelated sensors.

Attune supervises long-lived sensor processes. Unexpected exits while enabled rules still depend on the sensor are recorded in `sensor_process`, restarted with capped exponential backoff, and escalated through `core.alert` after repeated failures.

## Sensor log artifacts

Each managed sensor stream is registered as a private FileText artifact:

- `sensor.<sensor_ref>.stdout`
- `sensor.<sensor_ref>.stderr`

Each rotation segment is an `artifact_version.file_path`. The default retention is `versions` / `4`, independent of action log retention. Set `log_retention_policy` and/or `log_retention_limit` on the sensor YAML or sensor row to override the default for that sensor.

Sensor processes receive `ATTUNE_ARTIFACTS_DIR`. In standalone/API-transport mode, stdout/stderr stream through the API transport. If a sensor creates additional sensor-owned file-backed artifacts locally, the sensor agent copies them to the API-accessible artifact volume when the process stops or exits.

## Runtime detection and workers

Sensor runtime assignment uses `runner_type`, defaulting to native when omitted. Runtime names are normalized, so aliases such as `node`, `nodejs`, and `node.js` resolve consistently.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Sensor does not start | Sensor service logs, runtime availability, pack registration. |
| Events are not created | Sensor credentials, trigger ref, trigger output schema, API/sensor token. |
| Sensor runs but does not receive live rule updates | Verify `ATTUNE_NOTIFIER_WS_URL`, notifier reachability, and WebSocket auth token validity. |
| Rules do not fire | Rule enabled state, trigger ref, rule criteria, executor logs. |
| Action gets missing parameters | Rule `action_params` templates and event payload fields. |
| Sensor keeps restarting | Sensor detail stderr tail, sensor placement, active rules, and `core.alert` events. |

## Related

- [Writing and Managing Rules](Writing-and-Managing-Rules)
- [Writing Actions](Writing-Actions)
- [Runtime Authoring Guide](Runtime-Authoring-Guide)
- [Runtime Environments](Runtime-Environments)
- [Writing Dashboards](Writing-Dashboards)
- [Pack Developer Guide](Pack-Developer-Guide)
- [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting)
- [Operational Visibility](Operational-Visibility)
