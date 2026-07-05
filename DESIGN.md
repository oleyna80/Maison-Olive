# DESIGN.md — Maison Olive

Design specification extracted from `Maison Olive.md` (UI contract) and
`Maison Olive.html` (working prototype). Use this file as the canonical
design reference for implementation, review, and verification.

Canonical design source remains Claude Design MCP when available. If the MCP
was inspected in a session, record fidelity notes in
`memory_bank/orchestrator-log.md`.

---

## 1. Brand Identity

**Restaurant:** La Maison des Olives  
**Location:** Nice, Côte d'Azur, France  
**Cuisine:** Mediterranean, seasonal  
**Established:** 2018  
**Tagline:** *Cuisine méditerranéenne de saison dans une maison au cœur de Nice*

**Visual tone:** warm · elegant · Mediterranean · natural · welcoming ·
premium but not luxury.

---

## 2. Color Tokens

```
--color-warm-white:   #FFFEF9
--color-cream-50:     #FAF7F2   ← primary background
--color-cream-100:    #F3EDE2   ← subtle background
--color-cream-200:    #E8DFD0   ← borders (subtle)
--color-cream-300:    #D5C9B5   ← borders (default)
--color-cream-400:    #B8A892
--color-cream-500:    #8C7C6A   ← muted text

--color-olive-100:    #EEF2E7   ← tint (reservation bg, hover fills)
--color-olive-500:    #4F6B35   ← brand primary (buttons, icons, focus)
--color-olive-600:    #3E5429   ← brand primary hover

--color-terra-100:    #F7EDE6   ← tag background
--color-terra-500:    #C07050   ← accent / kickers
--color-terra-600:    #9F5538

--color-gold-300:     #D4B87A   ← logo "des Olives", hero eyebrow
--color-gold-500:     #B8925A   ← brand gold, logo rule

--color-espresso-700: #3D3525   ← secondary text
--color-espresso-900: #1E1810   ← primary text, footer background

--border-error:       #B84040
```

### Semantic aliases

| Token               | Value                     |
|---------------------|---------------------------|
| `--bg-primary`      | `--color-cream-50`        |
| `--bg-surface`      | `--color-warm-white`      |
| `--bg-subtle`       | `--color-cream-100`       |
| `--text-primary`    | `--color-espresso-900`    |
| `--text-secondary`  | `--color-espresso-700`    |
| `--text-muted`      | `--color-cream-500`       |
| `--brand-primary`   | `--color-olive-500`       |
| `--brand-accent`    | `--color-terra-500`       |
| `--brand-gold`      | `--color-gold-500`        |
| `--border-subtle`   | `--color-cream-200`       |
| `--border-default`  | `--color-cream-300`       |
| `--border-focus`    | `--color-olive-500`       |

---

## 3. Typography

### Typefaces

| Role    | Family                                              | Fallback                              |
|---------|-----------------------------------------------------|---------------------------------------|
| Display | Cormorant Garamond (300/400/500/600, normal+italic) | Garamond, Georgia, Times, serif       |
| Body    | DM Sans (300/400/500/600, normal+italic, opsz 9–40) | system-ui, Helvetica Neue, Arial, sans|

### Type scale

| Token        | Size      |
|--------------|-----------|
| `--text-xs`  | 0.75 rem  |
| `--text-sm`  | 0.875 rem |
| `--text-base`| 1 rem     |
| `--text-lg`  | 1.125 rem |
| `--text-xl`  | 1.25 rem  |
| `--text-2xl` | 1.5 rem   |
| `--text-3xl` | 1.875 rem |
| `--text-4xl` | 2.25 rem  |

### Usage rules

- Headings (`h1–h4`): `font-family: display`, weight 300–500, `line-height: 1.2`.
- Section titles: display, italic, weight 300, `font-size: clamp(2rem,4vw,3.25rem)`, `letter-spacing: -.02em`.
- Hero `h1`: display, italic, weight 300, `font-size: clamp(2.8rem,7vw,5.5rem)`, `line-height: 1.08`.
- Body copy: DM Sans, 300–400, `line-height: 1.65–1.78`.
- Labels / kickers / tabs: DM Sans, weight 500, `letter-spacing: .08–.22em`, `text-transform: uppercase`.
- Nav links: DM Sans, weight 500, `letter-spacing: .05em`, `font-size: text-sm`.

---

## 4. Spacing & Layout

