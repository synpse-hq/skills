---
name: synpse-triage
description: >-
  Triage Synpse monitoring incidents, offline devices, and failing container
  workloads end to end using read-only diagnostics first. Prefer the
  authenticated Synpse MCP server when available (incidents, monitors,
  heartbeats, live/historical telemetry, allocations, container logs, and
  read-only SSH); fall back to the synpse CLI when MCP is unavailable.
---

# Synpse Incident & Device Triage

Follow a structured, strictly read-only evidence loop to pinpoint why a Synpse
device went offline, a monitor fired, or a container workload is unhealthy.

```text
incidents & monitors -> device status -> live & historical telemetry -> allocations & logs -> read-only SSH
```

## Tooling selection (MCP first, CLI fallback)

1. **Prefer Synpse MCP when connected and authenticated.** Incident lists,
   device monitors, uptime heartbeats, and telemetry history are exposed
   directly via MCP.
2. **Fall back to `synpse` CLI** if MCP is unavailable, or when you need live
   streaming logs (`synpse application logs -f`) or an interactive shell.

## MCP triage loop (preferred)

1. **Gather incident & monitor state:**
   - Call `list_incidents` (optionally filtered by `resource: "deviceMonitor" | "application"`,
     `monitor`, or `application`).
   - If a monitor is involved, call `list_device_monitors` / `get_device_monitor`
     and `get_monitor_heartbeats` (`monitor`, `since: "1h"` up to `"24h"`) to
     confirm failure pattern and uptime percentage.
2. **Check affected devices:**
   - Call `get_device` for each affected device to verify `status`, `lastSeenAt`,
     OS/agent version, labels, and scheduled applications.
   - If the device is online, call `get_device_live_metrics` and
     `get_device_metrics_history` (`window: "lastHour"` or `"last6Hours"`) to
     rule out CPU saturation, OOM pressure, full disk, or thermal throttling.
3. **Check application allocations & logs:**
   - Call `get_application_allocations` for the affected application to identify
     crashing, restarting, or unscheduled allocations.
   - Call `get_container_logs` (`application`, `container`, `device`, `tail: 200`)
     to inspect recent stdout/stderr errors.
4. **Targeted read-only SSH checks (only if root cause is still unclear):**
   - Call `exec_device_ssh` strictly with non-destructive diagnostic commands:
     - `systemctl status synpse-agent --no-pager`
     - `df -h && free -h`
     - `docker ps -a --no-trunc`
     - `dmesg -T | tail -n 40`
     - `journalctl -u synpse-agent -n 80 --no-pager`
5. **Report clearly before taking any corrective action:**
   - **Root cause** backed by concrete timestamps, metrics, or log lines
   - **Blast radius** (affected devices, applications, monitors)
   - **Proposed remediation** (exact YAML diff, restart, or command) and wait
     for explicit user approval before running any mutating tool.

## CLI fallback (when MCP is unavailable)

```bash
# Check device inventory and filter offline nodes
synpse devices list --filter status=offline -o json
synpse device inspect <device-name-or-id> -o json

# Check resource pressure before moving to SSH
synpse device metrics <device-name-or-id> -o json
synpse device metrics history <device-name-or-id> --window last6Hours -o json

# Inspect applications and tail/follow container logs
synpse application list -o json
synpse application inspect <app-name-or-id> -o json
synpse application logs <app-name-or-id> -d <device-name> -t 200
synpse application logs <app-name-or-id> -d <device-name> -f

# Open SSH for deeper host diagnostics
synpse ssh <device-name-or-id>
```

Interpret sources, timestamps, missing metrics, and historical aggregates using
[synpse-telemetry](https://github.com/synpse-hq/skills/blob/main/skills/synpse-telemetry/SKILL.md). Stored fallback data can remain
available when the device is offline.

## Safety rules

- **Read-only diagnosis does not authorize remediation.** Do not call
  `restart_application`, `update_application_spec`, `delete_*`,
  `synpse device restart`, or mutating SSH commands unless the user explicitly
  asked you to fix/apply the change.
- Never print secret values or copy sensitive files into chat.

## References

- Synpse Docs: https://docs.synpse.net
- Cloud Console: https://cloud.synpse.net
