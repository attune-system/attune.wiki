# YAML Reference

This page provides compact examples of Attune metadata YAML. Pack-installed metadata lives in a pack directory, including declarative `rules/*.yaml` files for trigger-to-action automation.

![Workflow builder raw YAML view showing action YAML and workflow YAML](screenshots/YAML-Reference.png)

## Pack layout

```text
my_pack/
  pack.yaml
  permission_sets/
    executor.yaml
  runtimes/
    python.yaml
  triggers/
    item_seen.yaml
  actions/
    fetch.yaml
    fetch.py
    workflows/
      deploy.workflow.yaml
  queues/
    items.yaml
  rules/
    on_item_seen.yaml
  sensors/
    poller.yaml
    poller.py
```

The pack loader imports components in dependency order: permission sets, runtimes, triggers, actions/workflow definitions, queues, rules, then sensors.

## Pack manifest

`pack.yaml`:

```yaml
ref: my_pack
label: My Pack
description: Example automation pack
version: 0.1.0
author: Automation Team
email: automation@example.com
enabled: true
tags:
  - examples
  - operations

conf_schema:
  base_url:
    type: string
    description: External API base URL.
    required: true
  default_timeout_seconds:
    type: integer
    default: 30
    minimum: 1
    maximum: 300

config:
  default_timeout_seconds: 30

runtime_deps:
  - python
  - shell

meta:
  category: operations
  repository_url: https://git.example.com/automation/my_pack
  documentation_url: https://docs.example.com/my_pack
```

Use `conf_schema` and `config` for non-secret settings. Deploy secrets as keys outside the pack.

## Permission set

`permission_sets/executor.yaml`:

```yaml
ref: my_pack.executor
label: My Pack Executor
description: Read and execute selected automation from my_pack.
grants:
  - resource: packs
    actions: [read]
    constraints:
      pack_refs: [my_pack]
  - resource: actions
    actions: [read, execute]
    constraints:
      pack_refs: [my_pack]
  - resource: artifacts
    actions: [read]
    constraints:
      pack_refs: [my_pack]
      visibility: [public]
```

Constrained execution permission set:

```yaml
ref: my_pack.agent_limited_tools
label: My Pack Agent Limited Tools
description: Delegate only selected API access to execution-scoped agents.
grants:
  - resource: actions
    actions: [read, execute]
    constraints:
      refs:
        - my_pack.safe_lookup
        - my_pack.create_ticket
  - resource: keys
    actions: [read, decrypt]
    constraints:
      owner_types: [pack]
      owner_refs: [my_pack]
      refs: [my_pack.api_credentials]
      encrypted: true
  - resource: artifacts
    actions: [read, create, update]
    constraints:
      pack_refs: [my_pack]
      owner_types: [pack, action]
      owner_refs: [my_pack, my_pack.agent_triage]
```

Supported grant resources include `packs`, `actions`, `queues`, `rules`, `triggers`, `executions`, `events`, `enforcements`, `inquiries`, `keys`, `artifacts`, `runtimes`, `workers`, `identities`, `permissions`, and `audit_log`.

## Runtime

Native runtime:

```yaml
ref: my_pack.native
name: Native
aliases: [native, builtin, standalone]
description: Execute compiled binaries directly.
distributions:
  verification:
    always_available: true
    check_required: false
execution_config: {}
```

Interpreted runtime with versions:

