# Handoff Hub

[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-v1.0.0-1f6feb)](https://registry.modelcontextprotocol.io/v0.1/servers?search=handoff-hub)
[![Glama MCP Connector](https://img.shields.io/badge/Glama-Healthy_MCP-22c55e)](https://glama.ai/mcp/connectors/io.github.aimar-tech/handoff-hub)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/aimar-tech/handoff-hub)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-aimar-tech-handoff-hub-8b5ef1f4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-aimar-tech-handoff-hub-8b5ef1f4)
[![Serverdex Report Card A](https://serverdex.io/server/io-github-aimar-tech-handoff-hub/report-badge.svg)](https://serverdex.io/server/io-github-aimar-tech-handoff-hub)

<a href="https://missumai.com/p/handoff-hub"><img src="https://missumai.com/badge/light.svg" alt="Featured on MissumAI" width="132" height="36"></a>

**Set up MCP once and stay in your chat.** Shared engineering memory across AI coding agents without copy-pasting or another daily dashboard.

*Git remembers your code. Handoff Hub remembers why.*

[Website](https://handoff.aimar.cc) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=handoff-hub) · [Glama Connector](https://glama.ai/mcp/connectors/io.github.aimar-tech/handoff-hub) · [Setup Guide](docs/setup.md) · [Agent Rules](docs/agent-rules.md) · [Privacy & Data](docs/privacy-and-data.md) · [YouTube](https://www.youtube.com/@HandoffHub) · [Issues](https://github.com/aimar-tech/handoff-hub/issues)

---

## Why Handoff Hub?

When a coding thread gets too long—or when you switch between **Codex**, **Cursor**, **Claude Code**, **VS Code Copilot**, **Antigravity**, or another machine—you want a fresh chat, not a wall of pasted transcripts.

Code and `git diff` show *what* changed, not *why*:
- Why a CSV header cannot be renamed without breaking a customer's importer
- Which architectural option was tried and rejected
- What was actually verified versus what is still untested
- What is currently blocked and what the next step is

**Handoff Hub** is a lightweight remote MCP memory ledger. Your agent saves concise engineering checkpoints as you work, and the next fresh chat—even in a different tool or on another computer—recalls the structured task context automatically before touching your code.

---

## Demo

| Product Overview (75s) | Codex Setup Walkthrough (2m) |
| --- | --- |
| [![Handoff Hub 75s Product Overview](assets/promo-poster.webp)](https://www.youtube.com/watch?v=NQpal6RljwQ) | [![Handoff Hub 2-Minute Codex Walkthrough](assets/tutorial-poster.webp)](https://www.youtube.com/watch?v=yRmFEoQnpw4) |
| Why cross-agent context breaks & how handoffs work ([Watch on YouTube](https://www.youtube.com/watch?v=NQpal6RljwQ)) | Create a token, connect MCP, save a decision & recall it ([Watch on YouTube](https://www.youtube.com/watch?v=yRmFEoQnpw4)) |

Want the 30-second clip? Watch **Codex → Antigravity** handing off a real CSV header constraint into a fresh chat: [YouTube Short (30s)](https://youtube.com/shorts/zoiE4kuTcmU).

---

## How It Works

Instead of scraping full IDE chat logs or indexing your repository, Handoff Hub keeps the client footprint minimal:

1. **Connect via Streamable HTTP MCP**: Point your AI coding tools to `https://handoff.aimar.cc/mcp` with a per-device Bearer token.
2. **Add a small rule file**: Paste the short collaboration rules from [docs/agent-rules.md](docs/agent-rules.md) into `AGENTS.md`, `CLAUDE.md`, or `copilot-instructions.md`.
3. **Automatic recall & checkpoints**:
   - `recall_handoff` — Silently recalls active tasks, decisions, conventions, and next steps at the start of a new engineering session.
   - `commit_handoff` — Durably submits checkpoints (decisions, verified milestones, blockers, next steps). The Hub merges updates into structured per-task memory in the background without blocking your agent.
   - `dream_status` — Reads background curation and archiving reports (Pro).

Day to day, everything runs inside your AI chat via MCP. The web console at [handoff.aimar.cc](https://handoff.aimar.cc) is mainly for one-time token setup—plus an optional **Memory** tab whenever you want a task-by-task overview or Markdown export.

---

## Quick Start

### 1. Create a workspace and access token

1. Sign in with your email at [handoff.aimar.cc](https://handoff.aimar.cc) (first sign-in creates a free personal workspace; no credit card required).
2. Open **Setup & devices** and click **Create token** (e.g. `mac-codex` or `ubuntu-claude`).
3. Copy your token (shown once only; stored hashed on the server).

### 2. Connect your AI coding client

Endpoint: `https://handoff.aimar.cc/mcp` (Transport: **Streamable HTTP**, stateless)

**Codex** (`~/.codex/config.toml`):

```toml
[mcp_servers.handoff_hub]
url = "https://handoff.aimar.cc/mcp"
http_headers = { Authorization = "Bearer <YOUR_TOKEN>" }
```

**Claude Code** (`~/.claude.json`):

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

#### All Supported Clients

| Client | Config File (macOS / Linux) | Rules File | Example |
| --- | --- | --- | --- |
| **Codex** (CLI & VS Code) | `~/.codex/config.toml` | `~/.codex/AGENTS.md` | [codex.config.toml](examples/codex.config.toml) |
| **Cursor** | `~/.cursor/mcp.json` | `AGENTS.md` (or User Rules) | [cursor.mcp.json](examples/cursor.mcp.json) |
| **Claude Code** | `~/.claude.json` | `CLAUDE.md` / `~/.claude/CLAUDE.md` | [claude.json](examples/claude.json) |
| **VS Code Copilot** | `~/.config/Code/User/mcp.json` or `.vscode/mcp.json` | `~/.copilot/copilot-instructions.md` | [vscode.mcp.json](examples/vscode.mcp.json) |
| **Antigravity** | `~/.gemini/config/mcp_config.json` | `~/.gemini/config/AGENTS.md` | [antigravity.mcp_config.json](examples/antigravity.mcp_config.json) |
| **Other MCP clients** | Streamable HTTP + Bearer token | Client instructions | [docs/setup.md](docs/setup.md#other-streamable-http-mcp-clients) |

See [docs/setup.md](docs/setup.md) for Windows paths, merge instructions, and troubleshooting.

### 3. Add the collaboration rules

Copy the rules from [docs/agent-rules.md](docs/agent-rules.md) into your client's rules file so your assistant knows when to call `recall_handoff` and `commit_handoff` automatically.

### 4. Continue a Codex task in Antigravity or Claude Code

Choose a non-sensitive decision from your current project. Connect both tools to the same workspace. This also works with other supported clients or a fresh chat in one tool. The [hosted service processes submitted notes](docs/privacy-and-data.md). Keep secrets and private code out of the note.

1. **In the current chat**, ask your assistant to save the decision, its reason and the next step with `commit_handoff`. Ask for the task ID if available.
2. **Before switching**, check that **Memory** shows the decision and why you made it. If it’s missing, ask your assistant to check the submission with `recall_handoff` using the commit ID. A note can still need more context even when `pending_commits` is zero. [Troubleshooting](docs/setup.md#troubleshooting)
3. **Open a new chat** with the same project files available. Give it just the task name. Try “Continue [task]. What should stay the same, why, and what will you do next?” Check that the assistant calls `recall_handoff` and follows the actual constraint when it continues the work.

If you had to repeat anything, [tell us which step needed help](https://github.com/aimar-tech/handoff-hub/issues). Leave out private project details and tokens.

---

## Plans

- **Free** — Includes a monthly write allowance (each applied handoff counts as 1 write; recall and web browsing are unlimited), up to 20 per-device tokens, and full Markdown memory export. No credit card required.
- **Pro** — Higher monthly write allowance plus daily **Dream** curation (automatic task review, duplicate merging, and archiving of inactive work).

See [handoff.aimar.cc/#plans](https://handoff.aimar.cc/#plans) for current allowances and pricing.

---

## Hosted Service & Data Ownership

> **Repository scope**: This public repository contains documentation, MCP configuration examples, agent collaboration rules, and public issue tracking. The hosted Handoff Hub backend service is closed-source.

Key guarantees for your workspace data:
- **Scoped access tokens**: Up to 20 active tokens per account, stored hashed, revocable anytime.
- **No repo scraping**: Handoff Hub only stores the checkpoints your agents explicitly submit.
- **Full Markdown export**: Download all published workspace memory (including archived tasks) as Markdown on both Free and Pro plans.
- **Permanent account deletion**: Delete your account, tokens, and workspace data directly from the web console.

Read [docs/privacy-and-data.md](docs/privacy-and-data.md) for details, or review the official [Privacy Policy](https://handoff.aimar.cc/privacy), [Terms & Conditions](https://handoff.aimar.cc/terms), and [Refund Policy](https://handoff.aimar.cc/refund).

---

## Feedback & Support

- Found a bug, config mismatch, or want help with another MCP client? [Open an issue](https://github.com/aimar-tech/handoff-hub/issues/new/choose).
- Account, privacy, or billing questions: [dev4aimar@hotmail.com](mailto:dev4aimar@hotmail.com).

## License

The documentation, configuration examples, and rule templates in this repository are licensed under the [MIT License](LICENSE).
