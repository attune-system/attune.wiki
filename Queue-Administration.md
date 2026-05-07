# Queue Administration

Work queues are durable business queues that dispatch queued items to actions. They are useful when work should be accepted independently from execution capacity or when processing needs retry, batching, coalescing, or sequential dispatch.

## Queue definition

A queue stores:

- Ref, label, and ownership.
- Dispatch target action.
- Default priority.
- Batch mode and batch size.
- Concurrency and cooldown settings.
- Pending-item update policy.
- Retry limit.
- Item schema.
- Action parameter templates.

Pack-loaded queues live in `queues/*.yaml` and are declarative. Queues without a pack owner are ad hoc.

## Item lifecycle

```text
queued/retry -> leased -> completed
                    -> failed
                    -> skipped
                    -> retry
```

`queued` and `retry` items are the mutable pending states; the API can edit or delete them before lease. The executor leases ready items by priority descending, then creation time, then ID.

## Dispatch parameters

Queue `action_params` are rendered with workflow-style templates. Available values include:

- `item`: single item payload.
- `items`: batch payload array.
- `queue_item`: metadata-rich single queue item for single-item dispatches.
- `queue_items`: metadata-rich leased item array.
- `queue`: queue metadata, not item payloads.
- `config`: pack config.

If `action_params` is empty, the dispatcher uses the default payload contract.

## Ack contract

The dispatched action reports queue item outcomes in `execution.result.queue_ack`. The executor validates the ack and updates queue items and dispatch lineage.

Use retry outcomes carefully. `config.dispatch.retry_limit` defaults to `0`, so a would-be retry after the first unsuccessful attempt becomes failed unless the queue allows retries.

## Coalescing and cooldown

Queue config can coalesce pending items into batches by a payload path and can apply an inter-execution delay for sequential queues. Sequential cooldown is meaningful only when resolved concurrency is `1`.

## Admin operations

- Enable/disable queue processing with `enabled`.
- Control new enqueues separately with `accepting_new_items`.
- Validate item payloads with `item_schema`.
- Inspect items with status filters such as pending (`queued`/`retry`), `leased`, and `failed`.
- Investigate mismatched executions from queue item details and execution results; dispatch lineage is maintained internally.
- Edit or delete only mutable pending items; terminal outcomes are set by the action `queue_ack`.

## Related

- [Monitoring and Troubleshooting](Monitoring-and-Troubleshooting.md)
- [API Reference](API-Reference.md)
- [YAML Reference](YAML-Reference.md)