```yaml
ref: my_pack.python
name: Python
aliases: [python, python3]
description: Python runtime with isolated per-pack virtualenvs.
distributions:
  verification:
    commands:
      - binary: python3
        args: ["--version"]
        exit_code: 0
        pattern: "Python 3\\."
        priority: 1
execution_config:
  interpreter:
    binary: python3
    args: ["-u"]
    file_extension: ".py"
  environment:
    env_type: virtualenv
    create_command: [python3, -m, venv, --copies, "{env_dir}"]
    interpreter_path: "{env_dir}/bin/python3"
  dependencies:
    manifest_file: requirements.txt
    install_command: ["{interpreter}", -m, pip, install, -r, "{manifest_path}"]
  env_vars:
    PYTHONPATH:
      operation: prepend
      value: "{pack_dir}/lib"
      separator: ":"
versions:
  - version: "3.12"
    is_default: true
    distributions:
      verification:
        commands:
          - binary: python3.12
            args: ["--version"]
            exit_code: 0
            pattern: "Python 3\\.12\\."
            priority: 1
    execution_config:
      interpreter:
        binary: python3.12
        args: ["-u"]
        file_extension: ".py"
      environment:
        env_type: virtualenv
        create_command: [python3.12, -m, venv, --copies, "{env_dir}"]
        interpreter_path: "{env_dir}/bin/python3.12"
      dependencies:
        manifest_file: requirements.txt
        install_command: ["{interpreter}", -m, pip, install, -r, "{manifest_path}"]
```

## Trigger

Payload-only trigger:

```yaml
ref: my_pack.item_seen
label: Item Seen
description: Item was detected.
enabled: true
output:
  item_id:
    type: string
    required: true
  source:
    type: string
```

Configurable trigger:

```yaml
ref: my_pack.ticket_poll
label: Ticket Poll
description: Poll an external ticket system.
enabled: true
parameters:
  query:
    type: string
    required: true
  interval_seconds:
    type: integer
    default: 60
    minimum: 5
output:
  ticket_id:
    type: string
    required: true
  priority:
    type: string
  status:
    type: string
```

## Action

Normal action:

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
log_retention_policy: versions
log_retention_limit: 4
parameters:
  url:
    type: string
    required: true
  timeout_seconds:
    type: integer
    default: 30
  token:
    type: string
    secret: true
output:
  status:
    type: integer
  body:
    type: string
```

Action with execution API access and worker placement:

```yaml
ref: my_pack.agent_triage
label: Agent Triage
enabled: true
runner_type: shell
entry_point: agent_triage.sh
parameter_delivery: stdin
parameter_format: json
output_format: json
accesses_mcp: true
default_execution_permission_set_refs:
  - standard
  - my_pack.agent_limited_tools
log_retention_policy: versions
log_retention_limit: 4
required_worker_runtimes:
  node: ">=20"
worker_selector:
  pool: agent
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
parameters:
  incident_id:
    type: string
    required: true
output:
  summary:
    type: string
```

## Workflow action

Action wrapper at `actions/deploy.yaml`:

```yaml
ref: my_pack.deploy
label: Deploy
description: Deployment workflow
enabled: true
workflow_file: workflows/deploy.workflow.yaml
default_execution_permission_set_refs:
  - standard
parameters:
  service:
    type: string
    required: true
output:
  status:
    type: string
  deployment_id:
    type: string
tags:
  - deployment
```

Graph file at `actions/workflows/deploy.workflow.yaml`:

```yaml
version: "1.0"
vars:
  deployment_id: null
tasks:
  - name: start
    action: core.echo
    input:
      message: "Deploying {{ parameters.service }}"
    next:
      - when: "{{ succeeded() }}"
        publish:
          - deployment_id: "{{ result().message }}"
        do:
          - verify
  - name: verify
    action: my_pack.fetch
    permission_set_refs:
      - standard
    input:
      url: "{{ config.base_url }}/deployments/{{ workflow.deployment_id }}"
    retry:
      count: 3
      delay: 5
      backoff: exponential
    timeout: 120
output_map:
  status: complete
  deployment_id: "{{ workflow.deployment_id }}"
```

## Queue

Single-item queue:

```yaml
ref: my_pack.items
label: Item Queue
enabled: true
accepting_new_items: true
dispatch_action: my_pack.process_item
batch_mode: single
default_priority: 0
allow_pending_update: true
update_strategy: merge_patch
item_schema:
  item_id:
    type: string
    required: true
