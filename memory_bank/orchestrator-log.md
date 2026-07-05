# Orchestrator Log

Decision log for the Maison Olive Control Tower.

`progress.md` records what happened. This file records why the Orchestrator
chose a route, scope, subagent topology, or exception.

Update after Stage 0 planning and after Review/Verification for non-trivial
Work Blocks.

| Date | Work Block | Decision | Rationale | Subagents Used | Critic Verdict | Outcome |
|---|---|---|---|---|---|---|
| 2026-07-02 | WB-2026-07-02-production-image-replacement | Use local generated PNG assets and patch only existing image URLs. | Owner requested production-safe image replacement without rewriting the site, menu, or page behavior. No local WebP tooling was available and dependency installation is out of scope, so PNG is the lowest-risk route. | Scoped explorer fallback; no native Claude subagents in this Codex session. | PASS with constraint: do not edit structure, CSS behavior, JS, menu labels, or unrelated dirty `DESIGN.md`. | Complete: 16 local images added, stock image URLs removed, browser smoke passed |
| 2026-07-02 | WB-2026-07-02-image-optimization | Add WebP derivatives while keeping PNG source images. | Owner approved optimization after image replacement. Local Pillow supports WebP and AVIF is unavailable, so WebP avoids dependency installation and keeps changes scoped. | Scoped explorer fallback; no native Claude subagents in this Codex session. | PASS with constraint: only generated assets and image path references may change. | Complete: 22 WebP assets added, HTML switched to WebP, browser smoke passed |
| 2026-07-05 | WB-2026-07-05-logo-redesign | Redesign SVG logo mark to olive tree and update brand name to La Maison des Olives | Owner requested custom logo shape and brand name update. Redesigning SVG preserves performance and layout scaling while updating text across header, mobile menu, and footer. | Antigravity browser subagent for visual validation | PASS | Complete: SVG changed to olive tree shape, text changed to La Maison des Olives, visual checks passed |
