# Wiki Maintenance

This wiki is the user-facing manual for Attune. It is maintained separately from the main repository docs, but its source facts come from the main codebase, `docs/`, and selected `work-summary/` material.

## Source policy

Use sources in this order:

1. Current code, migrations, config, pack YAML, Docker Compose, Helm chart, and CLI behavior.
2. Canonical `docs/` pages.
3. Recent/current `work-summary/` implementation summaries.
4. Older work summaries only as historical clues.

Do not copy `work-summary/` wholesale. It is a development history archive, not a manual.

## Source map

| Wiki area | Primary source areas |
| --- | --- |
| Architecture | `docs/architecture/`, Docker/agent/Kubernetes docs, service code/config. |
| Administration | `docs/configuration/`, `docs/authentication/`, `docs/deployment/`, pack/queue/artifact docs. |
| Pack development | `docs/action-development-guide.md`, `docs/actions/`, `docs/packs/`, `docs/sensors/`, `docs/workflows/`. |
| Pack indices | `attune-system/index` schema, builder, validator, automation contract, and current registry client/installer code. |
| SRE operations | Deployment docs, Docker/Kubernetes quickrefs, queue/worker/RabbitMQ docs, performance docs. |
| Reference | CLI docs, API docs, YAML examples, current project conventions. |
| Current behavior recovery | Targeted `work-summary/` files for agent workers, workflows, queues, artifacts, RBAC, pack install, runtime versions, LDAP/OIDC, audit logs. |

## Style conventions

- Write for users first: admins, pack developers, SREs, automation users, and AI-agent workflow authors.
- Prefer task-oriented pages over implementation chronology.
- Use stable page names with hyphens.
- Use relative wiki links with `.md` suffix.
- Keep examples current with flat schemas and stdin JSON action parameters.
- Add "Related" sections at the end of pages.
- Avoid unverified old claims such as obsolete table counts, schema names, or legacy workflow coordinator behavior.

## Currency checks

When updating a page, verify:

- Current Docker Compose services and volumes.
- Current config key names and environment override format.
- Current CLI command names and flags.
- Current action/schema/workflow YAML conventions.
- Current RBAC and execution-token behavior.
- Current pack loading order.
- Current artifact and queue behavior.

## Link checks

From the repository root:

```bash
python - <<'PY'
from pathlib import Path
import re
root = Path('wiki')
files = {p.name for p in root.glob('*.md')}
missing = []
for p in root.glob('*.md'):
    text = p.read_text()
    for link in re.findall(r'\\[[^\\]]+\\]\\(([^)]+\\.md)\\)', text):
        target = link.split('#', 1)[0]
        if target and target not in files:
            missing.append((p.name, link))
if missing:
    for item in missing:
        print(item)
    raise SystemExit(1)
print('wiki links ok')
PY
```

## Related

- [Home](Home)
- [Glossary](Glossary)
