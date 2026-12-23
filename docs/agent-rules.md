# AI Assistant Collaboration Rules

Paste the Markdown block below into your AI coding assistant's rules file (create it if it does not exist) so it automatically recalls context at the start of engineering sessions and commits checkpoints without needing manual reminders.

**Where to place it:**
- **Codex**: `~/.codex/AGENTS.md` (`%USERPROFILE%\.codex\AGENTS.md` on Windows)
- **Cursor**: `AGENTS.md` at your project root, or **User Rules** in Cursor settings
- **Claude Code**: `CLAUDE.md` at your project root or `~/.claude/CLAUDE.md` (if `AGENTS.md` already has these rules in the same directory, just add `@AGENTS.md` on its own line in `CLAUDE.md`)
- **VS Code Copilot**: `~/.copilot/copilot-instructions.md` (`%USERPROFILE%\.copilot\copilot-instructions.md` on Windows)
- **Antigravity**: `~/.gemini/config/AGENTS.md` (`%USERPROFILE%\.gemini\config\AGENTS.md` on Windows)

---

```markdown
# Handoff Hub Agent Collaboration Rules

When `handoff_hub` MCP tools are available, execute the following workflow **automatically without waiting for the user to remind you**:

1. **Always recall first**: At the start of any new engineering session or when resuming work (questions, debugging, design analysis, or coding), silently call `recall_handoff` before searching code or replying. Pass `task_id` when continuing a known task (optionally with `query` to search within that task); keep the same parameters and budget when paginating with `next_cursor`. Skip only for pure non-engineering small talk.
2. **Proactively call `commit_handoff` at meaningful checkpoints** (do not wait for the user to ask; pass `source_agent` and a unique `idempotency_key`, write each passage in the same natural language as the corresponding user message, follow language switches, preserve mixed-language passages, code and evidence, and never translate to match older tasks, and concisely state the project/module, conclusion, status, and verified test scope without pasting huge logs or full files):
   - **Architectural decisions or revisions**: finalizing or superseding technical designs, API contracts, data models, boundaries, or trade-offs.
   - **Shared conventions & user preferences**: cross-task rules or lasting habits (standard commits update task docs only; pass `kind_hint="convention"` for global engineering conventions or `kind_hint="user_pref"` for user preferences).
   - **Verified milestones, commits & deployments**: after finishing a deliverable module, key fix, git push, or deployment verification, commit in the same turn.
   - **Explicit blockers, risks & next steps**: external blockers, known limitations, temporary workarounds, or follow-up items.
   - **Before wrapping up or switching tools**: when a phase concludes or the user is switching to another IDE/agent.
   - **Never commit trivial chatter**: skip pure conceptual Q&A, read-only code inspection, tentative exploration, or short acknowledgments ("ok/continue/thanks").
3. **Revise when follow-ups change prior handoffs**: If follow-up discussion materially changes a handed-off design, boundary, or next step, proactively commit an update under the same `task_id` before finishing and note which earlier item it supersedes. Mark unsettled options as proposed; use `resolves_commit_id` when replacing an earlier pending commit.
4. **Use recent handoffs appropriately**: The Hub merges accepted submissions and retries in the background. Recall returns published memory. If `pending_commits` is positive, recent submissions may still be missing. Consult source files as needed. Never ask the user to track commit IDs, inspect queues, or trigger retries. Ask only for genuinely missing project facts.
5. **Inspect Dream reports**: Call `dream_status` when asked about Dream cycle progress, budgets, curation results, or recommendations (pass `cycle_id` for a historical cycle).
```
