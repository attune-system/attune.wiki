# Pack Developer Guide

Packs are the unit of reuse in Attune. A good pack is self-contained, declarative, testable, and explicit about its runtime, configuration, permissions, and operational behavior.

## Pack layout

```text
my_pack/
  pack.yaml
  README.md
  permission_sets/
    executor.yaml
  actions/
    do_thing.yaml
    do_thing.py
    workflows/
      deploy.workflow.yaml
  sensors/
    poller.yaml
    poller.py
  triggers/
    item_detected.yaml
  runtimes/
    python.yaml
  queues/
    item_queue.yaml
  tests/
```

## Component loading order

Attune loads pack components in dependency order:

```text
permission sets -> runtimes -> triggers -> actions and workflow definitions -> work queues -> sensors
```

This allows actions to reference runtimes, queues to reference actions, and sensors to emit known trigger refs. Rules are managed through the API, CLI, or UI; the current pack loader does not import `rules/*.yaml`.

## Pack manifest

`pack.yaml` identifies the pack:

```yaml
ref: my_pack
label: My Pack
description: Example automation pack
version: 0.1.0
enabled: true
```

Use lowercase stable refs. Changing refs breaks action, workflow, key, artifact, rule, and queue references.

## Configuration and secrets

Pack config is for non-secret settings. Keys are for sensitive values.

Good:

```yaml
conf_schema:
  base_url:
    type: string
    required: true
```

Then create a pack-scoped key for the token:

```bash
attune key create --ref my_pack.api_token --name "API Token" --value "secret" --encrypt --owner-type pack --owner-pack-ref my_pack
```

Actions and workflows can access keys only when their execution token permission refs allow it, typically through `standard` for same-pack action/pack-scoped keys.

## Flat schemas

Attune uses a flat schema format for parameters, output, config, queue items, and trigger payloads:

```yaml
parameters:
  message:
    type: string
    required: true
  retries:
    type: integer
    default: 3
  token:
    type: string
    secret: true
```

Do not write external-facing schemas in legacy JSON Schema object/property form unless a specific API endpoint says it expects generated OpenAPI JSON Schema.

## Actions

Actions should:

- Read parameters from stdin as JSON unless there is a strong reason to use another format.
- Return JSON when downstream workflows need structured data.
- Write logs to stdout/stderr and structured artifacts for durable outputs.
- Avoid printing secrets.
- Declare `default_execution_permission_set_refs` only when the action needs Attune API access.
- Use worker placement constraints only when required.

See [Writing Actions](Writing-Actions.md).

## Sensors

Sensors should:

- Emit events with payloads matching trigger schemas.
- Use sensor/execution auth flows rather than user tokens.
- Keep external polling backoff and failure handling explicit.
- Avoid embedding credentials in sensor YAML.

See [Writing Sensors](Writing-Sensors.md).

## Workflows

Workflow actions use two files:

```text
actions/deploy.yaml
actions/workflows/deploy.workflow.yaml
```

The action YAML owns action metadata. The workflow YAML owns only the graph: `version`, `vars`, `tasks`, and `output_map`.

See [Writing Workflows](Writing-Workflows.md).

## Queues

Pack-owned queues live under `queues/*.yaml`. They can validate item payloads, shape action params, set concurrency/batch behavior, and define retry policy.

## Release checklist

- Pack refs and component refs are stable.
- Manifest version was bumped.
- Required runtime dependencies are declared and tested.
- Action/sensor schemas are flat and complete.
- Workflow task permission refs are intentional.
- Pack config avoids secrets.
- Tests or example executions cover common paths.
- README explains install, config, and key creation.

## Related

- [Pack Administration](Pack-Administration.md)
- [Writing Actions](Writing-Actions.md)
- [Runtime Environments](Runtime-Environments.md)
