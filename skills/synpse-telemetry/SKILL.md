---
name: synpse-telemetry
description: >-
  Inspect live and historical CPU, memory, swap, disk, network I/O, GPU,
  temperature, and container telemetry for Synpse edge devices. Prefer the
  authenticated Synpse MCP server when available (live agent scrapes and
  ClickHouse time-series history); fall back to the synpse CLI when MCP is
  unavailable.
---

# Synpse Device Telemetry

Use this skill to inspect real-time metrics, diagnose resource spikes or memory
leaks over time, and correlate host load with running containers.

## Tooling selection (MCP first, CLI fallback)

1. **Strongly prefer Synpse MCP when connected and authenticated.** Live metric
   scrapes (`get_device_live_metrics`), fleet-wide telemetry (`get_fleet_metrics`),
   and historical ClickHouse queries (`get_device_metrics_history`) are native
   MCP tools with no direct `synpse` CLI equivalent.
2. **Fall back to `synpse` CLI** only when MCP is not connected/authenticated:
   use `synpse device inspect` for static hardware/status metadata and read-only
   shell probes over SSH if the user approves.

## MCP workflow (preferred)

1. **Resolve the device:** If the device name or ID is not given, call
   `list_devices` first to identify it.
2. **Fetch live snapshot:** Call `get_device_live_metrics` (`device: "<name-or-id>"`).
   This returns:
   - CPU: `cpuTotalPercent`, `cpuUserPercent`, `cpuSystemPercent`,
     `cpuIowaitPercent`, `cpuCoresPercent`, `loadAvg1`/`5`/`15`, `uptimeSeconds`
   - Memory & swap: `memUsedBytes`, `memTotalBytes`, `memBuffCacheBytes`,
     `memUsedPercent`, `swapUsedPercent`
   - Disk & I/O: `diskUsedPercent`, `diskFreeBytes`, `diskReadBytesPerSec`,
     `diskWriteBytesPerSec`, `diskIoUtilPercent`, `filesystems[]`
   - Network: `netSentBytesPerSec`, `netRecvBytesPerSec`, `networkInterfaces[]`
   - GPU & sensors: `gpuAvailable`, `gpuUtilizationPercent`, `gpuMemPercent`,
     `gpuTemperatureC`, `gpuPowerDrawW`, `maxTemperatureC`, `temperatures[]`
   - Containers: `containersRunning`, `containers[]` (per-container CPU & memory)
3. **Fetch historical trends:** Call `get_device_metrics_history` with:
   - `device: "<name-or-id>"`
   - `window`: one of `last30Minutes`, `lastHour`, `last6Hours`, `last12Hours`,
     `last24Hours`, `lastWeek`
   Compare `averages` vs `peaks` and inspect `recentPoints` to tell a brief
   spike apart from a sustained leak or baseline saturation.
4. **Compare across the fleet:** For multi-device hotspot analysis, call
   `get_fleet_metrics` (supports `search`, `labelKey`, `labelValue`, `limit`).
5. **Correlate with workloads:** When a device is hot, inspect `get_device`
   (scheduled apps) and `get_container_logs` for the heaviest container.
6. **Visual output:**
   - On MCP Apps hosts (such as T3 Code with Codex or Claude Code 2.1.301+),
     `get_device_live_metrics` and `get_device_metrics_history` render an
     interactive telemetry card with live gauges and an SVG history chart.
   - On hosts without MCP Apps, summarize peaks vs. averages concisely or render
     an inline chart if the host supports HTML visuals.

## CLI fallback (when MCP is unavailable)

The `synpse` CLI does not query ClickHouse metrics directly, so use device
inspection and (with user permission) read-only SSH probes:

```bash
# Check device status, hardware specs, and agent version
synpse device inspect <device-name-or-id> -o json

# Interactive SSH (if user wants live host inspection)
synpse ssh <device-name-or-id>
```

Once connected via SSH (or via read-only `exec_device_ssh` over MCP for deeper
OS-level counters), useful read-only commands are:
- `uptime && free -h && df -h`
- `docker stats --no-stream`
- `nvidia-smi` (on GPU nodes)
- `ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%mem | head -n 15`

## Interpretation checklist

- High `cpuIowaitPercent` + high `diskIoUtilPercent` → disk I/O bottleneck, not
  pure compute.
- High `memUsedPercent` with growing `swapUsedPercent` across `last6Hours` →
  memory leak or under-provisioned container; check `containers[]`.
- `diskUsedPercent >= 85%` → inspect Docker images/logs (`docker system df`)
  before the host becomes unschedulable.

## References

- Synpse Docs: https://docs.synpse.net
- Cloud Console: https://cloud.synpse.net
