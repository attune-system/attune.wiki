# Data Caches

Data Caches store owner-scoped, versioned external business data for actions,
workflows, sensors, and operators to query deliberately. They are designed for
read-mostly datasets such as customer records, inventories, CMDB snapshots, and
lookup tables.

Data Caches are separate from:

| Facility | Use it for |
| --- | --- |
| Data Caches | High-cardinality, versioned external datasets queried through the cache API or client. |
| Keys and Secrets | Small configuration values and credentials, optionally encrypted and delivered to authorized executions. |
| Artifacts | Execution outputs such as files, logs, progress, URLs, and structured results. |

Cache values are plain business data. They are never injected into action
parameter stdin or treated as secrets. Do not store credentials or secret
material in a Data Cache.

## Ownership and namespaces

A cache is identified by an owner scope and a normalized namespace. Owner
selection is explicit on CLI and API requests:

| Owner type | Owner reference |
| --- | --- |
| `system` | Omitted. |
| `identity` | Omitted; resolves to the authenticated identity. |
| `pack` | Pack ref, such as `salesforce`. |
| `action` | Action ref, such as `salesforce.sync_users`. |
| `sensor` | Sensor ref, such as `salesforce.change_sensor`. |

Namespaces are lowercase logical dataset names, for example
`salesforce.users`. Owner scope and namespace are immutable. Create a new
namespace to change either one.

Each namespace has policy controls for:

- Freshness target.
- Maximum records and bytes per generation.
- Maximum retained bytes and generations.
- Maximum concurrent staging generations.

Deleting a namespace tombstones it immediately. The supervisor then removes
its generations and entries in bounded batches. Until cleanup completes, the
owner record may still be protected by cache references.

## Deploying namespaces with packs

Packs can deploy cache namespace metadata from `caches/*.yaml`. Cache
definitions load after actions and sensors so component owners can be resolved:

```yaml
ref: salesforce.users
namespace: users
owner_type: action
owner_ref: salesforce.refresh_users
freshness_target_seconds: 3600
max_records_per_generation: 200000
max_generation_bytes: 536870912
max_retained_bytes: 2147483648
max_retained_generations: 5
max_staging_generations: 2
```

`owner_type` may be `pack`, `action`, or `sensor`. The owner must belong to the
installing pack; pack files cannot create system-, identity-, or cross-pack
cache namespaces. `ref` is the stable pack-qualified identity of the
definition, while `namespace` is the queryable cache name.

Reinstalling a pack updates policy in place and preserves the live namespace
ID and generations. Changing the owner or namespace of an existing definition
is rejected; add a new definition instead. Removing a definition tombstones
only that pack-managed namespace. API-created namespaces are not mistaken for
removed pack definitions.

Removing a cache-owning action or sensor, or deleting its pack, tombstones the
affected namespaces in the same database transaction before deleting the
owner. The supervisor drains the retained data asynchronously. Reinstalling
the pack may create a new live definition while the old tombstoned generation
history is still being reclaimed.

## Generations and publication

Every published dataset is an immutable generation:

| State | Meaning |
| --- | --- |
| `staging` | A refresh has begun and numbered chunks may be uploaded. |
| `ready` | Upload is sealed and validated but not visible as the active dataset. |
| `active` | The generation serves unpinned reads. |
| `retired` | A newer generation is active; this generation remains readable until its retention deadline. |
| `failed` | The refresh cannot be published. |

Publication is copy-on-write:

1. Begin a staging generation with a unique `client_refresh_id`, expected
   chunk count, and the active generation observed by the caller.
2. Upload numbered chunks. Entries contain `external_id`, JSON `value`, and
   optional source metadata.
3. Seal the generation. Attune verifies chunk continuity, declared counts,
   byte totals, duplicates, and namespace quotas.
4. Promote the ready generation using the same expected-active guard.
5. Attune atomically activates the new generation and retires the old one.

If another refresh wins first, promotion returns
`cache_precondition_failed` rather than overwriting newer data. Abandon a
refresh that should not proceed.

## Reading cache entries

Three bounded read patterns are available:

| Pattern | Behavior |
| --- | --- |
| Point lookup | Returns one external ID from the active or explicitly pinned generation. |
| Multi-ID lookup | Returns a bounded set of entries and reports missing IDs separately. |
| Cursor scan | Returns a page ordered bytewise by external ID, with an opaque cursor pinned to one generation. |

