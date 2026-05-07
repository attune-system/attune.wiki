# Writing Workflows

Workflows compose actions into a graph with transitions, publish directives, retries, concurrency, and human-in-the-loop inquiries.

## File model

Workflow actions use companion files:

```text
actions/deploy.yaml
actions/workflows/deploy.workflow.yaml
```

`actions/deploy.yaml` contains action-level metadata:

```yaml
ref: my_pack.deploy
label: Deploy
description: Deploy an application
enabled: true
workflow_file: workflows/deploy.workflow.yaml
parameters:
  service:
    type: string
    required: true
default_execution_permission_set_refs:
  - standard
```

`actions/workflows/deploy.workflow.yaml` contains graph-only workflow data:

```yaml
version: "1.0"
vars:
  attempts: 0
tasks:
  - name: start
    action: core.echo
    input:
      message: "Deploying {{ parameters.service }}"
    next:
      - when: "{{ succeeded() }}"
        do:
          - finish
  - name: finish
    action: core.echo
    input:
      message: "Done"
output_map:
  service: "{{ parameters.service }}"
  status: "complete"
```

Do not duplicate action metadata inside the graph file.

## Tasks

Tasks are action invocations. Define them under `tasks` as a list; each item has `name`. They can include:

- `action`
- `input`
- `permission_set_refs`
- `next`
- `delay`
- `retry`
- `timeout`
- `with_items`
- `batch_size`
- `concurrency`
- `join`
- worker placement overrides

The UI model does not use task `type` or task-level `when`; conditions belong on transitions.

## Transitions

Use Orquesta-style `next` transitions:

```yaml
next:
  - when: "{{ succeeded() and result().code == 200 }}"
    publish:
      - deployment_id: "{{ result().deployment_id }}"
    do:
      - verify
  - when: "{{ failed() }}"
    do:
      - rollback
```

Omitting `when` makes the transition unconditional.

## Expression namespaces

Use canonical namespaces:

| Namespace | Example |
| --- | --- |
| `parameters` | `{{ parameters.service }}` |
| `workflow` | `{{ workflow.deployment_id }}` |
| `task` | `{{ task.start.result }}` |
| `config` | `{{ config.base_url }}` |
| `keystore` | `{{ keystore.api_token }}` |
| `item` | `{{ item.name }}` |
| `index` | `{{ index }}` |
| `system` | `{{ system.workflow_start }}` |

Aliases such as `vars`, `variables`, and `tasks` exist for compatibility, but new workflows should use canonical names.

## Type-preserving templates

A pure template preserves JSON type:

```yaml
input:
  body: "{{ item }}"
  count: "{{ length(workflow.items) }}"
```

If `item` is an object, `body` remains an object. Mixed strings remain strings:

```yaml
message: "Processing {{ item.name }}"
```

## Publish directives

Publish values can be strings, booleans, numbers, arrays, objects, or null:

```yaml
publish:
  - validated: true
  - count: "{{ length(result().items) }}"
  - details: "{{ result().details }}"
```

Published values are persisted in `workflow_execution.variables` and available through `workflow.*`.

## with_items

Use `with_items` to run a task over an array:

```yaml
tasks:
  - name: process_each
    action: my_pack.process
    with_items: "{{ parameters.items }}"
    concurrency: 3
    input:
      item: "{{ item }}"
      index: "{{ index }}"
```

All child execution rows are created up front. Only `concurrency` items are published initially; the executor publishes more as running items finish.

## Retries and timeouts

```yaml
retry:
  count: 3
  delay: 5
  backoff: exponential
  max_delay: 60
timeout: 300
```

Retries create new child executions preserving workflow lineage and original execution references.

## Inquiries

Use `core.ask` for human-in-the-loop steps. The scheduler creates an inquiry and pauses that child execution until the assignee responds or the inquiry times out.

Transition on response:

```yaml
next:
  - when: "{{ succeeded() and result().response.approved == true }}"
    do:
      - continue
  - when: "{{ timed_out() or failed() }}"
    do:
      - stop
```

## Related

- [Using Pack Actions in Workflows](Using-Pack-Actions-in-Workflows.md)
- [Permissions and RBAC](Permissions-and-RBAC.md)
- [YAML Reference](YAML-Reference.md)
