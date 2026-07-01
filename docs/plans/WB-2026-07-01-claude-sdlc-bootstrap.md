# WB-2026-07-01 - Claude SDLC Bootstrap

## Status

Complete

## Stage

Plan -> Implementation -> Review -> Verification

## Objective

Create a lightweight Claude-only Agentic SDLC layer for the Maison Olive
website project before using Claude Code and Claude Design MCP for the canonical
implementation.

## Role

Orchestrator / Coder

## Expected Result

The repository has concise Claude Code operating rules, session bootstrap,
read-only reviewer/verifier subagents, Work Block template, and memory-bank
state files.

## Source Inputs

- Local repository: `/home/azur/Projects/Maison_Olive`
- Product contract: `Maison Olive.md`
- Existing fallback prototype: `Maison Olive.html`

## Scope

- `AGENTS.md`
- `.claude/agents/*.md`
- `docs/session-bootstrap.md`
- `docs/templates/work-block-template.md`
- `docs/plans/WB-2026-07-01-claude-sdlc-bootstrap.md`
- `memory_bank/*.md`
- `.gitignore`

## Out of Scope

- Exact Claude Design import
- Site redesign
- Next.js/Tailwind scaffolding
- Dependencies
- Claude Code local settings, MCP auth, provider config, secrets
- Commit or push

## Approved Write Set

Same as scope.

## Dirty Baseline

```text
## main...origin/main
A  "Maison Olive.md"
?? "Maison Olive.html"
```

## Acceptance Criteria

- Claude-only workflow layer exists.
- No `.codex` or `.agent` project layer is added.
- Claude Design MCP is documented as local/private configuration.
- Reviewer and Verifier subagents are read-only.
- Commit/push remains Owner-approved only.
- Existing staged and untracked project files are not overwritten.

## Verification Plan

- `git status --short --branch`
- `rg --files`
- grep changed SDLC files for token/secret/provider-key patterns

## Closeout

- Stage: Plan -> Implementation -> Review -> Verification
- Objective: Claude-only SDLC bootstrap - completed.
- Role: Orchestrator / Coder
- Files changed:
  - `AGENTS.md`
  - `.claude/agents/design-reviewer.md`
  - `.claude/agents/verifier.md`
  - `docs/session-bootstrap.md`
  - `docs/templates/work-block-template.md`
  - `docs/plans/WB-2026-07-01-claude-sdlc-bootstrap.md`
  - `memory_bank/context.md`
  - `memory_bank/progress.md`
  - `memory_bank/decisions.md`
  - `.gitignore`
- Checks run:
  - `git status --short --branch`
  - `rg --files`
  - secret/token grep over SDLC docs and project files
  - `.codex/.agent/Codex/Antigravity` grep over SDLC docs
  - trailing whitespace grep over SDLC docs
- Review result: PASS. The layer is Claude-only; references to other agent
  layers are prohibition/decision notes only.
- Verification result: PASS. No secrets, no local MCP config, no commits or
  pushes.
- Risks:
  - Claude Design MCP availability still depends on the local Claude Code
    session and `/design-login`.
  - The canonical design import has not been performed in this Work Block.
- Next action: run a Claude Code Work Block for the Claude Design import and
  canonical Maison Olive implementation.