Point and multi-ID lookups place external IDs in the request body so they are
not exposed in URL access logs.

A scan's first response includes `generation_id`, `next_cursor`, and
`cursor_expires_at`. Send both `generation` and `cursor` on the next request.
The cursor is integrity-protected and cannot be reused with another namespace,
generation, or page shape.

Traversal expires at the earliest of the generation's `readable_until`, the
configured traversal window, or the cursor token expiry. If the pinned
generation is no longer readable, the API returns `snapshot_expired`; restart
the scan from the active generation. Attune never silently turns an expired
snapshot into an empty final page.

Read responses report whether the active generation is stale. Set
`require_fresh=true` when stale data must fail with `cache_stale`. An
uninitialized namespace returns `cache_not_populated`.

## Web UI

Open **Data Caches** at `/caches`. It is a sibling of **Keys & Secrets**, not a
mode inside it.

The web UI supports:

- Owner-scoped namespace browsing and policy management.
- Freshness, population, record-count, size, and active-generation health.
- Generation history and lifecycle status.
- Point, multi-ID, and paged entry reads.
- Bounded manual imports and refresh lifecycle operations.

The page and its controls require the matching `caches` permissions. Large
scheduled refreshes should run through an action or the CLI rather than a
browser session.

## CLI

All namespace-addressed commands require an explicit owner selector.

```bash
# Namespace policy
attune cache namespace create salesforce.users \
  --owner-type pack --owner-pack-ref salesforce
attune cache namespace list \
  --owner-type pack --owner-pack-ref salesforce
attune cache namespace show salesforce.users \
  --owner-type pack --owner-pack-ref salesforce

# Bounded reads
attune cache entry get salesforce.users 005xx \
  --owner-type pack --owner-pack-ref salesforce
attune cache entry get-many salesforce.users \
  --owner-type pack --owner-pack-ref salesforce \
  --external-id 005xx --external-id-file ids.txt
attune cache entry scan salesforce.users \
  --owner-type pack --owner-pack-ref salesforce

# Stream a pinned generation without materializing the whole dataset
attune --output ndjson cache entry scan salesforce.users \
  --owner-type pack --owner-pack-ref salesforce --all > users.ndjson
```

For a manual copy-on-write refresh:

```bash
attune cache refresh begin salesforce.users \
  --owner-type pack --owner-pack-ref salesforce \
  --expected-chunk-count 2 --expect-empty

attune cache refresh upload salesforce.users 123 \
  --owner-type pack --owner-pack-ref salesforce \
  --chunk-index 0 --file users-part-0.ndjson

attune cache refresh seal salesforce.users 123 \
  --owner-type pack --owner-pack-ref salesforce

attune cache refresh promote salesforce.users 123 \
  --owner-type pack --owner-pack-ref salesforce --expect-empty
```

`refresh apply --input <ndjson>` performs the same lifecycle with bounded
chunking. It still requires an expected active generation or `--expect-empty`;
it never force-promotes over concurrent work. Use `refresh abort ... --yes` to
abandon an incomplete refresh.

With `--output ndjson`, scan entries are written one per stdout line while
generation and cursor metadata go to stderr.

## API

