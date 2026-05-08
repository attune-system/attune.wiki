# Artifact Administration

Artifacts are versioned outputs associated with executions or reusable pack/action scopes. They can represent files, logs, progress, URLs, or structured data.

![Artifact list with filters, visibility, scope, owner, and download actions](screenshots/Artifact-Administration.png)

## Artifact types

Common categories:

- File artifacts: binary, text, image, data table.
- Progress artifacts: execution progress entries.
- URL artifacts: links to external results.
- Other artifacts: database-stored byte or JSON content versions.

## Storage model

The `artifact` row stores metadata and current structured data. The `artifact_version` row stores immutable content versions.

File-type versions store a relative file path under `artifacts_dir`, for example:

```text
<artifact-ref-with-dots-as-dirs>/v1.txt
```

Database-stored versions use byte or JSON columns.

## Visibility

Artifacts have `public` or `private` visibility.

- Progress artifacts default to `public` when visibility is omitted.
- Other artifact types default to `private`.
- Callers can override visibility explicitly.

Private artifacts are restricted by owner/scope or constrained grants. Public artifacts still require matching artifact permissions.

## Retention

Artifact version content is immutable after creation/allocation. The current automatic retention enforcement is version-count based: when `retention_policy` is `versions`, the database trigger removes oldest versions beyond `retention_limit`. Time-based policy values (`days`, `hours`, `minutes`) are stored but are not automatically pruned by the trigger.

## File-backed artifacts

Workers and actions can create file artifact versions and write directly to the shared artifact volume. After execution, the worker finalizes observed sizes. Delete operations remove disk files and clean empty parent directories.

## CLI examples

```bash
attune artifact list
attune artifact list --execution 42
attune artifact show mypack.build_log
attune artifact download 1 -o ./build.log
attune artifact version list 1
```

## Operational checks

- Ensure API and workers share the same artifact volume.
- Keep artifacts backed up if they are business records.
- Use private visibility for sensitive output.
- Use version-count retention limits for high-volume logs.
- Review artifact audit events for sensitive create/download/delete operations.

## Related

- [Permissions and RBAC](Permissions-and-RBAC.md)
- [Writing Actions](Writing-Actions.md)
- [Backup and Recovery](Backup-and-Recovery.md)
