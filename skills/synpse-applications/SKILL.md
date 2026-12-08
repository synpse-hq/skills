---
name: synpse-applications
description: >-
  Deploy, inspect, update, restart, delete, and read logs for Synpse
  declarative container applications and one-off jobs across edge devices.
  Prefer the authenticated Synpse MCP server for applications and recent logs;
  fall back to the synpse CLI when MCP is unavailable or for live log
  streaming (-f), file/URL deploys (synpse deploy -f), and one-off jobs
  (synpse run / synpse job).
---

# Synpse Applications & Jobs

Use this skill to deploy and manage declarative container workloads on Synpse
edge devices, check per-device rollout allocations, inspect container logs, and
run one-off jobs.

## Tooling selection (MCP first, CLI fallback)

1. **Prefer Synpse MCP when connected and authenticated.** Use MCP tools for
   listing/inspecting applications (`list_applications`, `get_application`),
   checking rollout status (`get_application_allocations`), reading recent
   container logs (`get_container_logs`), and creating/updating/restarting/deleting
   applications (`create_application`, `update_application_spec`,
   `restart_application`, `delete_application`).
2. **Fall back to `synpse` CLI** when:
   - Synpse MCP is not connected or not authenticated, **or**
   - You need CLI-only features:
     - **Live streaming logs** (`synpse application logs ... -f`)
     - **Deploying from a local file or URL with `--force`** (`synpse deploy -f app.yaml --force`)
     - **One-off Jobs** (`synpse run -f job.yaml`, `synpse job list|inspect|logs|stop|delete|prune`)
     - **Non-default namespaces** (`--namespace <name>`)
3. Always inspect existing applications (`list_applications` / `get_application`)
   before creating or mutating specs.

## MCP workflow (preferred)

### Read-only inspection

1. **List applications:** Call `list_applications` to see all applications,
   scheduling modes (`AllDevices`, `Conditional`, `NoDevices`), selectors, and
   container images.
2. **Inspect full spec:** Call `get_application` with
   `application: "<name-or-id>"` to inspect containers, ports, env vars, secret
   references (`fromSecret`), volumes, and application monitors.
3. **Check per-device rollout status:** Call `get_application_allocations` with
   `application: "<name-or-id>"` to see per-device states (`running`, `pending`,
   `failed`, `exited`), restart counts, and status messages.
4. **Read recent container logs:** Call `get_container_logs`:
   - `application`: application name or ID (required)
   - `container`: container name (optional if the application has only one container)
   - `device`: device name or ID (optional — defaults to the first scheduled device)
   - `tail`: lines to fetch (default `120`, max `1000`)

### Deploying & mutating applications (confirm with user first)

1. **Create a new application:** Call `create_application` with `yaml` matching
   the Synpse application schema (see [examples/application.yaml](examples/application.yaml)):
   - Requires `name` and at least one container in `spec.containers` (each with
     `name` and `image`) or exec in `spec.execs`.
   - `scheduling.type` supports `Conditional`, `AllDevices`, or `NoDevices`.
     When using `Conditional`, specify `scheduling.selectors` (key/value map
     matching device labels) or `scheduling.devices`.
   - Reference encrypted secrets via `env: [{ name: MY_VAR, fromSecret: secret-name }]`
     — never hardcode secret values in YAML.
2. **Update an existing application:** Fetch the current spec with
   `get_application` first, review the diff with the user, then call
   `update_application_spec` (`application`, `yaml`). This triggers an immediate
   rollout to scheduled devices.
3. **Force restart / redeploy:** Call `restart_application` (`application`).
4. **Delete an application:** Call `delete_application` (`application`). This
   stops and removes the workload from all scheduled devices.
5. **Verify rollout:** After any create, update, or restart, call
   `get_application_allocations` and (if needed) `get_container_logs` to confirm
   containers reach `running` cleanly.

## CLI fallback & CLI-only operations

### Declarative application deploy & logs

```bash
# List applications (table or JSON)
synpse ps
synpse application list -o json

# Inspect full application spec & status
synpse application inspect <app-name-or-id> -o yaml

# Deploy (create or update) from a local YAML file or URL
synpse deploy -f examples/application.yaml

# Force restart / fresh image pull even when YAML is unchanged
synpse deploy -f examples/application.yaml --force

# Quick create from CLI flags
synpse application create <name> --image ghcr.io/synpse-hq/hello-synpse-go --scheduler AllDevices

# Fetch or stream logs from a specific device/container
synpse application logs <app> -d <device> -c <container> -t 200
synpse application logs <app> -d <device> -c <container> -f

# Restart or delete an application (confirm with user first)
synpse application restart <app>
synpse application delete <app>
```

### One-off Jobs (CLI-only)

Jobs run containers to completion on matching devices (see
[examples/job.yaml](examples/job.yaml)):

```bash
# Run a one-off job from a YAML file or URL
synpse run -f examples/job.yaml
# (alias: synpse job run -f examples/job.yaml)

# List and inspect jobs
synpse job list -o json
synpse job inspect <job-name-or-id> -o yaml

# Fetch or follow job logs (-d is required for multi-device jobs)
synpse job logs <job-name-or-id> -d <device> -c <container> -t 200
synpse job logs <job-name-or-id> -d <device> -f

# Stop, delete, or prune finished jobs
synpse job stop <job-name-or-id>
synpse job delete <job-name-or-id>
synpse job prune
```

## YAML notes & pitfalls

- Use `scheduling:` (with `type` and `selectors`), not legacy keys, for both MCP
  and `synpse deploy -f`.
- If `scheduling.type` is omitted and `selectors` is empty, Synpse defaults to
  `NoDevices` (safe dry-run staging). If `selectors` is non-empty, Synpse
  defaults to `Conditional`.
- Device environment variables (e.g. `${SYNPSE_DEVICE_IP}`) can be interpolated
  in port mappings and env values.
- Never embed raw credentials in YAML; create a Synpse secret first (see
  `synpse-provisioning-and-secrets`) and reference it with `fromSecret`.

## Safety rules

- Always inspect current state (`list_applications`, `get_application`,
  `get_application_allocations`) before proposing edits.
- Never create, update, restart, delete applications, or run/stop/prune jobs
  without explicit user confirmation — especially when `scheduling.type` is
  `AllDevices`.

## Examples

- [examples/application.yaml](examples/application.yaml) — declarative
  container application with label scheduling, ports, volumes, and secret env var.
- [examples/job.yaml](examples/job.yaml) — one-off container job targeting
  devices by label selector.

## References

- Synpse Docs: https://docs.synpse.net
- Cloud Console: https://cloud.synpse.net
- MCP endpoint: `https://cloud.synpse.net/api/mcp`
