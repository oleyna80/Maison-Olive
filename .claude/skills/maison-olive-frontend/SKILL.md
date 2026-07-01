---
name: maison-olive-frontend
description: Use for Maison Olive frontend implementation, responsive UI polish, restaurant website layout, visual QA, navigation, forms, gallery, menu sections, and design-fidelity checks.
version: 1.2.0
user-invocable: true
argument-hint: "[plan|implement|polish|review|verify] [target]"
allowed-tools:
  - Read
  - Grep
  - Glob
  - Edit
  - MultiEdit
  - Bash
---

# Maison Olive Frontend Skill

Use this skill for frontend work in the Maison Olive repository.

## Required Intake

Before changing files, read:

1. `AGENTS.md`
2. `CLAUDE.md`
3. `docs/session-bootstrap.md`
4. active Work Block in `docs/plans/`, if one exists
5. `Maison Olive.md`

Run:

```bash
git status --short --branch
```

Report dirty, staged, and untracked files before editing.

## Source Priority

Use this source order:

1. Claude Design MCP import, when available.
2. `Maison Olive.md` as local product/UI contract.
3. `Maison Olive.html` as fallback prototype reference only.

Do not claim pixel parity with Claude Design unless the design was actually
inspected through Claude Design MCP or a verified export.

## Frontend Direction

Maison Olive should feel like a warm, elegant Mediterranean restaurant in Nice:

- food and place should be visible early, not hidden behind generic decoration;
- typography should be readable and confident, not oversized inside compact UI;
- palette should be warm and natural without becoming a flat beige theme;
- calls to action should be clear but not oversized;
- navigation should work on desktop and mobile;
- forms should be demo-safe and must not submit real external data by default;
- dark backgrounds must use readable foreground text;
- image, text, and button elements must not overlap at common mobile widths.

Avoid:

- generic SaaS cards;
- decorative gradient blobs or glass effects;
- invisible text over images;
- layout shifts caused by hover, long labels, or validation messages;
- fake production behavior in demo forms.

## Work Modes

### plan

Create or update a Work Block with:

- target page or section;
- source reference;
- approved write-set;
- acceptance criteria;
- visual verification steps;
- stop conditions.

### implement

Make scoped frontend changes only inside the approved write-set.

Preserve project-specific content and avoid unrelated refactors.

### polish

Focus on spacing, typography, contrast, responsive behavior, and interaction
states. Check all buttons for consistent size and hierarchy.

### review

Read-only. Check:

- fidelity to the source reference;
- mobile and desktop layout;
- navigation and form states;
- accessibility basics;
- no secrets or local config;
- no unrelated file changes.

### verify

Read-only unless explicitly approved for documentation updates.

Run the full **Implementation QA Checklist** from the `claude-design-import`
skill. Key items:

- local preview opens without console errors;
- favicon present, no `/favicon.ico 404`;
- desktop 1440×900 smoke: all sections render, no overflow;
- mobile 375×812 smoke: hamburger opens/closes, `aria-expanded` toggled, no
  horizontal overflow;
- every visible CTA triggers a real action — no dead buttons with `cursor:pointer`;
- gallery thumbnails open lightbox (or have no pointer cursor);
- modal/lightbox: close button + Escape + backdrop + `aria-modal`;
- form validation errors appear on empty submit; success state shows after
  simulated submit; no real data is sent;
- reveal animations are visible without JS and respect `prefers-reduced-motion`;
- generated browser/test artifacts are git-ignored and not staged;
- `git status --short --branch` is reported;
- report changed files, checks run, risks — do not commit or push.

## Suggested Checks

Use the available project preview command or this standalone fallback:

```bash
python3 -m http.server 4177
```

Then inspect:

```text
http://localhost:4177/Maison%20Olive.html
```

### Browser smoke sequence

1. Open at 1440×900 — check all sections, console, CTA actions.
2. Resize to 375×812 — check hamburger, mobile overlay, no horizontal overflow.
3. Open gallery lightbox — check Escape, backdrop, prev/next, caption.
4. Open "full menu" modal or equivalent — check Escape, backdrop, close button.
5. Submit form empty — check validation errors on all required fields.
6. Fill and submit form — check loading state, then success message; confirm no
   network request to a real endpoint.
7. Check console: zero errors.

### Artifact check

Before closing, confirm these are in `.gitignore` and not staged:

```
.playwright-mcp/
.playwright-cli/
playwright-report/
test-results/
```

### Trailing whitespace

Run targeted text checks when closing a documentation-only frontend task:

```bash
rg -n "[ \t]+$" AGENTS.md CLAUDE.md .claude docs memory_bank README.md "Maison Olive.md" "Maison Olive.html"
```

Run a separate secret scan with the repository's current sensitive-marker
pattern and treat matches in documentation examples as review items, not as
automatic approvals.

## Boilerplate

Copy-ready JS patterns for new overlay/form work. Do not reinvent these.

### Scroll lock (refcount)

Use when multiple overlays (mobile menu, modal, lightbox) can be open at the
same time. Each overlay calls `lockScroll()` on open and `unlockScroll()` on
close — body scroll is released only when the last overlay closes.

```js
let _scrollLocks = 0;
const lockScroll   = () => { if (++_scrollLocks === 1) document.body.style.overflow = 'hidden'; };
const unlockScroll = () => { if (--_scrollLocks <= 0) { _scrollLocks = 0; document.body.style.overflow = ''; } };
```

Rule: one `lockScroll()` per open, one `unlockScroll()` per close. Never assign
`body.style.overflow` directly outside these helpers.

### Focus trap (Tab loop)

Keeps keyboard focus inside an overlay. Call from a `keydown` listener on the
overlay element.

```js
const focusableQ = 'button:not([disabled]),[href],input:not([disabled]),select:not([disabled]),textarea:not([disabled]),[tabindex]:not([tabindex="-1"])';
const trapFocus = (container, e) => {
  const els = Array.from(container.querySelectorAll(focusableQ));
  if (!els.length) return;
  const first = els[0], last = els[els.length - 1];
  if (e.shiftKey) { if (document.activeElement === first) { e.preventDefault(); last.focus(); } }
  else            { if (document.activeElement === last)  { e.preventDefault(); first.focus(); } }
};
// Usage:
overlay.addEventListener('keydown', e => { if (e.key === 'Tab') trapFocus(overlay, e); });
```

### Escape priority (multiple overlays)

Single global handler — innermost overlay wins.

```js
document.addEventListener('keydown', e => {
  if (e.key !== 'Escape') return;
  if (!lightbox.hidden)                    { closeLightbox(); return; }
  if (!modal.hidden)                       { closeModal(); return; }
  if (mobileOv.classList.contains('open')) { closeMobileMenu(/* restoreFocus= */ true); }
});
```

### SVG color token check

After MCP import, grep for hardcoded colors in inline SVG before any review:

```bash
grep -n 'stroke="#\|fill="#' "Maison Olive.html"
```

Replace with `stroke="currentColor"` / `fill="currentColor"` and add CSS:

```css
.icon-container svg { color: var(--brand-primary); }
```

### Date pattern validation (`novalidate`)

`novalidate` disables browser regex checks; add to JS submit handler:

```js
const isDate  = field.dataset.type === 'date';
const badDate = isDate && value && !/^\d{2}\/\d{2}\/\d{4}$/.test(value);
```

## Stop Conditions

Pause and ask the Owner before:

- installing dependencies;
- changing framework/build tooling;
- using production endpoints;
- storing credentials or MCP auth details;
- deleting files;
- committing or pushing;
- expanding beyond the approved write-set.