The complete schemas and response definitions are in
[openapi.json](openapi.json) and the live Swagger UI at `/docs`.

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/v1/cache/namespaces` | `caches:read` | List visible namespaces for an owner. |
| `POST` | `/api/v1/cache/namespaces` | `caches:create` | Create a namespace and policy. |
| `GET` | `/api/v1/cache/namespaces/{namespace}` | `caches:read` | Read namespace health and policy. |
| `PUT` | `/api/v1/cache/namespaces/{namespace}` | `caches:update` | Update mutable policy fields. |
| `DELETE` | `/api/v1/cache/namespaces/{namespace}` | `caches:delete` | Tombstone a namespace for cleanup. |
| `GET` | `/api/v1/cache/namespaces/{namespace}/entries` | `caches:read` | Read one cursor page. |
| `POST` | `/api/v1/cache/namespaces/{namespace}/entries/lookup` | `caches:read` | Point lookup. |
| `POST` | `/api/v1/cache/namespaces/{namespace}/entries/lookup-many` | `caches:read` | Bounded multi-ID lookup. |
| `GET` | `/api/v1/cache/namespaces/{namespace}/generations` | `caches:read` | List generation history. |
| `POST` | `/api/v1/cache/namespaces/{namespace}/generations` | `caches:create` | Begin a staging generation. |
| `GET` | `/api/v1/cache/namespaces/{namespace}/generations/{generation_id}` | `caches:read` | Read generation metadata. |
| `PUT` | `/api/v1/cache/namespaces/{namespace}/generations/{generation_id}/chunks/{chunk_index}` | `caches:update` | Upload one numbered chunk. |
| `POST` | `/api/v1/cache/namespaces/{namespace}/generations/{generation_id}/seal` | `caches:update` | Validate and seal the upload. |
| `POST` | `/api/v1/cache/namespaces/{namespace}/generations/{generation_id}/promote` | `caches:update` | Atomically publish the generation. |
| `POST` | `/api/v1/cache/namespaces/{namespace}/generations/{generation_id}/abandon` | `caches:update` | Abandon the refresh. |

Owner fields are query parameters on `GET` and `DELETE` requests and JSON body
fields on mutation and lookup requests. `expected_active_generation_id` is a
required field when beginning or promoting a generation; explicit `null`
means the caller expects the namespace to be unpopulated.

Example point lookup:

```http
POST /api/v1/cache/namespaces/salesforce.users/entries/lookup
Authorization: Bearer <token>
Content-Type: application/json

{
  "owner_type": "pack",
  "owner_ref": "salesforce",
  "external_id": "005xx",
  "require_fresh": true
}
```

## RBAC and runtime access

Data Caches use the dedicated `caches` resource. Cache permissions do not
imply key access, and key permissions do not imply cache access.

Grants can be constrained by owner type, owner ref, and namespace:

```yaml
grants:
  - resource: caches
    actions: [read]
    constraints:
      owner_types: [pack]
      owner_refs: [salesforce]
      refs: [salesforce.users]
```

The reserved execution permission ref `standard` grants cache **read** access
only for the executing action and pack scopes. Workflow child executions also
receive read scope for the containing workflow action and pack. Cache refresh,
policy, and deletion operations require explicit named grants.

Execution cache access is opt-in: an action receives `ATTUNE_API_TOKEN` only
when its execution has permission set refs. Empty or invalid execution
authority fails closed. Managed sensors receive signed cache authority scoped
to the exact sensor and pack grants they need; they do not inherit the
triggering identity's roles.

Actions and sensors should use the Attune runtime client rather than assembling
requests manually. Cache records remain API data and are never mixed into
secret parameter delivery.

## Retention and operations

`attune-supervisor` manages cache lifecycle work:

- Expiring abandoned staging generations.
- Preserving the active generation and still-readable retired snapshots.
- Removing expired entries in bounded batches.
- Deleting empty generations and tombstoned namespaces.
- Reporting stale or unpopulated namespaces through cache health state.

Run at least one supervisor instance in every deployment. Multiple instances
are safe because maintenance uses the supervisor advisory lock.

Choose quotas that allow one active generation, any required readable retired
generation, and a new staging generation during refresh. Monitor stale
namespaces, failed refreshes, retained bytes, staging counts, and supervisor
health. Treat repeated promotion conflicts as concurrent-writer coordination
problems rather than retrying without the expected-active guard.

## Error codes

Cache-specific conflict and validation responses include stable machine codes:

| Code | Meaning |
| --- | --- |
| `cache_not_populated` | The namespace has no active generation. |
| `cache_stale` | `require_fresh=true` rejected stale data. |
| `snapshot_expired` | A pinned generation or cursor is no longer readable. |
| `cache_cursor_invalid` | Cursor integrity, namespace, generation, or page shape is invalid. |
| `cache_precondition_failed` | The expected active generation no longer matches. |
| `cache_conflict` | The requested lifecycle transition conflicts with current state. |
| `cache_quota_exceeded` | A namespace, generation, staging, or retained-data quota would be exceeded. |
| `cache_duplicate_external_id` | An ingest contains duplicate external IDs; identifiers are not echoed. |
| `namespace_deleted` | The namespace is tombstoned and pending cleanup. |

Authorization failures intentionally avoid revealing whether an inaccessible
namespace or generation exists.

## Related

- [API Reference](API-Reference)
- [CLI Reference](CLI-Reference)
- [Permissions and RBAC](Permissions-and-RBAC)
- [Supervisor Operations](Supervisor-Operations)
