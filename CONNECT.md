# Connect mtdt to your AI coding agent

The [mtdt.io](https://mtdt.io) MCP server is one endpoint that works with every MCP-capable
client:

```
https://mcp.mtdt.io
```

Transport is Streamable HTTP. Authentication is OAuth 2.0 (authorization code + PKCE, with
Dynamic Client Registration) — your client opens a browser to sign in to mtdt. **No API keys,
no tokens to copy.**

Requirements:

- An mtdt.io account with at least one connected Salesforce org.
- If your account or team requires MFA, enter the one-time code during browser sign-in. Without it a
  team that requires MFA stays closed, while your other teams work. To add the code later, disconnect
  mtdt in your AI client and connect it again.
- On the consent screen you grant **View** (`mtdt:read`) and optionally **Run** (`mtdt:deploy`)
  privileges. Deploy-capable tools refuse without the Run scope, and always respect your team's
  mtdt roles — approval-gated targets stay approval-gated.

---

## Claude Code

The plugin gives you the MCP connection **plus** the deploy/troubleshoot skills:

```
/plugin marketplace add mtdt-io/mcp
/plugin install mtdt@mtdt
```

MCP server only (no skills):

```bash
claude mcp add --transport http mtdt https://mcp.mtdt.io
```

or in `.mcp.json`:

```json
{
  "mcpServers": {
    "mtdt": {
      "type": "http",
      "url": "https://mcp.mtdt.io"
    }
  }
}
```

> Claude Code requires the `"type": "http"` field — a bare `url` entry is skipped with a warning.

To sign in: run `/mcp` inside a session and pick **Authenticate**, or `claude mcp login mtdt`.

## Cursor

[![Add mtdt to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=mtdt&config=eyJ1cmwiOiJodHRwczovL21jcC5tdGR0LmlvIn0=)

Or manually in `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "mtdt": {
      "url": "https://mcp.mtdt.io"
    }
  }
}
```

Cursor infers the remote transport from `url` (no `type` field) and starts the OAuth browser
flow on first connection. Verify under **Cursor Settings → MCP**.

## OpenAI Codex

Codex supports remote Streamable HTTP MCP servers with OAuth natively:

```bash
codex mcp add mtdt --url https://mcp.mtdt.io
codex mcp login mtdt
```

or in `~/.codex/config.toml`:

```toml
[mcp_servers.mtdt]
url = "https://mcp.mtdt.io"
```

OAuth is the default when no bearer token is configured — nothing else to set.

> **Known issue in Codex 0.143–0.146** ([openai/codex#31573](https://github.com/openai/codex/issues/31573)):
> login fails with `Authorization server response missing required issuer` — Codex's OAuth callback
> drops the RFC 9207 `iss` parameter its own validator then requires. **Works again on 0.147.0**
> (verified end-to-end against this server, 2026-08-25). On an affected version, upgrade
> (`npm install -g @openai/codex`) or pin 0.141 — and check `which -a codex` for an older binary
> shadowing the new one (e.g. `~/.local/bin/codex`).

## OpenCode

In `opencode.json` (project) or the global config:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "mtdt": {
      "type": "remote",
      "url": "https://mcp.mtdt.io",
      "enabled": true
    }
  }
}
```

> OpenCode uses the `mcp` key (not `mcpServers`) and requires `"type": "remote"`.

OpenCode detects the 401 and runs the OAuth flow automatically; trigger it manually with
`opencode mcp auth mtdt` if needed.

---

## The `type` field gotcha

Copy-pasting one client's snippet into another silently fails — the required `type` differs:

| Client | Config key | `type` field |
|---|---|---|
| Claude Code | `mcpServers` | required, `"http"` |
| Cursor | `mcpServers` | omit |
| Codex | `[mcp_servers.*]` | none (inferred from `url`) |
| OpenCode | `mcp` | required, `"remote"` |

## What you get

Salesforce DevOps tools in your agent: find orgs and deployment sources, create and edit
deployments, browse metadata, pre-deploy checks (missing dependencies, target conflicts, Apex test
recommendations), validate with tests, deploy the current draft or quick-deploy an explicitly selected
validation, compare orgs, back up metadata, and Work Items. Every launch answers at once with
the run's state; follow it with `get_deployment_run`.
