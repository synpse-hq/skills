# Synpse Skills

Agent [Skills](https://agentskills.io/specification) that teach AI coding agents
(Claude Code, Codex, T3 Code, Cursor, OpenCode, Antigravity, and other
skill-aware harnesses) how to manage edge devices and IoT fleets with
[Synpse](https://synpse.net) — preferring the authenticated Synpse MCP server
when available, and falling back to the `synpse` CLI when MCP is unavailable or
a local runtime feature (interactive SSH, TCP/UDP port forwarding, `synpse cp`,
live `-f` log tailing, or one-off jobs) is required.

## Install all skills

With the [skills CLI](https://www.skills.sh):

```bash
npx skills add synpse-hq/skills
```

Add `-g` to install globally for all your agents. You can also use this repo as a
Claude Code plugin marketplace (see `.claude-plugin/marketplace.json`), or copy
any `skills/<name>/` folder into your agent's skills directory (for example
`.agents/skills/` or `~/.claude/skills/`). To install a single skill, use the
`--skill <name>` command shown under each section below.

## Skills

### `synpse-fleet`

Inspect and manage your Synpse edge device fleet: list devices, check
online/offline status, filter by labels or search queries, inspect hardware
specs (OS, arch, CPU, GPUs, IP, agent version), spot fleet-wide CPU/memory/disk
hotspots, manage device labels, and trigger agent upgrades or reboots when
authorized.

```bash
npx skills add synpse-hq/skills --skill synpse-fleet
```

### `synpse-telemetry`

Inspect live and historical CPU, memory, swap, disk, network I/O, GPU,
temperature, and per-container telemetry for Synpse devices. Uses MCP live
snapshots and ClickHouse history windows (`30m` to `7d`), renders interactive
MCP App charts in supported hosts (such as T3 Code), and supports CLI live
snapshots, history, and fleet hotspot ranking with `synpse device metrics`.
See the [telemetry skill](skills/synpse-telemetry/SKILL.md) for reading commands,
units, and freshness rules.

```bash
npx skills add synpse-hq/skills --skill synpse-telemetry
```

### `synpse-applications`

Deploy, update, inspect, restart, and troubleshoot declarative Synpse
applications (containers and exec workloads) and one-off jobs across edge
devices. Covers YAML application manifests, label-based scheduling
(`Conditional` vs `AllDevices`), allocations, container logs, and CLI job runs.

```bash
npx skills add synpse-hq/skills --skill synpse-applications
```

### `synpse-ssh-and-tunnels`

Run remote diagnostics, inspect or copy files on edge devices behind NAT without
public IPs, open interactive SSH sessions, and forward local TCP/UDP ports to
devices or private LAN hosts via `synpse device proxy`. Uses MCP for
non-interactive SSH commands and file reads, and the `synpse` CLI for
interactive shells, `synpse cp`, and local tunnels.

```bash
npx skills add synpse-hq/skills --skill synpse-ssh-and-tunnels
```

### `synpse-triage`

End-to-end read-only incident and workload triage: correlate Synpse monitoring
incidents, device monitors, and uptime heartbeats with device status, live and
historical telemetry, application allocations, container logs, and targeted
read-only SSH checks before proposing any remediation.

```bash
npx skills add synpse-hq/skills --skill synpse-triage
```

### `synpse-provisioning-and-secrets`

Onboard new edge devices with provisioning/registration tokens, manage
write-only encrypted secrets, and administer projects, namespaces, service
accounts, and RBAC without ever exposing plaintext secret values.

```bash
npx skills add synpse-hq/skills --skill synpse-provisioning-and-secrets
```

## Tooling preference

**Always prefer the Synpse MCP server when connected and authenticated.**

Use Synpse MCP first for:
- Project discovery, device inventory, hardware inspection, and label updates
- Fleet-wide and per-device live & historical telemetry (ClickHouse)
- Monitoring rules, uptime heartbeats, and incidents
- Declarative application CRUD, allocations, restarts, and recent container logs
- Write-only secret management and device provisioning tokens
- Targeted non-interactive SSH commands (`exec_device_ssh`) and read-only file
  inspection (`list_device_files`, `read_device_file`)

Fall back to (or use) the `synpse` CLI when:
- No Synpse MCP server is connected/authenticated, and `synpse` CLI is configured
- You need a capability that requires a local process or interactive TTY:
  - Interactive SSH shell (`synpse ssh <device>`)
  - Local TCP/UDP port-forwarding tunnels (`synpse device proxy`)
  - Uploading or downloading files (`synpse cp`)
  - Live-streaming container logs (`synpse application logs -f`)
  - One-off jobs (`synpse job run`, `synpse job logs`, `synpse job prune`)
  - Device agent OTA updates or reboots (`synpse device update`, `synpse device restart`)
  - Managing namespaces, SSH keys, roles, members, or service accounts

Before falling back to the CLI for operations MCP supports, confirm the MCP
tools are unavailable or unauthenticated. If both MCP and CLI are used, keep
both pointed at the same Synpse controller URL and project.

## MCP Setup

Synpse controllers expose a Streamable HTTP MCP endpoint at `/api/mcp` (default
cloud endpoint: `https://cloud.synpse.net/api/mcp`) supporting **OAuth 2.1**
(RFC 9728 discovery + Dynamic Client Registration), **Personal Access Keys**,
and **Service Account Keys**.

In **T3 Code** (**Settings → Tools**, with **Settings → Labs → MCP gateway**
enabled for shared OAuth across all providers), **Claude Code**, or **Codex**:

```json
{
  "mcpServers": {
    "synpse": {
      "url": "https://cloud.synpse.net/api/mcp"
    }
  }
}
```

Or with a scoped API key (`export SYNPSE_API_TOKEN="..."`):

```json
{
  "mcpServers": {
    "synpse": {
      "url": "https://cloud.synpse.net/api/mcp",
      "headers": {
        "Authorization": "Bearer ${SYNPSE_API_TOKEN}",
        "X-Synpse-Project": "<project-id-or-name>"
      }
    }
  }
}
```

## CLI Prerequisites

For CLI fallback or local tunnel/SSH/file-transfer workflows:

1. Install the CLI:
   ```bash
   curl https://downloads.synpse.net/install-cli.sh | sh
   ```
2. Generate a Personal Access Key or Service Account Key in
   [cloud.synpse.net/profile](https://cloud.synpse.net/profile) (or your
   self-hosted Synpse controller).
3. Configure credentials interactively (`~/.synpse/config.yaml`) or via env vars:
   ```bash
   synpse config
   # or non-interactively via environment variables:
   export SYNPSE_ACCESS_KEY="<access-key>"
   export SYNPSE_PROJECT="<project-id-or-name>"
   export SYNPSE_CONTROLLER_URI="https://cloud.synpse.net/api"
   ```
4. Verify: `synpse devices list`

## Concepts at a glance

- **Project** — top-level isolation boundary holding devices, namespaces,
  applications, monitors, secrets, and RBAC roles.
- **Namespace** — logical grouping for applications, jobs, and secrets within a
  project (defaults to `default`).
- **Device** — an enrolled Linux/edge host running `synpse-agent`, identified by
  ID or name, tagged with `key=value` **labels**.
- **Application** — declarative container/exec workload scheduled across devices
  via `AllDevices`, `Conditional` (label selectors), or `NoDevices`.
- **Job** — one-off container task run to completion on target devices (`synpse job run`).
- **Device Monitor & Incident** — health/uptime or telemetry threshold check
  that tracks heartbeats and opens/resolves incidents.
- **Secret** — encrypted write-only key/value or file mounted into applications
  and jobs; plaintext is never returned on read/list.
- **Provisioning Token** — enrollment credential used to register new edge
  devices into a project (optionally applying default labels).

## Links

- Website: https://synpse.net
- Cloud console: https://cloud.synpse.net
- Docs: https://docs.synpse.net
- GitHub: https://github.com/synpse-hq/synpse
- Discussions: https://github.com/synpse-hq/synpse/discussions
