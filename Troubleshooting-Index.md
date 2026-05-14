# Troubleshooting Index

Use this symptom index to find the right manual page quickly.

![Audit log used as an operational troubleshooting surface](screenshots/Troubleshooting-Index.png)

| Symptom | Start here |
| --- | --- |
| Cannot log in | [Authentication and Identity](Authentication-and-Identity.md) |
| User cannot see a pack/key/artifact | [Permissions and RBAC](Permissions-and-RBAC.md) |
| Pack upload fails | [Pack Administration](Pack-Administration.md) |
| Action gets no `ATTUNE_API_TOKEN` | [Permissions and RBAC](Permissions-and-RBAC.md), [Writing Actions](Writing-Actions.md) |
| Action cannot import Python/Node dependency | [Runtime Environments](Runtime-Environments.md) |
| No worker is eligible | [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md) |
| Worker or sensor worker is intentionally offline | [Operational Visibility](Operational-Visibility.md), [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md) |
| Execution becomes `abandoned` | [Operational Visibility](Operational-Visibility.md), [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md) |
| Sensor repeatedly exits or restarts | [Operational Visibility](Operational-Visibility.md), [Writing Sensors](Writing-Sensors.md) |
| Need to route Attune operational alerts | [Operational Visibility](Operational-Visibility.md), [Writing and Managing Rules](Writing-and-Managing-Rules.md) |
| Workflow transition does not fire | [Writing Workflows](Writing-Workflows.md), [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md) |
| Queue items remain pending | [Queue Administration](Queue-Administration.md), [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md) |
| Artifact download fails | [Artifact Administration](Artifact-Administration.md), [Permissions and RBAC](Permissions-and-RBAC.md) |
| WebSocket connection fails | [Authentication and Identity](Authentication-and-Identity.md), [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md) |
| Agent worker misses a runtime | [Runtime Environments](Runtime-Environments.md), [Kubernetes Operations](Kubernetes-Operations.md) |
| Docker pack files are stale | [Docker Operations](Docker-Operations.md), [Pack Administration](Pack-Administration.md) |
| Kubernetes install fails before app starts | [Kubernetes Operations](Kubernetes-Operations.md) |
| Need to restore data | [Backup and Recovery](Backup-and-Recovery.md) |
| Need to rotate secrets | [Security Operations](Security-Operations.md) |

## General triage order

1. Identify the failing entity: pack, action, execution, workflow, queue, artifact, sensor, or user.
2. Check the relevant service logs.
3. Check RBAC/permission refs before assuming code failure.
4. Check runtime/worker eligibility.
5. Check RabbitMQ and database health.
6. Reproduce with the CLI when UI behavior is unclear.

## Related

- [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md)
- [CLI Reference](CLI-Reference.md)
- [API Reference](API-Reference.md)
