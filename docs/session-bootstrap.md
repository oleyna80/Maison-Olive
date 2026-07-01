# Session Bootstrap - Maison Olive

Use this checklist at the start of every Claude Code session.

## Read Set

1. `AGENTS.md`
2. `CLAUDE.md`
3. `memory_bank/context.md`
4. `memory_bank/progress.md`
5. `memory_bank/decisions.md`
6. `memory_bank/orchestrator-log.md`
7. Active Work Block in `docs/plans/`, if one exists
8. `Maison Olive.md`

## Operating Model

The main Claude Code chat is the Orchestrator / Control Tower by default.

For non-trivial work:

1. The Orchestrator prepares the Work Block and approved write-set.
2. `maison-olive-critic` reviews the route before implementation.
3. `maison-olive-scoped-coder` performs implementation or fixes.
4. `maison-olive-design-reviewer` reviews design fidelity when UI is involved.
5. `maison-olive-verifier` performs final verification.
6. The Orchestrator records key routing decisions in
   `memory_bank/orchestrator-log.md`.

## Preflight

Run:

```bash
git status --short --branch
```

Report:

- current branch;
- dirty files;
- staged files;
- untracked files;
- whether any dirty file is unrelated to the requested task.

## Claude Design Source

If the task depends on Claude Design, use the locally configured Claude Design
MCP from Claude Code. If authentication is required, pause and ask the Owner to
complete `/design-login`.

Do not write MCP credentials or provider configuration into repository files.

## Local Claude Skills

Use `.claude/skills/maison-olive-frontend/SKILL.md` for frontend
implementation, polish, review, and verification work.

Use `.claude/skills/claude-design-import/SKILL.md` when the task depends on
Claude Design MCP extraction or design-to-implementation translation.

## Default Local Preview

For the current standalone HTML prototype:

```bash
python3 -m http.server 4177
```

Then open:

```text
http://localhost:4177/Maison%20Olive.html
```

Use another free port if `4177` is busy.
