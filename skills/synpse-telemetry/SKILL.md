---
name: synpse-telemetry
description: >-
  Inspect live, historical, and fleet CPU, memory, swap, disk, network I/O,
  GPU, sensor, and container telemetry for Synpse edge devices. Prefer the
  authenticated Synpse MCP server when available; use synpse device metrics
  for CLI snapshots, history, and fleet hotspot ranking.
---

# Synpse Device Telemetry

Use telemetry to investigate resource pressure, compare devices, and correlate
host load with container workloads. Start with read-only metrics; use SSH when
telemetry leaves a specific OS-level question unanswered.

## Choose a data source

Prefer authenticated Synpse MCP tools when available. Otherwise use the
configured `synpse` CLI. If using both, verify the controller URL and project
match. Device telemetry does not require an SSH session.

Resolve names or IDs with `list_devices` or `synpse device list -o json` when
needed. `get_device` or `synpse device inspect <device> -o json` supplies static
hardware, agent version, status, and last-seen context.

## CLI workflow

Use `-o json` for agents so values keep API field names and numeric units.
The default table formats bytes and rates for people; YAML is also available.

```bash
# Live snapshot, including per-core CPU and detailed GPU, filesystem, NIC,
# temperature, fan, battery, and container readings when the agent supplies them
synpse device metrics <device-name-or-id> -o json

# Historical buckets, sorted oldest to newest (default window: lastHour)
synpse device metrics history <device-name-or-id> --window last6Hours -o json

# Project-wide stored telemetry, ranked on the server without scraping each host
synpse device metrics fleet --sort mem --limit 20 -o json
synpse device metrics fleet --sort disk_io --dir desc --limit 20 -o json
```

History windows are `last30Minutes`, `lastHour`, `last6Hours`, `last12Hours`,
`last24Hours`, and `lastWeek`. Fleet sorting supports `cpu`, `load`, `mem`,
`disk`, `net`, `disk_io`, `temp`, `containers`, `gpu`, and `timestamp`;
`--dir asc|desc` controls direction and `--limit` accepts 1–200 (default 50).
Use `--help` for current options. History and fleet accept `--refresh` to bypass
the controller's stored-query cache; this does not force a new agent reading.

These commands require a CLI and controller that expose telemetry. If the CLI
reports an unknown command, update it with `synpse update-cli` when authorized
or use the available MCP tools. If a controller reports an unsupported endpoint,
report that limitation; a lack of telemetry is not evidence of a healthy device.
Authentication errors should be resolved using the existing CLI configuration,
`SYNPSE_ACCESS_KEY`, `SYNPSE_PROJECT`, and `SYNPSE_CONTROLLER_URI`.

## MCP workflow

- `get_device_live_metrics` with `device: "<name-or-id>"` reads a snapshot.
- `get_device_metrics_history` with `device` and `window` reads trends. Compare
  its `averages`, `peaks`, and `recentPoints` to distinguish bursts from sustained
  pressure. Use the same window names as the CLI.
- `get_fleet_metrics` compares hosts; use the tool's advertised filters and
  limits. Check its response for source, timestamps, and scrape errors.
- Correlate hot hosts with `get_device` (scheduled applications) and
  `get_container_logs` for the busy or unhealthy workload.

On MCP Apps hosts, telemetry tools can render interactive cards and history
charts. Other hosts can summarize the evidence or chart the returned points.

## Read the results correctly

- **Freshness:** Live output includes `source` and `timestamp`. `source:
  "clickhouse"` means a stored fallback when the agent cannot be read; do not
  describe it as a fresh scrape. The controller briefly caches live snapshots.
  Fleet rows are stored snapshots from the recent lookback window, not a full
  inventory or proof of current connectivity. Check each row's timestamp and
  cross-check device status/last-seen data. Empty history or fleet output means
  no matching stored samples, not zero utilization.
- **Missing data:** Detailed arrays such as `gpus`, `filesystems`,
  `networkInterfaces`, `temperatures`, `fans`, and `containers`, plus `battery`,
  depend on hardware and agent support. Stored fallback has host aggregates
  without these breakdowns. An omitted field or a default zero can mean the
  metric was not collected; do not infer hardware absence or zero activity
  from it alone.
- **Units:** Live `*Bytes` values are bytes, `*BytesPerSec` values are bytes per
  second, `*BytesTotal` values are cumulative counters, temperature is Celsius,
  GPU power is watts, fans are RPM, and percentages use 0–100. Container CPU can
  exceed 100% when multiple cores are busy. Load averages are runnable/waiting
  work counts; compare them with `cpuCount`, not a percentage threshold.
- **History:** CLI output is an array of time buckets, not the MCP summary
  object. Fields such as `cpuTotalPercentageAvg`, `memUsedPercentAvg`,
  `swapUsedPercentAvg`, `diskIoUtilPercentAvg`, and `netRecvBytesPerSecAvg`
  describe buckets whose size grows with the window. Most fields are averages,
  but GPU utilization/VRAM utilization and `maxTemperatureAvg` are bucket maxima
  despite their suffix. Historical `gpuMemTotalAvg` is MiB; live
  `gpuMemTotalBytes` is bytes. A maximum across bucket averages is not the raw
  sample peak, and individual container/GPU histories are not returned.
- **CPU and disk:** High `cpuIowaitPercent` with high `diskIoUtilPercent` points
  toward storage pressure. Inspect per-filesystem capacity and I/O; one full
  data mount can matter even if the root filesystem is healthy.
- **Memory:** Rising `memUsedPercent` and swap across several buckets suggest
  sustained pressure. Correlate with container memory, limits, and host cache;
  a single high sample does not establish a leak.
- **GPU:** `gpus[].memUtilizationPercent` measures VRAM capacity used.
  `memBandwidthUtilizationPercent` measures memory-controller activity when
  supplied; they answer different questions. Check each GPU's compute, VRAM,
  temperature, and power together.
- **Containers:** Use `containers[]` CPU, memory, network/block I/O rates,
  state, health, and PIDs to locate workload pressure. Correlate with logs
  before proposing a restart or configuration change.

Report the device, source/timestamp or window, relevant values, and evidence
supporting the diagnosis. Telemetry inspection does not authorize remediation.

## References

- Synpse Docs: https://docs.synpse.net
- Cloud Console: https://cloud.synpse.net
