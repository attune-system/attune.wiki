# Pack Testing and Release

Pack testing should prove that metadata loads, dependencies install, actions/sensors run, and workflows behave correctly before the pack is installed in a shared Attune environment.

![Installed pack detail page used to verify release metadata and components](screenshots/Pack-Testing-and-Release.png)

## Local development paths

Use regular pack directories for versioned content and development bind mounts for fast iteration:

```text
packs/       # repository pack content
packs.dev/   # development override/bind-mounted packs
```

With Docker Compose, packs are mounted into services through volumes rather than copied into images.

## Test layers

| Layer | What to check |
| --- | --- |
| Static validation | YAML parses, refs are stable, schemas are flat, entrypoints exist. |
| Runtime setup | Dependencies install into `runtime_envs_dir`, not pack directories. |
| Action smoke tests | Actions accept stdin JSON and produce expected output format. |
| Sensor smoke tests | Sensor starts, authenticates, emits expected trigger payloads. |
| Workflow tests | Transitions, publish values, retries, with_items, inquiries, and output maps. |
| Install tests | Upload/install/register path works in Docker or staging. |

## Pack upload

Use upload for local pack release testing:

```bash
attune pack upload ./packs/my_pack
attune pack upload ./packs/my_pack --force
```

Use `--force` only when replacing existing content intentionally.

## Pack index metadata

For registry/index publishing, provide enough metadata for admins to decide whether to install:

- Ref, label, description, version.
- Source type (`git` or `archive`).
- Source URL and optional ref.
- Author/owner.
- Compatibility notes.
- Required runtimes and external services.
- Security notes for credentials/permissions.

## Release checklist

- Version bumped.
- README updated.
- CHANGELOG updated if present.
- All YAML examples reflect flat schemas.
- Required keys and config documented.
- Runtime dependencies are declared.
- Workflow files are graph-only.
- Action default permission refs reviewed.
- Tests run in a Docker-like environment.
- Pack can be installed from intended source.

## Related

- [Pack Developer Guide](Pack-Developer-Guide)
- [Pack Administration](Pack-Administration)
- [Runtime Authoring Guide](Runtime-Authoring-Guide)
- [Runtime Environments](Runtime-Environments)
