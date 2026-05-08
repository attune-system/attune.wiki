# Runtime Environments

Runtime environments isolate per-pack dependencies from pack files and from other packs.

![Runtimes and workers page showing worker capacity and supported runtimes](screenshots/Runtime-Environments.png)

## Runtime definitions

Runtime YAML files live under `runtimes/*.yaml`. Runtime refs usually look like:

```text
core.shell
core.python
core.nodejs
```

A runtime with an empty execution config is native: the entrypoint is executed directly. A runtime with interpreter config runs the entrypoint through that interpreter.

Native runtime example:

```yaml
ref: my_pack.native
name: Native
aliases: [native, builtin, standalone]
description: Execute compiled binaries directly without an interpreter.
distributions:
  verification:
    always_available: true
    check_required: false
installation:
  build_required: false
  system_native: true
execution_config: {}
```

Interpreter runtime example:

```yaml
ref: my_pack.python
name: Python
aliases: [python, python3]
description: Python runtime with isolated per-pack virtual environments.
distributions:
  verification:
    commands:
      - binary: python3
        args: ["--version"]
        exit_code: 0
        pattern: "Python 3\\."
        priority: 1
  min_version: "3.10"
  recommended_version: "3.12"
execution_config:
  interpreter:
    binary: python3
    args: ["-u"]
    file_extension: ".py"
  environment:
    env_type: virtualenv
    create_command: [python3, -m, venv, --copies, "{env_dir}"]
    interpreter_path: "{env_dir}/bin/python3"
  dependencies:
    manifest_file: requirements.txt
    install_command: ["{interpreter}", -m, pip, install, -r, "{manifest_path}"]
  env_vars:
    PYTHONPATH:
      operation: prepend
      value: "{pack_dir}/lib"
      separator: ":"
```

## Runtime versions

Actions and sensors can declare constraints:

```yaml
runtime_version: ">=3.12,<4.0"
```

A bare version such as `3.12` is treated as a compatible minor constraint. Standard workers verify registered runtime versions at startup; executions and sensors select the highest locally available compatible version.

Runtime definitions can include version-specific entries. The worker verifies each version and marks it available before the scheduler can select it:

```yaml
versions:
  - version: "3.11"
    distributions:
      verification:
        commands:
          - binary: python3.11
            args: ["--version"]
            exit_code: 0
            pattern: "Python 3\\.11\\."
            priority: 1
    execution_config:
      interpreter:
        binary: python3.11
        args: ["-u"]
        file_extension: ".py"
      environment:
        env_type: virtualenv
        create_command: [python3.11, -m, venv, --copies, "{env_dir}"]
        interpreter_path: "{env_dir}/bin/python3.11"
      dependencies:
        manifest_file: requirements.txt
        install_command: ["{interpreter}", -m, pip, install, -r, "{manifest_path}"]
  - version: "3.12"
    is_default: true
    distributions:
      verification:
        commands:
          - binary: python3.12
            args: ["--version"]
            exit_code: 0
            pattern: "Python 3\\.12\\."
            priority: 1
    execution_config:
      interpreter:
        binary: python3.12
        args: ["-u"]
        file_extension: ".py"
      environment:
        env_type: virtualenv
        create_command: [python3.12, -m, venv, --copies, "{env_dir}"]
        interpreter_path: "{env_dir}/bin/python3.12"
      dependencies:
        manifest_file: requirements.txt
        install_command: ["{interpreter}", -m, pip, install, -r, "{manifest_path}"]
```

## Environment location

Runtime environments are outside pack directories:

```text
{runtime_envs_dir}/{pack_ref}/{runtime_name}
{runtime_envs_dir}/{pack_ref}/{runtime_name}-{version}
```

In Docker this is usually:

```text
/opt/attune/runtime_envs
```

This keeps pack directories read-only and lets multiple workers share installed dependencies.

## Python

Python environments should use virtualenvs with copies, not symlinks, in shared Docker volumes:

```bash
python3 -m venv --copies {env_dir}
```

Install dependencies into `{env_dir}`, not `{pack_dir}`.

## Node.js

Node dependencies should install under the runtime env directory, for example:

```bash
npm install --prefix {env_dir}
```

Set `NODE_PATH` through runtime env vars if actions need Node module lookup from the isolated env.

## Agent runtime auto-detection

`attune-agent` probes the container for interpreters such as shell, Python, Node.js, Ruby, Go, Java, R, and Perl. It then:

1. Sets `ATTUNE_WORKER_RUNTIMES` from detected runtimes unless explicitly set.
2. Registers detected runtimes dynamically if the database lacks them.
3. Starts in agent mode and registers structured runtime capabilities.

Use `--detect-only` to inspect what the agent would detect.

## Operational notes

- Workers proactively set up environments at startup and on pack registration events.
- The worker can repair broken Python virtualenv interpreter symlinks by recreating the environment.
- Agent mode skips some proactive setup and creates environments lazily on demand.
- API setup is best-effort; workers are authoritative for execution-time environments.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Action cannot import dependency | Runtime env path, dependency install command, `NODE_PATH`/venv activation. |
| Wrong interpreter version | Runtime version constraints, worker verification results, available versions. |
| Env path inside pack | Runtime create/install command should use `{env_dir}`. |
| Agent did not detect runtime | Container PATH, interpreter binary name, explicit `ATTUNE_WORKER_RUNTIMES`. |

## Related

- [Writing Actions](Writing-Actions.md)
- [Writing Sensors](Writing-Sensors.md)
- [Docker Operations](Docker-Operations.md)
