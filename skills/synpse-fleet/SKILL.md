---
name: synpse-fleet
description: >-
  Inspect and manage a Synpse edge device fleet: list devices, check
  online/offline health, filter by labels, inspect hardware specs (CPU, GPU,
  OS, IP, agent version), spot resource hotspots, manage device labels, and
  trigger agent updates or reboots. Prefer the authenticated Synpse MCP server
  when available; fall back to the synpse CLI when MCP is unavailable or for
  CLI-only lifecycle actions (agent upgrade, device reboot, project switching).
---

# Synpse Fleet Management

Use this skill to inventory devices, check fleet health, update device labels,
and spot CPU/memory/disk/GPU hotspots across a Synpse project.

## Tooling selection (MCP first, CLI fallback)

1. **Prefer Synpse MCP when connected and authenticated.** Check whether Synpse
   MCP tools (`list_devices`, `get_device`, `get_fleet_metrics`, `list_projects`)
   are available and return data without auth errors.
2. **Fall back to `synpse` CLI** only when:
   - Synpse MCP is not connected or not authenticated, **or**
   - You need a CLI-only lifecycle operation (`synpse device update` for agent
     OTA upgrades, `synpse device restart` for reboots, `synpse device delete`,
     or `synpse project select`).
3. If both MCP and CLI are used in the same session, verify they target the same
   controller URL and project.

## MCP workflow (preferred)

1. **Confirm active project (if needed):** If a tool reports no project is
   selected, call `list_projects` to show accessible projects and ask which
   project to target (or reconnect with `?project=<id>` / `X-Synpse-Project`).
2. **List or search devices:**
   - Call `list_devices` (supports `search` and `limit`, default 50, max 200)
     for inventory, online/offline status, OS/arch, IP, agent version, CPU/GPUs,
     labels, and `lastSeenAt`.
   - Call `get_device` with `device: "<name-or-id>"` for full hardware info,
     environment variable keys (values are redacted), tunnels, and scheduled
     applications.
3. **Spot fleet-wide hotspots:**
   - Call `get_fleet_metrics` (supports `search`, `labelKey`, `labelValue`,
     `limit`) to fetch live CPU, memory, disk, and GPU utilization across online
     devices in a single call.
   - Flag offline devices (include time since `lastSeenAt`) and hotspots
     (CPU ≥ 80%, Memory ≥ 85%, Disk ≥ 85%, GPU temp ≥ 80°C, or scrape errors).
   - If devices are offline or unhealthy, cross-check `list_incidents`.
4. **Manage device labels (mutating — confirm with user first):**
   - `set_device_label` (`device`, `key`, `value`)
   - `delete_device_label` (`device`, `key`)
5. **Visual output:**
   - On MCP Apps hosts (such as T3 Code with Codex or Claude Code 2.1.301+),
     `list_devices` and `get_fleet_metrics` automatically render an interactive
     fleet card inline.
   - On hosts without MCP Apps, summarize in a clean Markdown table or render an
     HTML dashboard if the host provides visual rendering tools.

## CLI fallback & CLI-only operations

Verify authentication before running CLI commands:

```bash
synpse devices list -o json
```

If unauthenticated, instruct the user to run `synpse config` (or set
`SYNPSE_ACCESS_KEY`, `SYNPSE_PROJECT`, and optionally `SYNPSE_CONTROLLER_URI`).

Common commands:

```bash
# List all projects / switch active project
synpse project list
synpse project select

# List devices (table, json, or yaml)
synpse devices list
synpse devices list -o json
synpse devices list --filter status=online --filter labels.env=prod

# Inspect a single device (hardware, labels, status)
synpse device inspect <device-name-or-id> -o json

# Rank latest stored telemetry across the project; inspect timestamps for freshness
synpse device metrics fleet --sort cpu --limit 20 -o json

# CLI-only lifecycle actions (require explicit user confirmation!)
synpse device update <device-name-or-id> --desired-agent-version <version>
synpse device update <device-name-or-id> --new-name <new-name>
synpse device restart <device-name-or-id>
synpse device delete <device-name-or-id>
```

Global flags available on every `synpse` command:
- `-o table|json|yaml` — machine-readable output (prefer `-o json` for scripts/agents)
- `--project <id-or-name>` / `SYNPSE_PROJECT`
- `--namespace <id-or-name>` / `SYNPSE_NAMESPACE`
- `--controller-uri <url>` / `SYNPSE_CONTROLLER_URI` (default `https://cloud.synpse.net/api`)
- `--access-key <key>` / `SYNPSE_ACCESS_KEY`

For detailed snapshots, history, units, and freshness rules, read
[synpse-telemetry](https://github.com/synpse-hq/skills/blob/main/skills/synpse-telemetry/SKILL.md).

## Safety rules

- Start read-only (`list_devices`, `get_device`, `get_fleet_metrics`).
- Never mutate labels, upgrade agents, reboot, or delete devices without
  explicit user confirmation.

## References

- Synpse Docs: https://docs.synpse.net
- Cloud Console: https://cloud.synpse.net
- MCP endpoint: `https://cloud.synpse.net/api/mcp`
