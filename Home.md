# Attune Manual

Attune is an event-driven automation and orchestration platform. Use this wiki as the operational manual for installing, administering, extending, and operating Attune.

![Attune web client dashboard](screenshots/Home.png)

## Start here

| If you are... | Start with | Then read |
| --- | --- | --- |
| New to Attune | [What is Attune?](What-is-Attune.md) | [Core Concepts](Core-Concepts.md), [Architecture](Architecture.md) |
| A site admin | [Admin Quick Start](Admin-Quick-Start.md) | [Configuration](Configuration.md), [SSO Configuration](SSO-Configuration.md), [Permissions and RBAC](Permissions-and-RBAC.md), [Pack Administration](Pack-Administration.md) |
| A pack developer | [Pack Developer Guide](Pack-Developer-Guide.md) | [Writing Actions](Writing-Actions.md), [Writing Sensors](Writing-Sensors.md), [Writing and Managing Rules](Writing-and-Managing-Rules.md), [Writing Workflows](Writing-Workflows.md) |
| An SRE/operator | [Deployment Overview](Deployment-Overview.md) | [Docker Operations](Docker-Operations.md), [Kubernetes Operations](Kubernetes-Operations.md), [Operational Visibility](Operational-Visibility.md), [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md) |
| An automation/API user | [CLI Reference](CLI-Reference.md) | [API Reference](API-Reference.md), [YAML Reference](YAML-Reference.md) |

## Manuals

### Core orientation

- [What is Attune?](What-is-Attune.md)
- [Architecture](Architecture.md)
- [Core Concepts](Core-Concepts.md)

### Site administration

- [Admin Quick Start](Admin-Quick-Start.md)
- [Configuration](Configuration.md)
- [Authentication and Identity](Authentication-and-Identity.md)
- [SSO Configuration](SSO-Configuration.md)
- [Permissions and RBAC](Permissions-and-RBAC.md)
- [Pack Administration](Pack-Administration.md)
- [Queue Administration](Queue-Administration.md)
- [Artifact Administration](Artifact-Administration.md)
- [User and Team Operations](User-and-Team-Operations.md)

### Pack development

- [Pack Developer Guide](Pack-Developer-Guide.md)
- [Writing Actions](Writing-Actions.md)
- [Writing Sensors](Writing-Sensors.md)
- [Writing and Managing Rules](Writing-and-Managing-Rules.md)
- [Writing Workflows](Writing-Workflows.md)
- [Using Pack Actions in Workflows](Using-Pack-Actions-in-Workflows.md)
- [Pack Testing and Release](Pack-Testing-and-Release.md)
- [Runtime Environments](Runtime-Environments.md)

### SRE and operations

- [Deployment Overview](Deployment-Overview.md)
- [Docker Operations](Docker-Operations.md)
- [Kubernetes Operations](Kubernetes-Operations.md)
- [Operational Visibility](Operational-Visibility.md)
- [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md)
- [Backup and Recovery](Backup-and-Recovery.md)
- [Performance and Scaling](Performance-and-Scaling.md)
- [Security Operations](Security-Operations.md)

### Reference

- [CLI Reference](CLI-Reference.md)
- [API Reference](API-Reference.md)
- [Configuration Reference](Configuration-Reference.md)
- [YAML Reference](YAML-Reference.md)
- [Glossary](Glossary.md)
- [Troubleshooting Index](Troubleshooting-Index.md)
- [Wiki Maintenance](Wiki-Maintenance.md)

## Find common tasks

| Task | Page |
| --- | --- |
| Start a local Docker environment | [Admin Quick Start](Admin-Quick-Start.md) |
| Configure production secrets | [Configuration](Configuration.md) |
| Add users or identity providers | [Authentication and Identity](Authentication-and-Identity.md), [SSO Configuration](SSO-Configuration.md) |
| Grant access to users or agents | [Permissions and RBAC](Permissions-and-RBAC.md) |
| Install a pack from an index or Git repository | [Pack Administration](Pack-Administration.md) |
| Write an action that accepts secrets safely | [Writing Actions](Writing-Actions.md) |
| Write a sensor and emit events | [Writing Sensors](Writing-Sensors.md) |
| Connect events to actions with rules | [Writing and Managing Rules](Writing-and-Managing-Rules.md) |
| Build a workflow from actions in multiple packs | [Using Pack Actions in Workflows](Using-Pack-Actions-in-Workflows.md) |
| Operate queues and retry failed work | [Queue Administration](Queue-Administration.md) |
| Troubleshoot workers, sensors, or RabbitMQ queues | [Operational Visibility](Operational-Visibility.md), [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md) |
| Run Attune on Kubernetes | [Kubernetes Operations](Kubernetes-Operations.md) |
| Use the CLI or MCP server | [CLI Reference](CLI-Reference.md) |

## Maintenance note

This wiki is a synthesized manual. The project `docs/` directory remains the deeper implementation documentation, and `work-summary/` remains historical development context. When facts differ, prefer current code/configuration and update the wiki with user-facing behavior.
