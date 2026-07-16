---
name: Tesseract Design System
description: Reusable Claude Design skill package for the KRAFTON India Tesseract Design System. Six CSS custom property tokens, Transducer ExtendedBlack type, 8px baseline grid, one accent. Use this skill when the user asks to generate, edit, or review artifacts inside the Tesseract workspace or references Tesseract, KRAFTON India design system, or the V1 source.
user-invocable: true
---

# Tesseract Design System

## What is inside

This skill is the reusable Claude Design package for **Tesseract**, the design system owned by KRAFTON India · Design Platform. It bundles the visual authority, component patterns, and source evidence an agent needs to generate on-brand artifacts inside the Tesseract workspace.

### Workspace identity

- Active project id: `2a40c9aa-36a6-4cb0-bc8d-5e0b5a1e5faf`
- Design-system id: `user:tesseract-design-system-v1`
- Source project: `Tesseract Design System V1` (`bc218b55-0e24-49ec-aa01-1dadeda3d5cd`)

### Package files

| Path | Role |
|------|------|
| `DESIGN.md` | Authoritative system specification — color, type, spacing, layout, components, motion, voice, anti-patterns |
| `README.md` | Claude Design package guide — overview, contents, manifest, reuse workflow |
| `SKILL.md` | This skill — token contract, component patterns, reuse workflow |
| `colors_and_type.css` | Standalone `:root` token block — paste into `<style>` first |
| `context/provenance.md` | Source evidence chain — every token traced to V1 |
| `context/source-context.md` | Source project metadata, copied files, generation contract |
| `preview/colors-primary.html` | Six palette swatches, OKLch values, contrast table |
| `preview/typography-specimens.html` | Display, body, mono, full fluid type scale |
| `preview/spacing-tokens.html` | 8px spacing track, radius reference, no-shadows note |
| `preview/components-buttons.html` | All component demos — buttons, cards, pills, tags, fields, tables, feature cells |
| `preview/brand-assets.html` | Asset slots, wordmark variants, font delivery note |
| `preview/applied-ui.html` | Embedded source V1 page + kit screenshots |
| `ui_kits/app/index.html` | Applied interface kit — dashboard, project list, settings, component library |
| `ui_kits/app/README.md` | Applied kit navigation, screen map, reuse notes |
| `ui_kits/app/components/*.css` | Modular component stylesheets loaded by `index.html` |
| `assets/` | Logos, wordmarks, imagery (empty at V1 — slots ready) |
| `build/` | Compiled CSS/JS bundles (empty at V1) |
| `fonts/` | Transducer ExtendedBlack font files (add when licensed) |
| `tesseract-design-system.html` | Source V1 evidence — preserved verbatim, do not edit |

## Source context

This design system was generated from a single source artifact: `tesseract-design-system.html` (748 lines, KRAFTON India) copied from source Open Design project `Tesseract Design System V1` (`bc218b55-0e24-49ec-aa01-1dadeda3d5cd`). Every token, component class, copy pattern, and motion rule in this skill is traceable back to that source — see `context/provenance.md` for the full derivation chain.

The source contained no font binaries, no raster logos, and no product imagery. The package reserves `fonts/`, `assets/`, and `build/` so future evidence can drop in without restructuring.

## When to use

Use this skill whenever the agent is working inside the Tesseract workspace or when the user references any of:

- **The brand**: "Tesseract", "KRAFTON India design system", "Tesseract V1"
- **The surfaces**: marketing pages, product UI, internal tools, dashboards, decks generated in the Tesseract voice
- **The tokens**: any of the six named colors (Paper, Ground Midnight, Violet Immortal, Surface, Muted, Border)
- **The components**: `.btn-primary`, `.card`, `.pill`, `.feature`, `.ds-table`, `.topnav`, etc.

Do **not** use this skill to override an explicit user color, font, or layout choice — locked constraints carry forward across turns, and only the user can lift one.

## How to use

### 1. Read authority order

1. User's explicit request this turn (highest)
2. This skill (workflow + visual contract)
3. `DESIGN.md` (system spec)
4. `tesseract-design-system.html` (tie-breaker for component structure)

### 2. Bind tokens first

Paste `colors_and_type.css` into the first `<style>` block of every artifact. The kit's `ui_kits/app/index.html` links the same file at `../../colors_and_type.css` — use that pattern when authoring a new artifact:

```html
<link rel="stylesheet" href="../../colors_and_type.css" />
```

Never introduce raw hex outside the six palette tokens. Derived values use `color-mix(in oklch, ...)`.

### 3. Compose from primitives

Pull layout classes (`.container`, `.section`, `.grid-2/3/4`, `.stack`, `.row`) and component classes (`.btn`, `.card`, `.pill`, `.tag`, `.field`, `.input`, `.feature`, `.ds-table`, `.quote`, `.topnav`) from `ui_kits/app/index.html`. Each component file under `ui_kits/app/components/` is a modular block you can lift or inline.

### 4. Follow the eyebrow pattern

```html
<p class="eyebrow">NN — LABEL</p>
```

