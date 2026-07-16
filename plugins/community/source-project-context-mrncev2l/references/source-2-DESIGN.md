# Tesseract Design System

> Category: Project Design System
> Surface: web
> Version: 1.0
> Owner: KRAFTON India · Design Platform

## 1. Visual Theme & Atmosphere

Tesseract is the shared visual language for KRAFTON India's digital products — a brand-built system, not a generic starter kit. The atmosphere is **calm, editorial, and confident**.

- **Mood**: Quiet authority. Hairline borders, generous whitespace, one accent color rationed across the system. No gradients, no shadows, no decorative fills.
- **Posture**: Product design system. Tokens-first. Every layout pulls from CSS custom properties on `:root` — never hard-coded values.
- **Audience**: Designers and engineers shipping KRAFTON India surfaces. Consumers of the system (players, partners, internal teams) experience it as a coherent brand voice across web properties.
- **System in one sentence**: Six tokens. Two type scales on a single face. 8px grid. Square corners. One accent, used sparingly.

Source context: this design system was generated from the original `tesseract-design-system.html` (V1) inside the source Open Design project `Tesseract Design System V1` (id `bc218b55-0e24-49ec-aa01-1dadeda3d5cd`).

## 2. Color

The palette is **exactly six colors**. Every surface, text, hairline, and accent in the system traces back to these tokens. Change one — the system reflows.

| Token        | Name             | Hex       | Role                                                       |
|--------------|------------------|-----------|------------------------------------------------------------|
| `--bg`       | Paper            | `#f3f3f3` | Page background                                            |
| `--fg`       | Ground Midnight  | `#0c0c0c` | Primary text, strong foreground                            |
| `--accent`   | Violet Immortal  | `#7800ff` | Single accent — links, primary buttons, focus, eyebrows    |
| `--surface`  | Surface          | `#eaeaea` | Cards, raised areas, input fills                           |
| `--muted`    | Muted            | `#8b8b8b` | Secondary text, captions, labels, meta                     |
| `--border`   | Border           | `#d3d3d3` | Hairlines, dividers, card borders                          |

### Derived (do not redefine)

| Token            | Definition                                                | Role                                |
|------------------|-----------------------------------------------------------|-------------------------------------|
| `--accent-soft`  | `color-mix(in oklch, var(--accent) 14%, transparent)`     | Focus ring, soft tint               |
| `--fg-soft`      | `color-mix(in oklch, var(--fg) 6%, transparent)`          | Hover row background, soft fills    |

### Usage rules

- One accent on the screen at a time, max twice. Violet Immortal is a signal — link, primary action, focus ring, eyebrow.
- Never use the accent as a fill wash or as background for text less than 16px.
- Muted is the only secondary text color. There is no `--fg-light`.
- Borders are 1px hairline `--border`. Strong rules use `--fg`.

## 3. Typography

One face drives the system. Transducer ExtendedBlack handles display, body, and UI. Mono is reserved for numerics, code, captions, tags, and meta.

| Stack | Family | Fallback |
|-------|--------|----------|
| Display | `Transducer ExtendedBlack` | `system-ui, sans-serif` |
| Body    | `Transducer ExtendedBlack` | `system-ui, sans-serif` |
| Mono    | `ui-monospace`             | `'JetBrains Mono'`, `'SF Mono'`, `Menlo`, `monospace` |

### Type scale (fluid via `clamp()`)

| Token | Size | Use |
|-------|------|-----|
| `--fs-h1`   | `clamp(44px, 6vw, 76px)` | Hero, page title |
| `--fs-h2`   | `clamp(32px, 4vw, 48px)` | Section heading |
| `--fs-h3`   | `22px`                  | Sub-section, card title |
| `--fs-lead` | `19px`                  | Lead paragraph |
| `--fs-body` | `16px`                  | Default |
| `--fs-meta` | `13px`                  | Captions, meta |

### Rules

- Display ≠ body face is intentionally collapsed here: the brand calls for one face throughout. Do not introduce a second display font for "variety".
- Numerics use the mono stack with `font-variant-numeric: tabular-nums` so columns align.
- Headlines use negative letter-spacing (`-0.02em` H1, `-0.015em` H2). Body uses default tracking.
- `text-wrap: balance` on headings, `text-wrap: pretty` on paragraphs (in browsers that support it).

## 4. Spacing

Strict 8px baseline grid. Every margin, padding, and `gap` is a multiple of 8.

| Token | Value | Common use |
|-------|-------|------------|
| `--gap-xs`   | `8px`  | Inline gap, tight stacks |
| `--gap-sm`   | `12px` | Button row gap, form row |
| `--gap-md`   | `20px` | Stack rhythm, card inner |
| `--gap-lg`   | `32px` | Section gaps, hero padding |
| `--gap-xl`   | `56px` | Section block |
| `--gap-2xl`  | `96px` | Hero block, page break |
| `--gutter`   | `32px` | Container side padding (matches `--gap-lg`) |
| `--container`| `1120px` | Max content width |

### Radius

| Token | Value |
|-------|-------|
| `--radius`   | `8px` |
| `--radius-lg`| `8px` |

Tesseract is square-but-soft. Every corner is 8px. There is no `--radius-pill` in the token system — `pill` and `tag` use `border-radius: 999px` directly because full-pill is a shape primitive, not a token.

