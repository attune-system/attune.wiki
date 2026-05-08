# Core Concepts

This page defines the terms used throughout Attune.

![Attune dashboard with primary domain objects and activity](screenshots/Core-Concepts.png)

## Packs

A **pack** is the deployable unit for automation content. Packs can include actions, sensors, triggers, rules, runtimes, workflow definitions, work queues, configuration schema, tests, and documentation.

Pack refs identify ownership and are used in component refs:

```text
core.echo
my_pack.deploy
```

## Runtimes and runtime versions

A **runtime** describes how an action or sensor executes. Common runtimes include shell, Python, Node.js, native binaries, and auto-detected agent runtimes. Runtime versions allow constraints such as `>=3.12` or `~20`.

Runtime environments are created outside pack directories under the configured runtime env root, usually:

```text
/opt/attune/runtime_envs/<pack_ref>/<runtime_name>
/opt/attune/runtime_envs/<pack_ref>/<runtime_name>-<version>
```

## Actions

An **action** is a single executable unit. It has metadata YAML and an implementation file. Actions receive flat JSON parameters through stdin by default and return text, JSON, YAML, or JSONL output.

Actions can declare:

- Parameter and output schemas.
- Runtime and runtime version constraints.
- Default execution permission set refs.
- Required worker runtimes.
- Worker placement constraints.
- Artifact usage.

## Executions

An **execution** is a single action or workflow run. Execution config is a flat JSON object of parameters; do not wrap parameters under a `parameters` key.

Execution statuses include requested, scheduling, scheduled, running, completed, failed, canceling, cancelled, timeout, and abandoned. For workflow tasks, child executions are linked to a parent workflow execution.

## Workflows

A **workflow** is an action linked to a workflow definition file. The action YAML owns user-facing metadata and the workflow YAML owns the graph:

```text
actions/deploy.yaml
actions/workflows/deploy.workflow.yaml
```

Tasks are action invocations. Transitions live in `next` arrays with optional `when`, `publish`, and `do` fields.

## Sensors and triggers

A **sensor** monitors an external condition and emits events for a **trigger** type. Trigger definitions describe the event payload schema. Rules consume events by trigger ref.

## Events, rules, and enforcements

An **event** is an immutable trigger occurrence.

A **rule** maps events to actions or workflows. It can render action parameters from event data, pack config, and system values.

An **enforcement** records that a rule fired and whether it was processed or disabled.

## Inquiries

An **inquiry** is a human-in-the-loop input or approval. It can be assigned to an identity, and only that assignee can respond. Execution-scoped tokens cannot answer inquiries they created.

## Keys

A **key** stores scoped config or secret data. Values are JSON, so they can be strings, objects, arrays, numbers, or booleans. Encrypted values use the shared Attune crypto format.

## Artifacts

An **artifact** is execution output: files, logs, progress entries, URLs, or structured data. Artifacts have visibility:

- `public`: readable by authenticated identities with matching artifact permissions.
- `private`: restricted by owner/scope or constrained permissions.

Progress artifacts default to public when visibility is omitted. Other artifact types default to private.

## Work queues

A **work queue** stores durable business work items. The executor leases ready queue items and dispatches an action. The action reports queue acknowledgement details in its execution result.

## Identities, roles, and permission sets

An **identity** is a user or service account. Roles and permissions grant access to resources. Permission sets can also be delegated to executions, allowing a worker action or AI agent to call back into Attune with narrowly scoped access.

The reserved execution permission ref `standard` grants only action/pack-scoped key and artifact access for the executing action and, for workflow children, the containing workflow action/pack.

## Next

- [Permissions and RBAC](Permissions-and-RBAC.md)
- [Pack Developer Guide](Pack-Developer-Guide.md)
- [Writing Workflows](Writing-Workflows.md)
