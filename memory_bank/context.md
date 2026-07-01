# Maison Olive Context

Maison Olive is a small Mediterranean restaurant website prototype for Nice,
France.

The project currently has:

- `Maison Olive.md` - UI/product contract;
- `Maison Olive.html` - current working prototype built from the Claude Design
  MCP import (Session 2); not a pixel-exact Claude Design export — MCP fidelity
  was not independently verified against the source design;
- Claude-only SDLC instructions in `AGENTS.md` and `.claude/agents/`.

The preferred next implementation path is:

1. Use Claude Code with Claude Design MCP access to inspect/import the source
   design.
2. Build or replace the canonical site implementation in this repository.
3. Review and verify locally.
4. Only after approval, consider porting the result into the AzurSysTech
   showcase.

Do not store Claude Design auth, MCP credentials, API keys, provider tokens, or
local Claude Code configuration in this repository.

## Prototype Residual Risks

- **Images**: Unsplash CDN images are acceptable for demo/prototype. Production
  requires licensed or owned photography.
- **Fonts**: Google Fonts CDN is acceptable for prototype. Production may
  require self-hosting fonts for performance or privacy compliance.
