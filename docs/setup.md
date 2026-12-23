# Client Setup Guide

Handoff Hub exposes a stateless **Streamable HTTP** MCP endpoint:

- **URL**: `https://handoff.aimar.cc/mcp`
- **Authentication**: `Authorization: Bearer <YOUR_TOKEN>`

Create a dedicated token for each device or client at [handoff.aimar.cc](https://handoff.aimar.cc) (**Setup & devices → Create token**). Each account supports up to 20 active tokens; revoking a token immediately invalidates it and frees a slot.

After configuring MCP below, paste the collaboration rules from [agent-rules.md](agent-rules.md) into your client's rules file so your agent recalls and commits automatically.

---

## Codex (CLI & VS Code Extension)

**Config file**
- macOS / Linux: `~/.codex/config.toml`
- Windows: `%USERPROFILE%\.codex\config.toml`

Append (or replace only) the `[mcp_servers.handoff_hub]` section while keeping your other entries, then restart Codex:

```toml
[mcp_servers.handoff_hub]
url = "https://handoff.aimar.cc/mcp"
http_headers = { Authorization = "Bearer <YOUR_TOKEN>" }
```

**Rules file**
- macOS / Linux: `~/.codex/AGENTS.md`
- Windows: `%USERPROFILE%\.codex\AGENTS.md`

Example file: [examples/codex.config.toml](../examples/codex.config.toml)

---

## Cursor

**Config file**
- macOS / Linux: `~/.cursor/mcp.json`
- Windows: `%USERPROFILE%\.cursor\mcp.json`

Merge `handoff_hub` into `mcpServers` (keep any existing servers), save, and verify the connection under Cursor's MCP settings:

```json
{
  "mcpServers": {
    "handoff_hub": {
      "url": "https://handoff.aimar.cc/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_TOKEN>"
      }
    }
  }
}
```

**Rules file**
- Project root: `AGENTS.md` (append the rules, skipping any rules already present)
- Or apply globally via **User Rules** in Cursor settings

Example file: [examples/cursor.mcp.json](../examples/cursor.mcp.json)

---

## Claude Code

**Config file**
- macOS / Linux: `~/.claude.json`
- Windows: `%USERPROFILE%\.claude.json`

Merge `handoff_hub` into the top-level `mcpServers` object while keeping other settings, restart Claude Code, then run `/mcp` to verify the connection:

```json
{
  "mcpServers": {
    "handoff_hub": {
      "type": "http",
      "url": "https://handoff.aimar.cc/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_TOKEN>"
      }
    }
  }
}
```

**Rules file**
- Project root: `CLAUDE.md`
- Or global: `~/.claude/CLAUDE.md` (macOS / Linux) / `%USERPROFILE%\.claude\CLAUDE.md` (Windows)
- *Tip*: If your project already includes these rules in `AGENTS.md`, simply add `@AGENTS.md` on its own line in the adjacent `CLAUDE.md`.

Example file: [examples/claude.json](../examples/claude.json)

---

## VS Code Copilot

**Config file**
- macOS / Linux: `~/.config/Code/User/mcp.json` (or `.vscode/mcp.json` in your project)
- Windows: `%APPDATA%\Code\User\mcp.json` (or `.vscode\mcp.json` in your project)

You can also open the user config from the Command Palette via **MCP: Open User Configuration** (for Remote SSH workspaces, prefer `.vscode/mcp.json`). Merge `handoff_hub` into `servers` and reload the window:

```json
{
  "servers": {
    "handoff_hub": {
      "type": "http",
      "url": "https://handoff.aimar.cc/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_TOKEN>"
      }
    }
  }
}
```

**Rules file**
- macOS / Linux: `~/.copilot/copilot-instructions.md`
- Windows: `%USERPROFILE%\.copilot\copilot-instructions.md`

Example file: [examples/vscode.mcp.json](../examples/vscode.mcp.json)

---

## Antigravity IDE

**Config file**
- macOS / Linux: `~/.gemini/config/mcp_config.json` (legacy v1: `~/.gemini/antigravity/mcp_config.json`)
- Windows: `%USERPROFILE%\.gemini\config\mcp_config.json` (legacy v1: `%USERPROFILE%\.gemini\antigravity\mcp_config.json`)

Merge `handoff_hub` into `mcpServers` and restart Antigravity:

```json
{
  "mcpServers": {
    "handoff_hub": {
      "url": "https://handoff.aimar.cc/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_TOKEN>"
      }
    }
  }
}
```

**Rules file**
- macOS / Linux: `~/.gemini/config/AGENTS.md`
- Windows: `%USERPROFILE%\.gemini\config\AGENTS.md`

Example file: [examples/antigravity.mcp_config.json](../examples/antigravity.mcp_config.json)

---

## Other Streamable HTTP MCP Clients

Use the following connection parameters (exact JSON/TOML keys vary by client):

```text
URL: https://handoff.aimar.cc/mcp
Transport: Streamable HTTP (stateless)
Authorization: Bearer <YOUR_TOKEN>
```

---

## Exposed MCP Tools

Once connected, your client sees three tools:

| Tool | Purpose |
| --- | --- |
| `recall_handoff` | Search or read published workspace memory (`query`, `task_id`, `commit_id`, `cursor`, `token_budget`, `include_history`). |
| `commit_handoff` | Durably submit a task checkpoint, decision, convention, or preference (`content`, `task_id`, `source_agent`, `kind_hint`, `idempotency_key`, `resolves_commit_id`). Returns immediately; background merging updates task memory asynchronously. |
| `dream_status` | Read the latest Dream curation plan and report, or inspect a historical cycle via `cycle_id`. |

---

## Troubleshooting

- **Tools do not appear after editing config**: Restart the CLI or reload the IDE window. In Claude Code, run `/mcp` to check server status.
- **401 / Unauthorized**: Confirm you replaced `<YOUR_TOKEN>` with the full token string, kept the `Bearer ` prefix, and did not revoke the token in **Setup & devices**.
- **20-token limit reached**: Revoke an unused device token in **Setup & devices** to immediately free a slot.
- **Recent commit not showing in recall yet**: `commit_handoff` returns immediately and merges in the background. If `recall_handoff` reports `pending_commits > 0`, give it a few seconds and recall again.
- **Need help with another MCP client?** [Open a client integration issue](https://github.com/aimar-tech/handoff-hub/issues/new?template=client_support.yml).
