# CLI Reference

The `attune` CLI is the primary command-line interface for users, admins, CI/CD, and operators. The same crate also provides the `attune-mcp` server.

## Install from source

```bash
cargo install --path crates/cli
```

Development:

```bash
cargo build -p attune-cli
./target/debug/attune --help
./target/debug/attune-mcp --help
```

## Configuration

CLI config is stored under:

```text
~/.config/attune/config.yaml
```

If `XDG_CONFIG_HOME` is set, the CLI uses `$XDG_CONFIG_HOME/attune/config.yaml`.

Useful environment variables:

| Variable | Purpose |
| --- | --- |
| `ATTUNE_API_URL` | Override API endpoint. |
| `ATTUNE_PROFILE` | Select a saved profile. |
| `ATTUNE_API_TOKEN` | Execution-scoped token, preferred inside worker actions. |
| `ATTUNE_AUTH_TOKEN` | Non-interactive access token. |
| `ATTUNE_REFRESH_TOKEN` | Non-interactive refresh token. |
| `ATTUNE_LOGIN` / `ATTUNE_PASSWORD` | Non-interactive login for MCP/automation. |

## Global options

```bash
attune --api-url http://localhost:8080 <command>
attune -j <command>      # JSON output
attune -y <command>      # YAML output
attune -v <command>      # verbose logging
```

## Authentication

```bash
attune auth login --username test@attune.local
attune auth whoami
attune auth logout
```

## Packs

```bash
attune pack list
attune pack show core
attune pack create --ref my_pack
attune pack upload ./packs/my_pack
attune pack upload ./packs/my_pack --force
attune pack register /opt/attune/packs/my_pack
attune pack install https://example.com/pack.git --ref-spec v1.0.0
```

Pack upload works from a local workstation. Pack register requires the path to be visible from the API service.

## Pack indices

```bash
attune pack index list
attune pack index add <url>
attune pack index browse
attune pack index delete <id>
```

Use indices to manage trusted pack catalogs.

## Actions and executions

```bash
attune action list
attune action show core.echo
attune action execute core.echo --param message=hello
attune action execute core.echo --params-json '{"message":"hello"}'
attune action execute core.echo --param message=hello --watch
attune execution list
attune execution show <id>
attune execution watch <id>
```

Use `--watch` where available to follow long-running executions.

## Workflows

```bash
attune workflow upload actions/deploy.yaml
attune workflow upload actions/deploy.yaml --force
attune workflow list
attune workflow show my_pack.deploy
attune workflow delete my_pack.deploy --yes
```

Workflow upload reads `workflow_file` from the action YAML and uploads both action metadata and the companion graph file.

## Keys

```bash
attune key list
attune key show my_token
attune key show my_token --decrypt
attune key create --ref my_token --name "Token" --value "secret" --encrypt
attune key update my_token --value '{"host":"db","port":5432}'
attune key delete my_token --yes
```

Keys can store structured JSON, not just strings.

## Artifacts

```bash
attune artifact list
attune artifact list --execution 42
attune artifact show my_pack.build_log
attune artifact create --ref my_pack.build_log --scope action --owner my_pack.deploy --type file_text --name "Build Log"
attune artifact upload 1 ./output.log
attune artifact download 1 -o ./output.log
attune artifact version list 1
attune artifact version download 1 2 -o ./v2.log
```

## MCP server

`attune-mcp` exposes curated tools for actions, workflows, executions, queues, artifacts, events, and inquiries.

Stdio:

```bash
attune-mcp
```

HTTP:

```bash
attune-mcp --transport http --listen-addr 0.0.0.0:8090
```

Inside an Attune execution:

```bash
ATTUNE_API_URL=http://attune-api:8080 ATTUNE_API_TOKEN="$ATTUNE_API_TOKEN" attune-mcp
```

Direct event creation is intentionally not exposed through MCP.

## Related

- [API Reference](API-Reference.md)
- [Permissions and RBAC](Permissions-and-RBAC.md)
- [Using Pack Actions in Workflows](Using-Pack-Actions-in-Workflows.md)