## 5. Layout & Composition

- **Container**: max-width `1120px`, centered, padded `32px` gutters.
- **Grid**: 12-column at the page level. Component-level grids use `.grid-2`, `.grid-3`, `.grid-4`, `.grid-2-1`, `.grid-1-2` — all from the source primitives.
- **Breakpoint**: collapses to single-column under `920px`.
- **Section rhythm**: each `.section` pads `clamp(48px, 8vw, var(--gap-2xl))` block, separated by a 1px `--border` top rule. No card floats above the flow.
- **Sticky top nav**: `position: sticky; background: color-mix(... transparent)` for translucent blur over content.
- **Density**: editorial, not data-dense. Whitespace does the work.

## 6. Components

Source primitives shipped in the system:

### Buttons
- `.btn` base: 11px × 20px padding, 8px radius, 1px border, 15px text.
- Variants: `.btn-primary` (Violet fill, surface text), `.btn-secondary` (transparent, --fg border, --fg text), `.btn-ghost` (transparent, padding-x 8px).
- States: `:hover` deepens fill (primary) or border (secondary); `:active` translates 1px down.
- Modifier: `.btn-arrow` adds a trailing `→` that nudges 2px on hover.

### Pills & Tags
- `.pill`: rounded-999, `--fg-soft` background, 11px mono caps.
- `.tag`: rounded-999, transparent, `--border` 1px ring, 12px.

### Cards
- `.card`: `--surface` fill, `--border` 1px ring, `8px` radius, `28px` padding.
- Variants: `.card-flat` (no fill, no ring), `.card-rule` (transparent with `--fg` top rule).

### Form fields
- `.field` wraps a 13px label and a control.
- `.input` / `.textarea`: `--surface` fill, `--border` ring, `8px` radius, 11px × 14px padding.
- `:focus` switches border to `--accent` with a 2px `--accent-soft` outline.

### Feature cell
- Icon-mark (`36×36` cell, 1px `--border` ring, 8px radius) + h3 + paragraph.
- Used for principle cells, value props, sidebar entries.

### Quote / testimonial
- Display-size quote, `--muted` large quote mark, `--muted` 14px author line.

### Data table
- Hairline borders, mono caps headers, mono tabular numerics, no chrome.
- Hover row background: `--fg-soft`.

### Swatch / spacing track
- DS-specific utilities used by the review surface: `swatch`, `swatch-fill`, `swatch-meta`, `spacing-track`, `spacing-item`, `spacing-bar`, `type-specimen`, `demo-card`.

### Image placeholder
- `.ph-img`: tinted `--surface` block with diagonal `--accent-soft → --fg-soft` wash; 16:10 by default, variants `.square`, `.portrait`, `.wide`.

## 7. Motion & Interaction

- **Default duration**: `150ms` for color/border, `300ms` for layout-shifting properties.
- **Easing**: `ease`. No spring physics, no bounce.
- **Hover**: background-color and border-color shift. No scale, no transform on most elements.
- **Active**: `translateY(1px)` for buttons. Subtle press feedback.
- **Arrow**: `.btn-arrow` translates its trailing `→` 2px right on hover.
- **Sticky nav**: backdrop blur over translucent background.
- **Reduced motion**: `prefers-reduced-motion: reduce` collapses all transitions to `0ms` (recommended; document the user's preference to add explicit handling here when needed).

## 8. Voice & Brand

- **Tone**: Direct, declarative, editorial. Headlines read like labels, not slogans.
- **Capitalization**: Sentence case for headlines and buttons. Uppercase reserved for eyebrows (`02 — TYPE`) and mono labels.
- **Numerics**: Always mono, always tabular. No comma-style choices for low numbers.
- **Eyebrows**: Mono caps, 12px, 0.08em tracking, `--accent` color, format `NN — LABEL`.
- **Punctuation**: Em-dash minimal; commas and periods standard. Avoid colon-button CTAs.
- **Voice example**: "Six colors define the entire palette." — short, declarative, no marketing fluff.

## Source context

Every section in this document is grounded in the original Tesseract V1 evidence: `tesseract-design-system.html` (748 lines, KRAFTON India), the single copied file from source project `bc218b55-0e24-49ec-aa01-1dadeda3d5cd`. Tokens, component classes, type scale, spacing, and copy tone were extracted verbatim from that source. No values were invented — see `context/provenance.md` for the full derivation chain.

## Anti-patterns

- ❌ Introducing a new color outside the six-token palette.
- ❌ Using `--accent` as a background wash or large fill area.
- ❌ Adding drop shadows, gradients, or glow effects.
- ❌ Adding emoji as feature icons — Tesseract uses line SVG marks inside `.feature-mark` cells only.
- ❌ Rounding anything outside 8px (or 999px for pill primitives).
- ❌ Hard-coding hex, px, or rem values where a token exists.
- ❌ Adding a second display face "for variety" — one face drives the system.
- ❌ Saturated accent in hover states that fight the warm-quiet baseline.
- ❌ Pure-black or pure-white — Tesseract uses `#0c0c0c` and `#f3f3f3` for a softer register.
- ❌ Card-grid sprawl with no section breath — every section earns a hairline divider and 96px block padding above the fold.