- Content max-width: **1280 px**
- Section padding (desktop): `96px 64px` via `.section-container`
- Nav height: **72 px** (`--nav-height`)
- Scroll padding top: **80 px** (accounts for fixed nav)
- Section `scroll-margin-top`: **76 px**

---

## 5. Radius, Shadow & Ring

```
--radius-sm:  4px
--radius-md:  8px
--radius-lg:  12px
--radius-xl:  16px

--shadow-sm:  0 2px 6px rgba(30,24,16,.07), 0 1px 2px rgba(30,24,16,.05)
--shadow-md:  0 4px 14px rgba(30,24,16,.09), 0 2px 4px rgba(30,24,16,.06)
--shadow-lg:  0 8px 28px rgba(30,24,16,.11), 0 3px 8px rgba(30,24,16,.07)
--shadow-btn: 0 1px 3px rgba(30,24,16,.10), 0 1px 1px rgba(30,24,16,.06)

--ring-brand: 0 0 0 3px rgba(79,107,53,.22)
--ring-error: 0 0 0 3px rgba(184,64,64,.22)
```

---

## 6. Motion

```
--ease-out:  cubic-bezier(0.16, 1, 0.3, 1)
--dur-fast:  120 ms
--dur-base:  220 ms
--dur-slow:  380 ms
```

Scroll-reveal: `opacity 0 → 1`, `translateY(20px) → 0`, `600 ms ease-out`.  
Respect `prefers-reduced-motion: reduce` — disable all transitions and
scroll-reveal transforms.

---

## 7. Sections & Components

### 7.1 Header

- Fixed, `z-index: 200`.
- **Transparent** over the hero; transitions to `rgba(255,254,249,.96)` with
  `backdrop-filter: blur(12px)` on scroll.
- Logo: SVG olive tree mark (38 px tall) + "LA MAISON" (display, 12 px, weight 600,
  letterspacing .22 em) / gold rule / *"des Olives"* (display, italic, 15 px,
  gold-300). Colors flip from white→espresso on scroll.
- Desktop nav: DM Sans sm, weight 500, letterspacing .05 em, white→muted on
  scroll, hover to warm-white / primary.
- CTA button (desktop): `btn-sm btn-ghost` over hero, `btn-sm btn-primary`
  when scrolled.
- Mobile: hamburger (hidden on desktop) triggers full-screen overlay.

### 7.2 Mobile Menu Overlay

- Full-screen, `z-index: 190`, `bg-surface`, opacity fade (280 ms).
- Nav links: display italic, `text-4xl`, centered, olive on hover.
- Includes centered logo and "Réserver" CTA.

### 7.3 Hero

- Full-viewport height (`100vh`, `min-height: 640px`), centered content.
- Background: large food photography with gradient overlay
  `linear-gradient(to bottom, rgba(20,16,8,.58) 0%, .38 50%, .68 100%)`.
- Eyebrow: xs, weight 500, letterspacing .22 em, uppercase, gold.
- h1: display italic weight 300, clamp 2.8–5.5 rem, cream, letterspacing -.02 em.
- Lede: clamp 1–1.125 rem, weight 300, cream 72% opacity, max-width 520 px.
- Actions: `btn-lg btn-primary` + `btn-lg btn-ghost`, flex wrap centered.
- Scroll indicator: 1 px vertical line fading to transparent + "DÉFILER" label.

### 7.4 About

- Background: `bg-primary`.
- Two-column grid `1fr 1fr`, gap 80 px, centered vertically.
- Left: display italic h2 + two body paragraphs + blockquote (display italic
  xl, gold cite in xs uppercase).
- Right: portrait image `aspect-ratio: 3/4`, radius-md + decorative cream-200
  square offset bottom-right.

### 7.5 Menu Preview

- Background: `bg-subtle`.
- Tab group (Entrées / Plats / Desserts): pill group, active tab = olive-500
  fill, inactive = muted text on surface.
- Card grid: 3 columns, gap 28 px.
- Dish card: surface bg, radius-lg, shadow-sm → shadow-lg on hover
  (`translateY(-4px)`). Image 4:3 scales 1.03 on hover.
- Card body: display name, price in olive, DM Sans sm description, terra tag.
- "Voir tout le menu" CTA → full menu modal.

### 7.6 Gallery

- Background: `bg-primary`.
- 3-column grid, gap 12 px, square images `aspect-ratio: 1/1`, radius-md.
- Hover: image scale 1.05 (420 ms). Sibling fade: `:has(:hover) :not(:hover)`
  opacity .68.
