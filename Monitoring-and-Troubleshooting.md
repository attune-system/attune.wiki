# Monitoring and Troubleshooting

Start troubleshooting from the execution, then follow the event, queue, worker, and service paths.

## Health signals

| Area | Signal |
| --- | --- |
| API | HTTP health endpoint, request logs, auth/RBAC errors. |
| Executor | Rule processing, scheduling, workflow advancement, queue dispatch logs. |
| Worker | Registration, heartbeat, runtime verification, execution consume/complete logs. |
| Sensor | Sensor startup, external polling, event emission logs. |
| Notifier | WebSocket auth, LISTEN/NOTIFY subscription, client subscription errors. |
| PostgreSQL | Connections, hypertable chunk health, migrations, audit/history growth. |
| RabbitMQ | Queue depth, consumers, dead letters, publish/ack errors. |

## Execution troubleshooting path

1. Find the execution by ID, action ref, or time.
2. Check status and result.
3. Check parent/child relationship for workflow tasks.
4. Check worker assignment and heartbeat.
5. Check action stderr/log artifacts.
6. Check permission refs if `ATTUNE_API_TOKEN` is missing.
7. Check runtime env setup logs for dependency failures.
8. Check RabbitMQ queue depth if execution is stuck before running.

## Workflow troubleshooting

| Symptom | Check |
| --- | --- |
| Parent remains running | Child executions, terminal statuses, workflow advancement logs. |
| Transition did not fire | `when` expression, `result()` shape, published variable names. |
| Template value is string not object | Mixed string template vs pure `{{ expr }}`. |
| with_items stalls | In-flight children, pending requested siblings, concurrency value. |
| Inquiry does not resume | Assignee, response API, inquiry timeout, executor completion listener. |

## Queue troubleshooting

| Symptom | Check |
| --- | --- |
| New items rejected | Queue `accepting_new_items`, item schema, enqueue permissions. |
| Items stay queued | Queue `enabled`, resolved concurrency/batch settings, dispatcher logs. |
| Items leased but not running | Dispatch row status, RabbitMQ publish, executor recovery. |
| Items fail immediately | Action result `queue_ack`, retry limit, action errors. |
| Sequential queue too slow | `inter_execution_delay_seconds`, resolved concurrency. |

## Worker troubleshooting

| Symptom | Check |
| --- | --- |
| No eligible worker | Runtime name/version, required worker runtimes, labels, taints, affinity. |
| Worker disappears | Heartbeat, service logs, database connection, RabbitMQ connection. |
| Runtime unavailable | Version verification commands and interpreter paths. |
| Agent misses runtime | Container PATH, `--detect-only`, explicit runtime env override. |

## Notifier troubleshooting

- Confirm WebSocket clients authenticate without query tokens.
- Confirm browser clients send `attune.v1` and `attune.jwt.<jwt>` subprotocols.
- Confirm token has not expired.
- Confirm server serializes outgoing notifications with a `type` field.
- Confirm PostgreSQL listener uses batch subscription for all channels.

## Useful commands

```bash
docker compose logs --tail=200 executor
docker compose logs --tail=200 worker-shell
docker compose logs --tail=200 notifier
docker compose logs --tail=200 rabbitmq

attune execution list
attune execution show <id>
attune artifact list --execution <id>
```

## Related

- [Troubleshooting Index](Troubleshooting-Index.md)
- [Queue Administration](Queue-Administration.md)
- [Artifact Administration](Artifact-Administration.md)
