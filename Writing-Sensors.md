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

## Sensor metadata

```yaml
ref: my_pack.ticket_poller
label: Ticket Poller
description: Polls the ticket API
enabled: true
runner_type: python
entry_point: ticket_poller.py
trigger_types:
  - my_pack.ticket_created
```

Native sensors can use compiled binaries. Python/Node/shell sensors use runtime definitions and runtime environments like actions.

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
- Log enough context to debug failed polling.
- Shut down cleanly on service termination.
- Avoid blocking unrelated sensors.

## Runtime detection and workers

Sensor runtime assignment uses `runner_type`, defaulting to native when omitted. Runtime names are normalized, so aliases such as `node`, `nodejs`, and `node.js` resolve consistently.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Sensor does not start | Sensor service logs, runtime availability, pack registration. |
| Events are not created | Sensor credentials, trigger ref, trigger output schema, API/sensor token. |
| Rules do not fire | Rule enabled state, trigger ref, rule criteria, executor logs. |
| Action gets missing parameters | Rule `action_params` templates and event payload fields. |

## Related

- [Writing and Managing Rules](Writing-and-Managing-Rules.md)
- [Writing Actions](Writing-Actions.md)
- [Pack Developer Guide](Pack-Developer-Guide.md)
- [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md)
