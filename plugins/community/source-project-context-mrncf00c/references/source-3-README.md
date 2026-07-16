# Tesseract Design System

> KRAFTON India · Design Platform · Version 1.0
> A reusable Claude Design package for the shared visual language of KRAFTON India digital products.

## Product Overview

Tesseract is the brand-built design system for **KRAFTON India · Design Platform** — the shared visual language that ships across marketing pages, product surfaces, internal tooling, and decks. It is a **tokens-first** system: every layout pulls from CSS custom properties on `:root`, never from hard-coded values. The system provides a complete color, typography, spacing, radius, and component library that enables teams to ship consistent interfaces quickly.

### Source product

Tesseract Design System V1 — a single HTML file (`tesseract-design-system.html`, 748 lines) copied from source Open Design project `Tesseract Design System V1` (`bc218b55-0e24-49ec-aa01-1dadeda3d5cd`). Every token, class, and copy pattern in this package is traceable to that source. See `context/provenance.md` for the derivation chain and `context/source-context.md` for the source project metadata.

### Primary surfaces

Web properties across KRAFTON India — marketing pages, product UI, internal tooling dashboards, decks, and landing pages. Responsive layout with a single-column collapse under 920px. Container max-width 1120px.

### Core capabilities

Six CSS custom property tokens drive all color decisions. One type face (Transducer ExtendedBlack) handles display, body, and UI text. Eight modular CSS files cover layout, navigation, buttons, cards, forms, and spacing. Six review previews inspect colors, typography, spacing, components, brand assets, and applied UI. A four-screen applied interface kit (`ui_kits/app/index.html`) composes every component into realistic product surfaces. Source evidence is preserved verbatim with a full provenance chain.

### System in one sentence

Six tokens. Two type scales on a single face. 8px grid. Square corners. One accent, used sparingly.

## Source Context

The package is derived from a single local source folder: the original Tesseract V1 artifact at `tesseract-design-system.html`, copied into this workspace from Open Design project `bc218b55-0e24-49ec-aa01-1dadeda3d5cd`. See `context/source-context.md` for the source project metadata, generation contract, and copied files inventory. Every token, component class, and copy pattern in this package is grounded in source evidence — no values were invented. The full derivation chain lives in `context/provenance.md`.

## Package Contents

```
DESIGN.md                        ← system specification (authoritative visual contract)
README.md                        ← this package guide
SKILL.md                         ← reusable Claude Design skill
colors_and_type.css              ← :root token block — paste into <style> first
context/
  provenance.md                  ← source evidence chain & derivation notes
  source-context.md              ← source project metadata & generation contract
preview/
  colors-primary.html            ← six palette swatches + contrast ratios
  typography-specimens.html      ← display, body, mono, full type scale
  spacing-tokens.html            ← 8px spacing track + radius reference
  components-buttons.html        ← buttons, cards, pills, tags, fields, tables, feature cells
  brand-assets.html              ← asset slots, wordmark variants, font delivery note
  applied-ui.html                ← embedded source V1 page + kit screenshots
ui_kits/
  app/
    index.html                   ← applied interface kit (dashboard, project list, settings, component library)
    README.md                    ← applied kit navigation & screen map
    components/
      buttons.css                ← modular button styles
      cards.css                  ← modular card styles
      forms.css                  ← modular field/input/textarea styles
      navigation.css             ← modular top nav styles
      layout.css                 ← modular container/section/grid primitives
assets/                          ← logos, wordmarks, imagery (slots ready)
build/                           ← compiled CSS/JS bundles (slots ready)
fonts/                           ← Transducer ExtendedBlack font files (slots ready)
tesseract-design-system.html     ← source V1 evidence (do not edit)
```

### Preserved assets, fonts, and build artifacts

The V1 source did not include binary font files, raster logos, or product imagery. The package preserves the source evidence and reserves slots for runtime and brand assets so future evidence drops in without restructuring:

