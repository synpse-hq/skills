---
name: synpse-ssh-and-tunnels
description: >-
  Run remote SSH commands, browse and read files, transfer files, manage
  account SSH keys, and open TCP/UDP port-forwarding tunnels to Synpse edge
  devices and their local LANs. Prefer the authenticated Synpse MCP server for
  non-interactive SSH commands and file reads; fall back to the synpse CLI for
  interactive SSH sessions, file transfers (synpse cp), TCP/UDP port forwarding
  (synpse device proxy), and SSH key management.
---

# Synpse SSH, File Access & Port-Forwarding Tunnels

Use this skill to execute remote diagnostics on edge devices, inspect or copy
files, manage SSH keys, and tunnel TCP/UDP traffic to a device or another host
on the device's local network.

## Tooling selection (MCP first, CLI fallback)

1. **Prefer Synpse MCP when connected and authenticated** for:
   - Non-interactive remote shell commands (`exec_device_ssh`, up to 32 KB
     output, timeout up to 45 s)
   - Browsing device directories (`list_device_files`)
   - Reading device text files (`read_device_file`, read-only, up to 256 KB)
   - Checking device connectivity/IP/tunnel metadata first (`get_device`)
2. **Use `synpse` CLI** when MCP is unavailable **or** for CLI-only capabilities:
   - **Interactive SSH shells** (`synpse ssh <device>`)
   - **Long-running commands** (> 45 s) or large outputs (> 32 KB)
   - **Uploading or downloading files/directories** (`synpse cp`)
   - **TCP/UDP port-forwarding tunnels** to the device or a LAN peer (`synpse device proxy` / `port-forward`)
   - **Managing account SSH keys** (`synpse ssh-key list|add|delete|configure`)

## MCP workflow (preferred for diagnostics & read-only file access)

1. **Verify device is online:** Call `get_device` with `device: "<name-or-id>"`
   before running remote commands.
2. **Browse & read files (read-only):**
   - `list_device_files`: `device` (required), `path` (default `~` or `/`),
     `depth` (`1`–`2`, default `1`).
   - `read_device_file`: `device` (required), `path` (absolute path, max 256 KB).
   - Prefer `list_device_files` and `read_device_file` over shelling out `ls` or
     `cat` when simply inspecting config files or logs.
3. **Run targeted diagnostic commands (`exec_device_ssh`):**
   - Parameters: `device` (required), `command` (required), `timeoutSeconds`
     (optional, default `20`, max `45`).
   - Useful read-only diagnostic commands:
     - Containers: `docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}'`
     - Disk / inodes: `df -h && df -i`
     - System logs: `journalctl -n 100 --no-pager`
     - Synpse agent logs: `journalctl -u synpse-agent -n 100 --no-pager`
     - Listening ports: `ss -tulnp`
     - Memory / processes: `free -h && ps aux --sort=-%mem | head -n 15`
   - Keep output concise (`head`, `tail`, `--no-pager`) because output is capped
     at 32 KB.

## CLI fallback & CLI-only operations

### Interactive SSH & SSH key setup

```bash
# List, add, or configure account SSH keys for CLI SSH/SCP access
synpse ssh-key list
synpse ssh-key add my-laptop -k "$(cat ~/.ssh/id_ed25519.pub)"
synpse ssh-key configure
synpse ssh-key delete <key-name>

# Open an interactive SSH session to a device (with optional connection timeout)
synpse ssh <device-name-or-id>
synpse device ssh -t 60 <device-name-or-id>
```

### Copy files to/from a device (`synpse cp`)

Requires local `scp` and configured SSH key authentication:

```bash
# Download a file or directory from a device
synpse cp <device>:/var/log/syslog ./syslog
synpse cp -v <device>:/etc/synpse/ ./synpse-backup/

# Upload a file to a device (confirm with user first!)
synpse cp ./config.yaml <device>:/opt/app/config.yaml
```

### TCP & UDP port-forwarding tunnels (`synpse device proxy`)

Forward a local port to a port on the edge device **or** to another host
reachable from the edge device's private LAN (routers, PLCs, cameras, local web
UIs):

```bash
# Forward local port 1314 to port 8080 on the edge device
synpse device proxy <device> 1314:8080

# Alias: port-forward, with multiple -p mappings
synpse device port-forward <device> -p 8080:80 -p 5432:5432

# Forward local port 1314 to another host on the device's LAN (e.g. 192.168.0.2:8080)
synpse device proxy <device> -p 1314:192.168.0.2:8080

# Forward UDP traffic (default protocol is tcp)
synpse device proxy <device> --protocol udp -p 5353:53
```

## Safety rules

- **Start strictly read-only** when using `exec_device_ssh`, `list_device_files`,
  and `read_device_file`.
- Never execute state-changing or destructive shell commands (restarting
  services, deleting files, editing system configs, rebooting, `docker rm`,
  `synpse cp` uploads to a device) without explicit user confirmation.
- Never print or exfiltrate private keys, `/etc/shadow`, or secret tokens found
  on devices.
- Remember that `synpse device proxy` runs in the foreground until terminated;
  only start long-lived port forwards when the user asks to open a tunnel.

## References

- Synpse Docs: https://docs.synpse.net
- Cloud Console: https://cloud.synpse.net
- MCP endpoint: `https://cloud.synpse.net/api/mcp`
