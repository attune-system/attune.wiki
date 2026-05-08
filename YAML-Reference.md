# YAML Reference

This page provides compact examples of common Attune YAML files.

![Workflow builder raw YAML view showing action YAML and workflow YAML](screenshots/YAML-Reference.png)

## Pack manifest

```yaml
ref: my_pack
label: My Pack
description: Example pack
version: 0.1.0
conf_schema:
  base_url:
    type: string
    required: true
```

## Action

```yaml
ref: my_pack.fetch
label: Fetch
description: Fetch a resource
enabled: true
runner_type: python
runtime_version: ">=3.12"
entry_point: fetch.py
parameter_delivery: stdin
parameter_format: json
output_format: json
default_execution_permission_set_refs:
  - standard
parameters:
  url:
    type: string
    required: true
output:
  status:
    type: integer
  body:
    type: string
```

## Sensor

```yaml
ref: my_pack.poller
label: Poller
description: Poll external API
enabled: true
runner_type: python
entry_point: poller.py
trigger_type: my_pack.item_seen
```

## Trigger

```yaml
ref: my_pack.item_seen
label: Item Seen
description: Item was detected
output:
  item_id:
    type: string
    required: true
```

## Rule API payload example

The current pack loader does not import `rules/*.yaml`. Use this shape as an authoring reference for API/UI rule payloads, not as a pack-installed file.

```yaml
ref: my_pack.on_item_seen
pack_ref: my_pack
label: On Item Seen
trigger_ref: my_pack.item_seen
action_ref: my_pack.fetch
enabled: true
action_params:
  url: "{{ event.payload.url }}"
```

## Workflow action

```yaml
ref: my_pack.deploy
label: Deploy
description: Deployment workflow
enabled: true
workflow_file: workflows/deploy.workflow.yaml
parameters:
  service:
    type: string
    required: true
```

## Workflow graph

```yaml
version: "1.0"
vars: {}
tasks:
  - name: echo
    action: core.echo
    input:
      message: "Deploying {{ parameters.service }}"
    next:
      - when: "{{ succeeded() }}"
        publish:
          - echo_result: "{{ result() }}"
        do:
          - done
  - name: done
    action: core.echo
    input:
      message: "Done"
output_map:
  result: "{{ workflow.echo_result }}"
```

## Queue

```yaml
ref: my_pack.items
label: Item Queue
enabled: true
accepting_new_items: true
dispatch_action: my_pack.process_item
batch_mode: single
default_priority: 0
item_schema:
  item_id:
    type: string
    required: true
action_params:
  item: "{{ item }}"
config:
  dispatch:
    concurrency:
      source: literal
      value: 2
    retry_limit: 1
```

## Runtime

```yaml
ref: my_pack.python
name: Python
execution_config:
  interpreter:
    binary: python3
  environment:
    env_type: virtualenv
    create_command:
      - python3
      - "-m"
      - venv
      - "--copies"
      - "{env_dir}"
    interpreter_path: "{env_dir}/bin/python3"
  dependencies:
    manifest_file: requirements.txt
    install_command:
      - "{interpreter}"
      - "-m"
      - pip
      - install
      - "-r"
      - "{manifest_path}"
```

## Flat schema reminder

Use:

```yaml
parameters:
  url:
    type: string
    required: true
```

Not:

```yaml
parameters:
  type: object
  properties:
    url:
      type: string
  required:
    - url
```

## Related

- [Writing Actions](Writing-Actions.md)
- [Writing and Managing Rules](Writing-and-Managing-Rules.md)
- [Writing Workflows](Writing-Workflows.md)
- [Queue Administration](Queue-Administration.md)