- **fonts/** Transducer ExtendedBlack `.woff2` files. Add when the license allows redistribution. The fonts directory holds brand font binaries preserved from source evidence. Example: `fonts/transducer-extended-black.woff2`.
- **assets/** Logos, wordmarks, product imagery. Add SVGs or PNGs when brand delivers them. The assets directory holds preserved brand files; `preview/brand-assets.html` references this directory. Example: `assets/tesseract-wordmark.svg`.
- **build/** Compiled CSS/JS bundles. Empty by design (this is a design-system package, not a compiled library). The build directory will hold generated artifacts when the build pipeline runs. Example: `build/tesseract.min.css`.
- **`tesseract-design-system.html`** — source V1 evidence preserved at workspace root, do not edit.
- **`ui_kits/app/index.html`** — substantive applied component example lifted from V1 component patterns, not a stub.
- **`ui_kits/app/components/`** — modular component stylesheets lifted from V1 primitives, one file per concern.

### ui_kits/app

`ui_kits/app/` is the applied interface kit for Tesseract. It composes every component in the token system into product surfaces:

- **`index.html`** — four screens in one page with anchor navigation: `#dashboard`, `#project-list`, `#settings`, `#components`. Links `../../colors_and_type.css` and imports modular files from `ui_kits/app/components/`.
- **`components/`** — modular stylesheets (`buttons.css`, `cards.css`, `forms.css`, `navigation.css`, `layout.css`) loaded by `index.html`.
- **`README.md`** — kit navigation, screen map, reuse workflow, design notes, source basis.

See `ui_kits/app/README.md` for the full screen map and reuse guide.

## Preview Manifest

Review cards in `preview/`, ordered by inspection sequence:

| Preview path | Review purpose | Source-backed evidence |
|---|---|---|
| `preview/colors-primary.html` | Verify all six tokens render and contrast passes WCAG AA | Six palette swatches from `DESIGN.md §2`, OKLch values, contrast table |
| `preview/typography-specimens.html` | Check display, body, mono rendering at screen size | Type scale tokens from `DESIGN.md §3`, fluid `clamp()` specimens |
| `preview/spacing-tokens.html` | Confirm 8px grid alignment and absence of shadows | Spacing tokens from `DESIGN.md §4`, radius chips |
| `preview/components-buttons.html` | Exercise every component variant | Button, card, pill, tag, field, table, feature-cell classes from `DESIGN.md §6` |
| `preview/brand-assets.html` | Inspect asset slots and font delivery note | Asset directory slots (`assets/`, `fonts/`, `build/`) |
| `preview/applied-ui.html` | Source V1 page alongside kit screenshots | Embedded `tesseract-design-system.html` source evidence |

To inspect a card, open the file directly in any browser, or use the Design Files panel.

## Package reuse guide

### Quick start

1. Copy `colors_and_type.css` into the first `<style>` block of any new artifact, or link it: `<link rel="stylesheet" href="../../colors_and_type.css" />`.
2. Use layout primitives (`.container`, `.section`, `.grid-*`, `.stack`, `.row`) and component classes (`.btn`, `.card`, `.pill`, `.tag`, `.field`, `.input`, `.feature`, `.ds-table`, `.topnav`) from `ui_kits/app/index.html`.
3. Follow the eyebrow pattern on every section: `<p class="eyebrow">NN — LABEL</p>`.

### Review Workflow

1. **Colors** — open `preview/colors-primary.html` and verify all six tokens render correctly and contrast ratios pass WCAG AA.
2. **Typography** — open `preview/typography-specimens.html` and check display, body, mono rendering at your screen size.
3. **Spacing & radius** — open `preview/spacing-tokens.html` and confirm 8px grid alignment and absence of shadows.
4. **Components** — open `preview/components-buttons.html` and exercise every component variant (primary, secondary, ghost, small, disabled, all card variants).
5. **Brand assets** — open `preview/brand-assets.html` to see asset slots and the font delivery note.
6. **Applied UI** — open `ui_kits/app/index.html` for the full applied kit across four product screens, and `preview/applied-ui.html` for the source V1 page embedded alongside kit screens.
7. **Validate** — run the audit and fix every error and warning:
    ```bash
    "$OD_NODE_BIN" "$OD_BIN" tools connectors design-system-package-audit --path . --fail-on-warnings
    ```

## Contributing

1. Propose a token change in `DESIGN.md §2` (requires sign-off).
2. Update `colors_and_type.css` to match.
3. Regenerate previews if visual scope changes.
4. Run the audit and fix all errors and warnings.

## License

© Tesseract Design System · KRAFTON India · Design Platform · 2026
Open source · design@krafton.in
