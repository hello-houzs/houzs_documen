---
tags: [hookka, concept, brand, design, ui]
updated: 2026-04-27
---

# Brand & Aesthetic

> [!summary]
> The visual language is **"Industry 4.0" — clean, data-dense, professional.** Not generic SaaS. Light cream canvas with a dark sidebar, Manrope sans + JetBrains Mono, taupe accent ornaments, compact 13px base font. Cousin of the [[Houzs ERP/00 Home|Houzs ERP]] aesthetic — they share fonts, density, and topbar shape so users feel at home in either app. Driven by `docs/brand-guideline.pdf` plus the team's stated preference for the ERP-Houzs feel — "refined, not fancy".

## The rule

> [!important]
> Tables over cards for data. Dense. Like a better spreadsheet. No decorative animations, no split-hero layouts, no taglines.

## Colour palette

| Token                   | Hex        | Used for                                       |
| ----------------------- | ---------- | ---------------------------------------------- |
| `raisin-900`            | `#1f1d1b`  | Sidebar, primary text, dark surfaces           |
| `taupe-400`             | `#bfa677`  | Active nav, eyebrow ornaments, CTA gradient    |
| `taupe-700`             | `#6b5c32`  | CTA buttons, accent highlights                 |
| `stone-50`              | `#f0ece9`  | Page background (paper-grain canvas)           |
| `white`                 | `#ffffff`  | Card surfaces                                  |
| `green-band` (status)   | `#b7e1cd`  | Success / completed states                     |
| `yellow-band` (status)  | `#fff2cc`  | Warning / WIP / draft                          |
| `red-band` (status)     | `#f4c7c3`  | Error / cancelled                              |
| `info-band` (status)    | `#cfe2f3`  | Informational                                  |

Status colours mirror the Google Sheet palette the team has used for years — instant familiarity, zero training cost.

### Department bands

Eight pre-defined colours per [[Production Departments|department]]:

```
dept.fabCut    dept.fabSew     dept.foamBond   dept.woodCut
dept.framing   dept.webbing    dept.uphol      dept.packing
```

Defined in `frontend/tailwind.config.js`. Used on the production tracker, sticker prints, and worker view.

## Typography

| Family             | Loaded via        | Used for                              |
| ------------------ | ----------------- | ------------------------------------- |
| **Manrope**        | Google Fonts CSS  | All sans copy: body, nav, headings    |
| **JetBrains Mono** | Google Fonts CSS  | Codes, SKUs, currency, timestamps     |

Manrope is the chosen open analog to **Acumin Variable** (the brand-spec font). It loads at weights 300/400/500/600/700/800.

> [!info]
> CLAUDE.md still references "Archivo" — earlier in the project, that was the working choice. The actual deployed font is Manrope, matching the [[Houzs ERP/Tech Stack|Houzs ERP]] app for cross-app continuity.

```html
<!-- frontend/index.html -->
<link
  href="https://fonts.googleapis.com/css2?family=Manrope:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500&display=swap"
  rel="stylesheet"
/>
```

## Type scale

Compact and data-dense:

| Token   | Size  | Use                                       |
| ------- | ----- | ----------------------------------------- |
| `2xs`   | 10px  | Pill labels, dept tags                    |
| `xs`    | 11px  | Table secondary text                      |
| `sm`    | 12px  | Table body                                |
| `base`  | 13px  | Default body — **not 16px**               |
| `lg`    | 15px  | Subheadings                               |
| `xl`    | 17px  | Section headings                          |
| `2xl`   | 22px  | Page titles                               |
| `3xl`   | 28px  | Page hero (with eyebrow)                  |

> [!note]
> 13px feels small if you're used to consumer SaaS. It's deliberate. The team works on lower-end Windows laptops with high-density data — bigger text means scrolling, which means losing context.

## Page header pattern

Every detail page uses the same header — title with a taupe eyebrow ornament:

```tsx
<PageHeader
  eyebrow="SALES ORDER"
  title="SO-2026-0017"
  meta={<Pill status="confirmed" />}
  actions={<>
    <button className="btn-secondary">Cancel</button>
    <button className="btn-primary">Confirm</button>
  </>}
/>
```

Renders as `28px extrabold` title with a `2xs uppercase tracking-[0.22em]` taupe eyebrow above. See `frontend/src/components/PageHeader.tsx`.

## Layout

- Desktop sidebar: 240px expanded, 56px collapsed. `raisin-900` background.
- Content: `max-w-[1440px]` centred, `stone-50` background.
- Mobile: bottom-nav + collapsing topbar via `MobileTopBar.tsx`.
- Radius: minimal — `xs` 1px, `sm` 2px, `md` 3px. No rounded-2xl.
- Tables default to compact density (12px text, 28px row height).

## Component primitives in `index.css`

- `.btn-primary` — taupe gradient, raisin text.
- `.btn-secondary` — outlined taupe.
- `.chip` — pill with status background.
- `.card` — white card on stone canvas.
- `.kbd` — keyboard-key style for codes.

These are owned in `frontend/src/index.css` — **no shadcn/ui**. The team owns its primitives so the brand can't drift.

## What to avoid

- ❌ Generic SaaS dashboard hero (split-screen with marketing copy).
- ❌ Decorative animations on data pages (allowed: PWA install banner, taupe-pulse).
- ❌ Drop shadows beyond `shadow-md`.
- ❌ Rounded corners > 3px.
- ❌ Emoji in app copy.
- ❌ Body text larger than 13px on data pages.

## Login page

Simple centred form, no hero panel. The Hookka logo + `<h1>Hookka ERP</h1>` + the form. That's it. See `frontend/src/pages/Login.tsx`.

## Module placeholder

For Phase 6 modules not yet built: a plain card with a list of "coming soon" features. No decorative chrome. See `frontend/src/components/ModulePlaceholder.tsx`.

See also: [[Tech Stack]] · [[Architecture]] · [[Decisions#ADR-004]]
