# Maison Olive Decisions

## 2026-07-01 - Claude-only SDLC layer

Decision: keep this repository's agent workflow Claude-only.

Rationale:

- Claude Code has the intended Claude Design MCP access.
- The project is small and does not need the full AzurSysTech SDLC stack.
- Codex/Antigravity project layers would add noise at this stage.

Rules:

- Use `.claude/agents/` for Claude Code subagents.
- Use `.claude/skills/` for local Claude Code skills.
- Keep MCP auth and provider config local/private.
- Do not add `.codex/` or `.agent/` unless the Owner explicitly changes the
  orchestration model.
- Commit/push only after explicit Owner approval.

## 2026-07-01 - Local frontend skills

Decision: keep Maison Olive frontend guidance in local Claude Code skills under
`.claude/skills/`.

Rationale:

- The project needs repeatable frontend/design import behavior.
- Claude Design MCP access is local and should remain outside committed config.
- Skills provide reusable instructions without adding a broader agent framework.

Rules:

- `maison-olive-frontend` governs frontend implementation, polish, review, and
  verification expectations.
- `claude-design-import` governs Claude Design MCP extraction and fallback rules.
- Skills may describe auth boundaries, but must not store credentials, tokens,
  provider config, or local session state.
