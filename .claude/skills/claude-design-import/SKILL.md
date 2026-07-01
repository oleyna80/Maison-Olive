---
name: claude-design-import
description: Use when importing, inspecting, or translating a Claude Design project into Maison Olive implementation requirements through Claude Design MCP.
version: 1.2.0
user-invocable: true
argument-hint: "[design-url-or-project] [target-file-or-page]"
allowed-tools:
  - Read
  - Grep
  - Glob
  - Edit
  - MultiEdit
  - Bash
---

# Claude Design Import Skill

Use this skill when the task depends on a Claude Design project or exported
Claude Design artifact.

## Required Intake

Before using the design as implementation input, read:

1. `AGENTS.md`
2. `CLAUDE.md`
3. `docs/session-bootstrap.md`
4. active Work Block in `docs/plans/`, if one exists
5. `Maison Olive.md`

Run:

```bash
git status --short --branch
```

## Authentication Boundary

Claude Design MCP access is local to the developer's Claude Code session.

If authentication is missing, pause and ask the Owner to run:

```text
/design-login
```

Never write auth tokens, provider config, MCP server details, session state, or
machine-specific paths into repository files.

## Extraction Checklist

When Claude Design is available, extract and summarize:

- page structure and section order;
- typography scale and font intent;
- color palette and contrast rules;
- image and media usage;
- navigation behavior;
- responsive behavior;
- interactive states;
- forms and validation behavior;
- reusable components;
- implementation risks and unknowns.

Create an implementation brief before editing frontend files.

## Fallback Rules

If Claude Design MCP cannot be used:

- record the limitation in the Work Block;
- use `Maison Olive.md` as the local contract;
- use `Maison Olive.html` only as a fallback prototype reference;
- do not claim exact fidelity to the unavailable Claude Design source.

## Expected Output

For planning or review tasks, output:

- source access result;
- extracted design facts;
- implementation write-set;
- acceptance criteria;
- risks and limitations;
- recommended next action.

For implementation tasks, keep edits scoped to the approved write-set and run
the verification checks defined in the active Work Block.

## MCP Translation Gaps

MCP надёжно даёт: токены, типографику, логотип/SVG, структуру секций, список
компонентов, цветовую семантику.

MCP не даёт: JS-поведение, ARIA-паттерны, клавиатурную навигацию, логику форм,
фокус-менеджмент, pixel-точность (фidelity не верифицируется автоматически).

### Что заполнить вручную после импорта

Для каждого интерактивного компонента составь JS/ARIA-спец до кодирования:

- **события**: click, keydown (Enter, Space, Escape, Tab), input, submit;
- **ARIA**: role, aria-modal, aria-labelledby/label, aria-expanded, aria-controls,
  aria-hidden, aria-live;
- **состояния**: default, loading, success, error, disabled;
- **фокус**: куда переходит при открытии, куда возвращается при закрытии.

### Типичные ошибки перевода MCP → HTML

- **SVG stroke/fill hardcoded hex** — MCP экспортирует JSX с литеральными цветами.
  После импорта grep на `stroke="#` и `fill="#` и замени на `currentColor`; добавь
  `color: var(--brand-primary)` на контейнер через CSS.
- **CSS vs JS дублирование** — если в CSS уже есть `:has()`, `:focus-within` или
  `:hover` для визуального эффекта, не добавляй JS-дублёр. Проверь перед кодингом.
- **`type="text"` + `pattern` + `novalidate`** — `novalidate` отключает браузерную
  валидацию паттерна; JS submit handler обязан проверить паттерн регэкспом
  самостоятельно.
- **Scroll lock race** — несколько оверлеев, управляющих `body.style.overflow`
  независимо, создают race. Используй refcount (см. `## Boilerplate` ниже).
- **Focus trap** — `aria-modal="true"` — hint для скринридеров, не trap для
  клавиатуры. Без явного Tab-loop пользователи выходят за пределы оверлея.

## Implementation QA Checklist

Run this checklist after every Claude Design import → implementation cycle,
before closing the Work Block.

### Visual fidelity

- [ ] The visual thesis of the imported design is preserved: palette, type
  scale, spacing rhythm, and photographic tone.
- [ ] No section or component has been silently replaced with a generic
  alternative that loses the design intent.

### Interactive elements

- [ ] Every visible CTA maps to a real action: anchor link, modal/lightbox
  open, form state change, or an explicit "demo only" behavior.
- [ ] `cursor:pointer` is set only on elements that actually respond to click
  or keyboard activation. Decorative elements and static text do not use it.
- [ ] Gallery thumbnails either open a lightbox on click or have no pointer
  cursor and no hover affordance.

### Modals and lightboxes

- [ ] Each modal/lightbox can be closed by: a visible close button, pressing
  Escape, and clicking the backdrop.
- [ ] `role="dialog"`, `aria-modal="true"`, and a descriptive `aria-label` or
  `aria-labelledby` are present on every overlay.
- [ ] Focus moves into the overlay on open (first focusable element) and returns
  to the opener element on close.
- [ ] Tab/Shift+Tab are trapped inside the overlay (explicit loop — `aria-modal`
  alone does not trap keyboard focus).
- [ ] Scroll lock is coordinated via refcount if multiple overlays can be open
  simultaneously (see `maison-olive-frontend` skill `## Boilerplate`).

### Forms

- [ ] Demo forms do not submit real data to external endpoints.
- [ ] Required fields show inline validation errors when the form is submitted
  empty or with invalid values.
- [ ] A success state is shown after simulated submission.
- [ ] Fields using `type="text"` with a custom pattern (e.g. date, phone) have
  JS validation in the submit handler — `novalidate` disables browser pattern
  checks, so regex must run in JS.
- [ ] Submit button is restored (re-enabled, text reset) on every reset path
  (new-reservation button, form.reset(), error retry).

### Reveal animations

- [ ] Reveal animations remain visible without JavaScript; content must not stay
  hidden if the JS bundle fails or `IntersectionObserver` is unsupported.
- [ ] `@media (prefers-reduced-motion: reduce)` disables or skips transitions.

### Browser hygiene

- [ ] Favicon is present; `/favicon.ico` does not 404 in the console.
- [ ] Browser console has zero errors after load and after operating each
  interactive feature (modal, lightbox, form, tabs, mobile menu).

### Responsive smoke

- [ ] Desktop 1440×900: all sections render, no text overflow, no layout
  collapse.
- [ ] Mobile 375×812: hamburger is visible; mobile overlay opens, closes on
  link click, and sets `aria-expanded` correctly; no horizontal overflow.

### Artifact hygiene

- [ ] Generated browser/test artifacts (`.playwright-mcp/`, `.playwright-cli/`,
  screenshot dumps) are listed in `.gitignore` and are not staged.

### Closeout

- [ ] Report: files changed, checks run, risks.
- [ ] Do not commit or push without explicit Owner approval.
