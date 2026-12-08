---
name: synpse-provisioning-and-secrets
description: >-
  Manage Synpse device provisioning tokens (auto-applied labels, env vars,
  max registrations, agent install commands), write-only encrypted secrets
  (Environment, File, DockerCredentials), and project RBAC/namespaces. Prefer
  the authenticated Synpse MCP server for provisioning tokens and secrets; fall
  back to the synpse CLI when MCP is unavailable or for quick registration
  tokens, secret file uploads, projects, namespaces, service accounts, roles,
  and members.
---

# Synpse Provisioning, Secrets & Access Control

Use this skill to onboard new edge devices with provisioning tokens, manage
encrypted project secrets safely, and configure projects, namespaces, and RBAC.

## Tooling selection (MCP first, CLI fallback)

1. **Prefer Synpse MCP when connected and authenticated** for:
   - Provisioning tokens and ready-to-run agent install commands
     (`list_provisioning_tokens`, `create_provisioning_token`,
     `update_provisioning_token`, `delete_provisioning_token`)
   - Write-only encrypted secrets (`list_secrets`, `create_secret`,
     `update_secret`, `delete_secret`)
   - Listing accessible projects (`list_projects`)
2. **Fall back to `synpse` CLI** when MCP is unavailable **or** for CLI-only
   capabilities:
   - Quick registration tokens for universal image provisioners
     (`synpse device get-quick-registration-token <name>`)
   - Uploading local files directly as secrets (`synpse secret create <name> -f <path>`)
   - Project & namespace management (`synpse project`, `synpse namespace`)
   - RBAC management (`synpse serviceaccount`, `synpse role`, `synpse member`)

## MCP workflow (preferred)

### Device provisioning tokens

1. **List existing tokens & install commands:**
   - Call `list_provisioning_tokens` to inspect token names, IDs, auto-applied
     `labels`, `environmentVariables`, `maxRegistrations`, current `deviceCount`,
     and ready-to-run `installCommand`.
2. **Create a provisioning token (confirm with user first):**
   - Call `create_provisioning_token`:
     - `name` (required, e.g. `edge-kiosks`)
     - `description` (optional)
     - `labels` (optional map, e.g. `{"env": "prod", "role": "kiosk"}` —
       automatically applied to every device enrolled with this token, allowing
       applications and monitors with label selectors to target new devices
       immediately)
     - `environmentVariables` (optional map applied to enrolled devices)
     - `maxRegistrations` (optional integer cap on enrolled devices)
   - Share the returned `installCommand` with the user so they can run it on the
     target Linux device.
3. **Update or revoke a token (confirm with user first):**
   - `update_provisioning_token` (`token`, plus optional `name`, `description`,
     `labels`, `environmentVariables`, `maxRegistrations`)
   - `delete_provisioning_token` (`token`) — revokes the token so it can no
     longer enroll new devices (existing enrolled devices stay connected).

### Write-only encrypted secrets

Secret values in Synpse are **write-only** — MCP and API responses return only
metadata (`id`, `name`, `type`, `version`, timestamps), never decrypted values.

1. **List secret metadata:** Call `list_secrets`.
2. **Create a secret (confirm with user first):**
   - Call `create_secret`:
     - `name` (required, e.g. `db-password`)
     - `value` (required — pass plaintext by default and Synpse base64-encodes
       and encrypts it automatically, or set `isBase64: true` if already
       base64-encoded)
     - `type`: `Environment` (default), `File`, or `DockerCredentials`
     - `isBase64`: boolean (default `false`)
3. **Rotate / update a secret (confirm with user first):**
   - Call `update_secret` (`secret`, `value`, optional `type`, optional `isBase64`).
   - Remind the user that dependent applications may need a restart
     (`restart_application`) if they read the secret only at startup.
4. **Delete a secret (confirm with user first):**
   - Call `delete_secret` (`secret`). Synpse automatically refuses deletion if
     any application in the namespace still references the secret.

## CLI fallback & CLI-only operations

### Provisioning tokens

```bash
# List registration tokens
synpse device list-registration-tokens -o json

# Get a quick registration token for universal image provisioner
synpse device get-quick-registration-token <token-name>
```

### Secrets

```bash
# List secrets (metadata only)
synpse secret list -o json

# Create a secret from a literal value or a local file (confirm first)
synpse secret create db-password -v "<value>"
synpse secret create tls-cert -f ./cert.pem

# Edit or delete a secret (confirm first)
synpse secret edit <secret-name-or-id>
synpse secret delete <secret-name-or-id>
```

### Projects, namespaces & RBAC (CLI-only)

```bash
# Projects
synpse project list -o json
synpse project select
synpse project create <name>

# Namespaces
synpse namespace list -o json
synpse namespace select
synpse namespace create <name>

# Service accounts, roles, and members
synpse serviceaccount list
synpse role list
synpse member list
```

## Security & safety rules

- **Never log, commit, or echo plaintext secret values** back into files,
  application YAML, or chat summaries.
- When asking a user for a secret value, prefer secure secret-input prompts if
  the host agent supports them, or let the user run `synpse secret create -f`
  locally so the secret never enters chat transcripts.
- Always confirm with the user before creating, updating, rotating, or deleting
  secrets or provisioning tokens.
- Prefer least-privilege `maxRegistrations` caps and scoped `labels` on
  provisioning tokens instead of reusing a single unbounded token across
  environments.

## References

- Synpse Docs: https://docs.synpse.net
- Cloud Console: https://cloud.synpse.net
- MCP endpoint: `https://cloud.synpse.net/api/mcp`