- Focus-visible: 3 px olive outline.

### 7.7 Reservation

- Background: `--color-olive-100`.
- Centered card (max-width 720 px), surface bg, radius-xl, shadow-sm,
  padding 44 px 40 px.
- Fields: 2- and 3-column grid rows.
- Input / select / textarea: 1.5 px border, radius-sm, focus = olive border +
  ring-brand. Error state = red border + ring-error + visible `.field-err`.
- Select: custom chevron SVG, appearance none.
- On submit: show success state (olive circle icon + display italic h3 +
  muted paragraph + "Modifier" ghost link).
- Submit button shows spinner while loading.

### 7.8 Contact

- Background: `bg-surface`.
- 3-column grid `1fr 1fr 1.25fr`, gap 60 px.
- Col 1: address, phone, email with olive icon prefix + social link.
- Col 2: hours table (day / time pairs, "Fermé" in muted).
- Col 3: map placeholder (cream-100 bg, ratio 4:3, radius-lg, center pin with
  olive circle + display italic name + address label + "Ouvrir dans Google Maps").

### 7.9 Footer

- Background: `--color-espresso-900`.
- 3-column grid `1.4fr 1fr 1fr`, gap 64 px, padding 72 px 48 px 32 px.
- Logo variant: white mark, cream text, gold rule.
- Muted white text throughout; links fade from 50% → 90% on hover.
- Divider: 1 px at 8% opacity.
- Bottom: copyright left / legal links right, both at 22% white.

### 7.10 Full Menu Modal

- Backdrop: `rgba(20,16,8,.72)` + `blur(6px)`, `z-index: 400`.
- Modal box: surface bg, radius-xl, max-width 740 px, centered with scroll.
- Header: display italic title + close button (36 px circle, border, hover
  olive tint).
- Sections: xs uppercase muted label + border-bottom separator.
- Dish rows: display name + xs muted description / price (olive) + optional
  terra tag.
- Focus-visible on close: 3 px olive outline.

### 7.11 Gallery Lightbox

- Implemented in the prototype; same backdrop pattern as the modal.
- Prev/next navigation with keyboard support.

---

## 8. Button System

| Variant      | Description                                                    |
|--------------|----------------------------------------------------------------|
| `btn-primary`| olive-500 fill, warm-white text, shadow-btn → shadow-md hover |
| `btn-secondary`| transparent, olive border + text; olive-100 fill on hover   |
| `btn-ghost`  | transparent, warm-white border+text (for use on dark bg)       |

Sizes: `btn-sm` (8/20 px, xs text), `btn-md` (11/28 px, xs text),
`btn-lg` (14/40 px, sm text).

All buttons: `letter-spacing: .08em`, `text-transform: uppercase`,
`border-radius: radius-sm`, `scale(.975)` on `:active`.

---

## 9. Form States

| State        | Visual signal                                         |
|--------------|-------------------------------------------------------|
| Default      | cream-300 border                                      |
| Focus        | olive-500 border + ring-brand                         |
| Error        | red (#B84040) border + ring-error + `.field-err` text |
| Success      | form hidden; success panel shown                      |
| Loading      | submit button disabled + spinner visible              |

---

## 10. Responsive Breakpoints

The prototype is mobile-first. Key breakpoint: **≤ 768 px**.

- Header: hamburger shown, desktop nav hidden.
- Section container: `padding: 64px 24px`.
- About grid: single column, portrait image full width.
- Menu grid: single column.
- Gallery grid: 2 columns (or single for narrow).
- Contact grid: single column.
- Footer grid: single column.
- Reservation card: `padding: 28 px 24 px` on narrow.
- Modal: `padding: 28/24 px` on ≤ 520 px.

---

## 11. Prototype Limitations

- Images sourced from Unsplash CDN — acceptable for demo, must be replaced
  with licensed/owned photography for production.
- Google Fonts CDN — may require self-hosting in production for performance
  or GDPR compliance.
- Map placeholder is a static tile — production will need an embedded map
  provider (e.g. Google Maps, Mapbox).
- Reservation form submits no real data (client-side validation only).
- Fidelity against Claude Design MCP source was not independently verified
  in the prototype build session.

---

## 12. Target Implementation Stack

Next.js + Tailwind CSS (per `Maison Olive.md` handoff goal).

Design tokens should be mapped to Tailwind theme extension or CSS custom
properties loaded globally. Component structure maps 1:1 to the sections
listed above.