action_params:
  item: "{{ item }}"
  queue_item: "{{ queue_item }}"
config:
  dispatch:
    concurrency:
      source: literal
      value: 2
    retry_limit: 1
  ack_contract:
    version: 1
```

Batch queue with coalescing and tunables:

```yaml
ref: my_pack.order_batches
label: Order Batches
dispatch_action: my_pack.process_orders
batch_mode: batch
default_priority: 50
item_schema:
  order_id:
    type: string
    required: true
  region:
    type: string
action_params:
  orders: "{{ items }}"
  queue_items: "{{ queue_items }}"
  queue:
    ref: "{{ queue.ref }}"
    leased_item_count: "{{ queue.leased_item_count }}"
    ack_contract_version: "{{ queue.ack_contract_version }}"
config:
  dispatch:
    concurrency:
      source: pack_config
      path: queues.orders.concurrency
      fallback: 2
    batch_size:
      source: keystore
      key_ref: my_pack.dispatch_limits
      path: batch_size
      fallback: 10
    retry_limit: 2
    coalescing:
      enabled: true
      group_by_path: region
      across_priorities: false
  ack_contract:
    version: 1
```

## Sensor

Python sensor:

```yaml
ref: my_pack.poller
label: Poller
description: Poll external API
enabled: true
runner_type: python
runtime_version: ">=3.12"
entry_point: poller.py
trigger_type: my_pack.item_seen
log_retention_policy: versions
log_retention_limit: 4
worker_selector:
  location: edge-site-nyc
worker_tolerations:
  - key: dedicated
    operator: equal
    value: sensors
    effect: no_schedule
worker_affinity:
  preferred:
    - weight: 50
      preference:
        match_labels:
          network: internal
parameters:
  check_interval_seconds:
    type: integer
    default: 30
config:
  page_size: 100
```

Native multi-trigger sensor:

```yaml
ref: my_pack.ticket_sensor
label: Ticket Sensor
enabled: true
runner_type: native
entry_point: my-pack-ticket-sensor
trigger_types:
  - my_pack.ticket_created
  - my_pack.ticket_updated
parameters:
  check_interval_seconds:
    type: integer
    default: 10
poll_interval: 10
meta:
  owner: sre
```

Sensor placement fields use the same shape as action placement fields, but they match sensor-worker `sensor.labels` and `sensor.taints`.

## Rule

`rules/on_item_seen.yaml`:

Rules can be deployed with a pack under `rules/*.yaml`. Pack-loaded rules are non-ad-hoc and are reconciled on pack reload.

```yaml
ref: my_pack.on_item_seen
label: On Item Seen
description: Run fetch when an item event arrives.
trigger_ref: my_pack.item_seen
action_ref: my_pack.fetch
enabled: true
conditions:
  expression: "{{ event.payload.source == \"external\" }}"
trigger_params: {}
action_params:
  url: "{{ pack.config.base_url }}/items/{{ event.payload.item_id }}"
```

Rule with trigger configuration:

```yaml
ref: my_pack.poll_high_priority_tickets
label: Poll High Priority Tickets
trigger_ref: my_pack.ticket_poll
action_ref: my_pack.agent_triage
enabled: true
trigger_params:
  query: "priority:high"
  interval_seconds: 30
conditions:
  - field: priority
    operator: contains
    value: high
action_params:
  incident_id: "{{ event.payload.ticket_id }}"
  prompt: "Triage ticket {{ event.payload.ticket_id }}"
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

- [Pack Developer Guide](Pack-Developer-Guide.md)
- [Writing Actions](Writing-Actions.md)
- [Writing Sensors](Writing-Sensors.md)
- [Writing and Managing Rules](Writing-and-Managing-Rules.md)
- [Writing Workflows](Writing-Workflows.md)
- [Queue Administration](Queue-Administration.md)
- [Permissions and RBAC](Permissions-and-RBAC.md)
