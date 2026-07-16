# UI Kit — Tesseract Design System

A reusable Claude Design applied interface kit. The kit composes every component in the Tesseract token system into product surfaces so future agents can lift them as canonical patterns.

## What is inside

```
ui_kits/app/
├── index.html                   ← applied interface kit (dashboard, project list, settings, component library)
├── README.md                    ← this file
└── components/
    ├── layout.css               ← container, section, grid, stack, row primitives
    ├── navigation.css           ← top nav, footer, anchor links
    ├── buttons.css              ← .btn, .btn-primary, .btn-secondary, .btn-ghost, .btn-arrow
    ├── cards.css                ← .card, .card-flat, .card-rule, .metric-card
    └── forms.css                ← .field, .input, .textarea, focus state
```

`index.html` is a single-page HTML file with four anchored screens. It links `../../colors_and_type.css` and imports modular files from `ui_kits/app/components/` so each concern stays inspectable in isolation.

## Files

The kit ships as a single composed HTML file plus modular CSS:

| File | Role |
|------|------|
| `ui_kits/app/index.html` | Composed interface — four product screens in one page |
| `ui_kits/app/components/layout.css` | Container, section, grid, stack, row primitives |
| `ui_kits/app/components/navigation.css` | Top nav, footer, anchor links |
| `ui_kits/app/components/buttons.css` | All button variants and states |
| `ui_kits/app/components/cards.css` | Card variants and metric-card |
| `ui_kits/app/components/forms.css` | Field, input, textarea, focus states |

`index.html` is the composed entry point. It loads all five component stylesheets and applies screen-specific overrides in a `<style>` block. Future agents can import individual component files (e.g. `components/buttons.jsx` mappings for React) or the full composed page.

## Source basis

Every class name, spacing value, and color reference in this kit matches `DESIGN.md §6` and the source evidence in `tesseract-design-system.html` (V1). The patterns were lifted from `tesseract-design-system.html` and re-applied in applied-product context per the design system's layout posture rules. No classes were invented — every selector exists in the source V1 evidence or is derived directly from it. The Dashboard, ProjectList, Settings, and Composer screens compose shared primitives into distinct product surfaces.

## Usage

1. **Open `index.html`** in any browser. It links `../../colors_and_type.css` and imports `ui_kits/app/components/*.css`.
2. **Scroll or click** the top-nav anchors to jump between screens.
3. **Edit any `:root` value** in `colors_and_type.css` — every component in the kit reflows.
4. **Lift patterns** by copying the `<section>` markup you need into your own artifact. The kit is the canonical reference, not a stub.

### Composing a new screen

1. Add a new `<section id="new-screen">` inside `<main class="container">`.
2. Link it from the `<header class="topnav">` nav.
3. Compose using component classes from `DESIGN.md §6` and modular CSS from `ui_kits/app/components/`.
4. Keep the `<link rel="stylesheet" href="../../colors_and_type.css" />` at the top of `<head>` — do not inline the token block.
5. Run the audit and fix every error and warning.

## Design Notes

All component patterns were lifted from `tesseract-design-system.html` (V1) and re-applied in applied-product context per the design system's layout posture rules. The design is based on a single source — every color, spacing value, and component class traces to that evidence. Key layout decisions:

- The Dashboard uses four metric cards, a token-health progress section, and an activity feed — all built from `.card`, `.metric-card`, `.pill`.
- The ProjectList screen demonstrates row layout using CSS Grid for flexible column sizing.
- The Settings screen shows toggle switches built with a `.toggle-track` + `::after` pseudo-element — no images required.
- The Composer and PreviewCard components in the component library demonstrate every variant of every control in one view.
- The Sidebar navigation uses `.sidebar` + `.settings-nav` grid patterns shared across screens.
- Typography follows the Transducer ExtendedBlack single-face system with mono numerics.

## Reuse guide

To add a new screen or lift a pattern into another artifact:

1. Add a new `<section>` with a unique `id` attribute, or copy the markup you need.
2. Link it from the `<header class="topnav">` if it stays in the kit.
3. Use component classes from `DESIGN.md §6` and modular CSS from `ui_kits/app/components/`.
4. Keep `../../colors_and_type.css` linked at the top of `<head>` — do not inline the token block.
5. Run the audit:
   ```bash
   "$OD_NODE_BIN" "$OD_BIN" tools connectors design-system-package-audit --path . --fail-on-warnings
   ```

## Future agents — quick reference

- **Tokens**: `../../colors_and_type.css` is the contract. Change a value there; everything reflows.
- **Layout**: `.container`, `.section`, `.grid-*`, `.stack`, `.row` from `components/layout.css`.
- **Components**: `.btn-*`, `.card*`, `.pill`, `.tag`, `.feature`, `.field`, `.input`, `.ds-table` — see `DESIGN.md §6` for full inventory.
- **Eyebrow**: every section starts with `<p class="eyebrow">NN — LABEL</p>`. Mono caps, 12px, `--accent`.
- **Accent ration**: one accent on the screen at a time, max twice. If three uses appear, demote one.
- **Validation**: run the audit before committing. Treat warnings as blockers.
