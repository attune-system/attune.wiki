# Writing Actions

Actions are executable automation units. Each action has metadata YAML and an implementation file.

## Minimal action

`actions/echo.yaml`:

```yaml
ref: my_pack.echo
label: Echo
description: Echo a message
enabled: true
runner_type: shell
entry_point: echo.sh
parameter_delivery: stdin
parameter_format: json
output_format: json
parameters:
  message:
    type: string
    required: true
output:
  echoed:
    type: string
```

`actions/echo.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

params="$(cat)"
message="$(printf '%s' "$params" | jq -r '.message')"
printf '{"echoed":%s}\n' "$(printf '%s' "$message" | jq -R .)"
```

## Parameter contract

Execution config is a flat JSON object:

```json
{
  "message": "hello",
  "count": 3
}
```

Do not expect:

```json
{
  "parameters": {
    "message": "hello"
  }
}
```

The worker merges permitted secrets into the same top-level parameter object before delivery.

## Parameter delivery

Preferred:

```yaml
parameter_delivery: stdin
parameter_format: json
```

Stdin avoids exposing values through process listings. File delivery is available for tools that require a file path via `ATTUNE_PARAMETER_FILE`. There is no environment-variable parameter delivery mode; do not put secrets in custom environment variables.

## Output formats

Set `output_format` to control result parsing:

| Format | Result behavior |
| --- | --- |
| `text` | Captures stdout as text. |
| `json` | Parses stdout as JSON. |
| `yaml` | Parses stdout as YAML. |
| `jsonl` | Parses line-delimited JSON. |

Use JSON for workflow tasks so downstream transitions and templates can access fields through `result().field`.

## Standard environment variables

Actions receive:

| Variable | Purpose |
| --- | --- |
| `ATTUNE_ACTION` | Full action ref. |
| `ATTUNE_PACK_REF` | Owning pack ref. |
| `ATTUNE_EXEC_ID` | Execution ID. |
| `ATTUNE_API_URL` | API base URL. |
| `ATTUNE_API_TOKEN` | Present only when execution permission refs are non-empty. |
| `ATTUNE_ARTIFACTS_DIR` | Shared artifact directory. |
| `ATTUNE_RUNTIME_ENVS_DIR` | Shared runtime env root. |
| `ATTUNE_RULE` | Rule ref when rule-triggered. |
| `ATTUNE_TRIGGER` | Trigger ref when event-triggered. |

Do not assume `ATTUNE_API_TOKEN` exists. Actions should fail clearly if they require API access but were run without permission refs.

## Execution API access

Grant default execution access only when needed:

```yaml
default_execution_permission_set_refs:
  - standard
```

Use `standard` for same-pack/action key and artifact access. Use named permission sets for additional API access.

## Worker runtime requirements

An action's `runner_type` selects its main runtime. If a shell action also needs another runtime on the same worker, declare it:

```yaml
runner_type: shell
required_worker_runtimes:
  node: ">=20"
  python: "*"
```

## Worker placement

Use placement only when a workload needs specific worker capabilities:

```yaml
worker_selector:
  zone: us-east-1a
worker_tolerations:
  - key: gpu
    operator: exists
    effect: no_schedule
worker_affinity:
  preferred:
    - weight: 50
      preference:
        match_labels:
          disk: ssd
```

Manual executions and workflow tasks can override these fields.

## Artifacts

Use artifacts for durable outputs:

- File logs or reports.
- Progress indicators.
- URLs to external systems.
- Structured result snapshots.

For sensitive files, set private visibility.

## Best practices

- Read all stdin before parsing.
- Validate required parameters at the script boundary too.
- Return machine-readable JSON for workflows.
- Keep stdout reserved for declared output when using structured output formats.
- Send diagnostics to stderr.
- Never print raw secrets.
- Make retries idempotent where possible.

## Related

- [Runtime Environments](Runtime-Environments.md)
- [Permissions and RBAC](Permissions-and-RBAC.md)
- [Artifact Administration](Artifact-Administration.md)
