# AGENTS.md - Maison Olive Claude Code Contract

Primary operating contract for Claude Code in this repository.

This project uses a lightweight Agentic SDLC for a small restaurant website
prototype. The workflow is intentionally simple:

Plan -> Implementation -> Review -> Verification

## Current Project

- Product: Maison Olive, a Mediterranean restaurant website for Nice, France.
- Primary design source: Claude Design project, imported by Claude Code through
  the local Claude Design MCP when available.
- Local product contract: `Maison Olive.md`.
- Current fallback prototype: `Maison Olive.html`.

## Roles

Claude Code may operate in one role at a time:

- Orchestrator: plans work, scopes files, assigns subagents, consolidates
  results.
- Coder: modifies only the approved write-set.
- Reviewer: read-only; checks quality, design fidelity, maintainability, and
  scope.
- Verifier: read-only unless explicitly approved to write verification notes;
  checks the implemented result against acceptance criteria.

## Main Chat Standard

The main Claude Code chat is the Orchestrator / Control Tower by default unless
the Owner explicitly assigns a different role.

The Orchestrator should not collapse planning, coding, review, fixes, and
verification into one undifferentiated main-chat pass for non-trivial work.
Use `.claude/agents/` subagents for the execution roles:

- `maison-olive-critic` for read-only critique of the plan and routing;
- `maison-olive-scoped-coder` for implementation and fix work inside an
  approved write-set;
- `maison-olive-design-reviewer` for visual/design review;
- `maison-olive-verifier` for final verification.

Critic is required after Stage 0 planning and before implementation for
non-trivial Work Blocks. If the Owner explicitly skips Critic, the Orchestrator
must record the reason in `memory_bank/orchestrator-log.md`.

The Orchestrator must keep `memory_bank/orchestrator-log.md` as the decision
log. `progress.md` records what happened; `orchestrator-log.md` records why the
route, scope, and subagent topology were chosen.

## Default Flow

1. Read `AGENTS.md`, `docs/session-bootstrap.md`, `memory_bank/context.md`, and
   the current Work Block before editing.
   When running inside Claude Code, also read `CLAUDE.md`.
2. Run `git status --short --branch` before any file-changing stage.
3. Identify dirty files and do not overwrite unrelated changes.
4. For non-trivial work, create or update a Work Block in `docs/plans/`.
5. Run `maison-olive-critic` before implementation unless the Owner explicitly
   skips it.
6. Dispatch `maison-olive-scoped-coder` for implementation or fixes inside the
   approved write-set.
7. Run review and verification subagents before closeout.
8. Update `memory_bank/orchestrator-log.md` with the key decision record.
9. Do not commit or push without explicit Owner approval.

## Claude Design MCP

Claude Code may use Claude Design MCP to import or inspect the source design
when the local Claude Code session has access.

Do not commit MCP credentials, auth tokens, provider configuration, local
session files, or machine-specific paths. Authentication and MCP server setup
belong to the developer's local Claude Code configuration.

If Claude Design MCP is unavailable, record the limitation and use the local
contract (`Maison Olive.md`) as fallback input. Do not claim pixel parity with
the Claude Design source unless it was actually inspected.

## File Authority

Allowed by default after an approved Work Block:

- `README.md`
- `Maison Olive.md`
- `Maison Olive.html`
- `AGENTS.md`
- `CLAUDE.md`
- `.claude/agents/*.md`
- `.claude/skills/**/*.md`
- `docs/**/*.md`
- `memory_bank/*.md`
- `.gitignore`

Hard stop unless explicitly approved:

- dependency installs or package manager changes;
- framework migration;
- production deploy;
- commits or pushes;
- deleting user-created files;
- changing secrets, credentials, `.env`, provider config, or local MCP config.

## Review Baseline

Reviewer should check:

- design fidelity to the source contract or imported Claude Design artifact;
- mobile and desktop layout;
- navigation and form states;
- visual polish: spacing, typography, contrast, image quality, button sizing;
- no accidental external data submission from demo forms;
- no secrets or private configuration in committed files.

## Verification Baseline

Verifier should check:

- page opens locally;
- desktop and mobile views are usable;
- mobile menu opens and closes;
- reservation form shows validation errors and success state;
- browser console has no material application errors;
- `git status --short --branch` is reported;
- no commit or push was performed unless approved.

## Closeout Format

Every non-trivial closeout must include:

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
