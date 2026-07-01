# CLAUDE.md - Maison Olive Claude Code Entrypoint

Use this file as the first practical orientation layer for Claude Code sessions
in this repository. The controlling contract remains `AGENTS.md`.

## Session Start

1. Read `AGENTS.md`.
2. Read this file.
3. Read `docs/session-bootstrap.md`.
4. Read `memory_bank/context.md`, `memory_bank/progress.md`, and
   `memory_bank/decisions.md`.
5. Read the active Work Block in `docs/plans/`, if one exists.
6. Run `git status --short --branch` before any file-changing stage.

Always state:

- current stage;
- objective;
- role;
- expected result;
- scope;
- out of scope when relevant.

## Project Mode

This repository is intentionally Claude-only.

- The main Claude Code chat is the Orchestrator / Control Tower by default.
- The Orchestrator plans, scopes, assigns subagents, consolidates results,
  asks for Owner decisions, and records why decisions were made.
- Use Claude Code subagents for implementation, fixes, review, and
  verification rather than collapsing all roles into the main chat.
- Use `.claude/agents/` for Claude Code subagents.
- Use `.claude/skills/` for local Claude Code skills.
- Do not add `.codex/` or `.agent/` unless the Owner explicitly changes the
  orchestration model.

## Subagent Standard

For non-trivial work, use this default topology:

- `maison-olive-critic`: read-only Stage 0.5 critic of the Orchestrator's
  plan, scope, risk assessment, skill routing, and subagent topology.
- `maison-olive-scoped-coder`: write-capable implementation or fix agent for
  the approved write-set only.
- `maison-olive-design-reviewer`: read-only visual/design review agent.
- `maison-olive-verifier`: read-only verification agent after implementation
  and review.

Critic is mandatory before implementation for non-trivial Work Blocks. If the
Owner explicitly skips Critic, record the reason in
`memory_bank/orchestrator-log.md`.

Record Orchestrator decisions after Stage 0 and after Review/Verification in
`memory_bank/orchestrator-log.md`. Progress files track what changed; the
orchestrator log tracks why the route was chosen.

## Design Source

Canonical design source: Claude Design MCP, when available in the local Claude
Code session.

If Claude Design auth is required, pause and ask the Owner to complete:

```text
/design-login
```

Fallback inputs:

- `Maison Olive.md` is the local product and UI contract.
- `Maison Olive.html` is a fallback standalone prototype, not the canonical
  Claude Design export.

Do not commit MCP credentials, provider configuration, local auth files, session
state, or machine-specific Claude Code config.

## Frontend Skills

Use these local skills when relevant:

- `maison-olive-frontend`: frontend implementation, responsive polish, visual
  QA, navigation, forms, restaurant-specific UI details.
- `claude-design-import`: Claude Design MCP inspection, design extraction, and
  implementation brief preparation.

For UI work, prefer an implementation brief before editing code or HTML. Record
limitations when Claude Design cannot be inspected directly.

## Safety Rules

- Do not commit or push without explicit Owner approval.
- Do not install dependencies unless the Owner approves that scope.
- Do not change secrets, credentials, `.env`, provider config, local MCP config,
  or Claude auth files.
- Do not overwrite unrelated dirty files.
- Demo forms must not submit real external data unless explicitly approved.

## Closeout

Every non-trivial task must close with:

- stage;
- objective;
- role;
- expected result;
- scope;
- out of scope;
- actions taken;
- files changed;
- checks run;
- risks;
- next action.