Mono caps, 12px, 0.08em tracking, `--accent` color. Use it on every section, never as decoration.

### 5. Validate before commit

```bash
"$OD_NODE_BIN" "$OD_BIN" tools connectors design-system-package-audit --path . --fail-on-warnings
```

Fix every error and warning. If a warning flags missing evidence (e.g. font binaries, raster logos), document the blocker instead of silently dropping it.

## Design system highlights

Six tokens. Two type scales on a single face. 8px grid. Square corners. One accent, used sparingly. The highlights below are grounded in source evidence.

### Color

- **Six palette tokens, no more.** Paper `#f3f3f3`, Ground Midnight `#0c0c0c`, Violet Immortal `#7800ff`, Surface `#eaeaea`, Muted `#8b8b8b`, Border `#d3d3d3`.
- **One accent on the screen at a time, max twice.** Violet Immortal is a signal — link, primary action, focus ring, eyebrow.
- **No `--fg-light`.** Muted is the only secondary text color.
- **Derived, never redefined.** `--accent-soft` = `color-mix(in oklch, var(--accent) 14%, transparent)`, `--fg-soft` = `color-mix(in oklch, var(--fg) 6%, transparent)`.
- **Borders are 1px `--border` hairlines.** Strong rules use `--fg`.

### Typography

- **One face drives the system.** Transducer ExtendedBlack handles display, body, and UI. Mono stack is reserved for numerics, code, captions, tags, and meta.
- **Fluid scale via `clamp()`.** H1 `clamp(44px, 6vw, 76px)`, H2 `clamp(32px, 4vw, 48px)`, H3 22px, lead 19px, body 16px, meta 13px.
- **Negative tracking on display.** H1 `-0.02em`, H2 `-0.015em`. Body uses default tracking.
- **Mono numerics are always tabular.** `font-variant-numeric: tabular-nums` so columns align.

### Spacing & layout

- **Strict 8px baseline grid.** Every margin, padding, and gap is a multiple of 8.
- **Container 1120px, gutter 32px.** Collapses to single-column under 920px.
- **Square-but-soft.** Every corner is 8px. No variety in radius — only 8px or 999px (pill primitive).

### Components

- **Buttons** — `.btn` base (11×20 padding, 8px radius, 1px border, 15px text). Variants `.btn-primary` (Violet fill, surface text), `.btn-secondary` (transparent, --fg border), `.btn-ghost` (transparent, padding-x 8px). `.btn-arrow` appends a trailing `→` that nudges 2px on hover.
- **Cards** — `.card` (`--surface` fill, `--border` ring, 8px radius, 28px padding). Variants `.card-flat`, `.card-rule`.
- **Pills & tags** — `.pill` (`--fg-soft` fill, `--fg` text, 11px mono caps). `.tag` (transparent, `--border` ring, 12px). Both 999px radius.
- **Form fields** — `.field` wraps a 13px label and a control. `.input` / `.textarea` use `--surface` fill, `--border` ring, 8px radius, 11×14 padding. Focus switches border to `--accent` with a 2px `--accent-soft` outline.
- **Feature cells** — Icon-mark (36×36 cell, 1px `--border`, 8px radius) + h3 + paragraph. Icons are inline SVG strokes, never emoji.
- **Data tables** — Hairline borders, mono caps headers, mono tabular numerics, no chrome. Hover row background: `--fg-soft`.

### Motion

- **150ms for colors, 300ms for layout-shifting properties.** Easing `ease`.
- **Hover: color/border shifts only.** No scale, no transform.
- **Active: `translateY(1px)`.** Arrow nudges 2px.
- **`prefers-reduced-motion: reduce`** collapses transitions to `0ms`.

### Voice

- **Direct, declarative, editorial.** Headlines read like labels, not slogans.
- **Sentence case headlines.** Uppercase reserved for eyebrows (`02 — TYPE`) and mono labels.
- **Numerics: always mono, always tabular.** No marketing fluff.

### Anti-patterns

The agent must never ship artifacts that violate these checks:

- New color outside the six tokens.
- `--accent` as a fill wash or background for text < 16px.
- Gradients, shadows, glow effects.
- Emoji as feature icons.
- Border-radius outside 8px (or 999px pills).
- Hard-coded hex/px/rem where a token exists.
- Second display face for "variety".
- Pure-black `#000` or pure-white `#fff`.

## Reuse workflow

1. Import `colors_and_type.css`.
2. Compose using `.container`, `.section`, `.grid-*`, `.stack`, `.row`.
3. Copy component markup from `ui_kits/app/index.html` or `preview/components-buttons.html`.
4. Run the audit and fix all errors and warnings.
5. Cross-reference any uncertainty against `DESIGN.md` and `context/provenance.md`.

## When in doubt

- The six tokens are the source of truth. Re-check `DESIGN.md §2` before introducing any new color.
- The eyebrow pattern marks every section. If you skipped it, add it.
- The accent ration is real — one accent per screen, max twice. If three uses appear, demote one to `--fg` or `--muted`.
- The audit is the contract. A green audit means the artifact is reviewable; a warning is still a finding.
