# Troubleshooting Index

Use this symptom index to find the right manual page quickly.

![Audit log used as an operational troubleshooting surface](screenshots/Troubleshooting-Index.png)

| Symptom | Start here |
| --- | --- |
| Cannot log in | [Authentication and Identity](Authentication-and-Identity) |
| User cannot see a pack/key/artifact | [Permissions and RBAC](Permissions-and-RBAC) |
| Pack upload fails | [Pack Administration](Pack-Administration) |
| Action gets no `ATTUNE_API_TOKEN` | [Permissions and RBAC](Permissions-and-RBAC), [Writing Actions](Writing-Actions) |
| Action cannot import Python/Node dependency | [Runtime Environments](Runtime-Environments) |
| No worker is eligible | [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting) |
| Worker or sensor worker is intentionally offline | [Operational Visibility](Operational-Visibility), [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting) |
| Execution becomes `abandoned` | [Operational Visibility](Operational-Visibility), [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting) |
| Sensor repeatedly exits or restarts | [Operational Visibility](Operational-Visibility), [Writing Sensors](Writing-Sensors) |
| Need to route Attune operational alerts | [Operational Visibility](Operational-Visibility), [Writing and Managing Rules](Writing-and-Managing-Rules) |
| Workflow transition does not fire | [Writing Workflows](Writing-Workflows), [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting) |
| Queue items remain pending | [Queue Administration](Queue-Administration), [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting) |
| Artifact download fails | [Artifact Administration](Artifact-Administration), [Permissions and RBAC](Permissions-and-RBAC) |
| WebSocket connection fails | [Authentication and Identity](Authentication-and-Identity), [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting) |
| Agent worker misses a runtime | [Runtime Environments](Runtime-Environments), [Kubernetes Operations](Kubernetes-Operations) |
| Docker pack files are stale | [Docker Operations](Docker-Operations), [Pack Administration](Pack-Administration) |
| Kubernetes install fails before app starts | [Kubernetes Operations](Kubernetes-Operations) |
| Need to restore data | [Backup and Recovery](Backup-and-Recovery) |
| Need to rotate secrets | [Security Operations](Security-Operations) |

## General triage order

1. Identify the failing entity: pack, action, execution, workflow, queue, artifact, sensor, or user.
2. Check the relevant service logs.
3. Check RBAC/permission refs before assuming code failure.
4. Check runtime/worker eligibility.
5. Check RabbitMQ and database health.
6. Reproduce with the CLI when UI behavior is unclear.

## Related

- [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting)
- [CLI Reference](CLI-Reference)
- [API Reference](API-Reference)
