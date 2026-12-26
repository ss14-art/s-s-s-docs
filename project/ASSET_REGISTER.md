# Asset & License Register

> Machine-readable CSV source: [`ASSET_REGISTER.csv`](ASSET_REGISTER.csv)

This register tracks every owner-provided brand asset, Space Web Kit (`SWK`) token/component/font/icon dependency, and external reference asset with exact provenance, SHA/digest, license, attribution obligations, and reuse classification (`reuse`, `adapt`, `reference-only`, `blocked-license`, `unused`).

## Brand Assets Verification (`assets/*` in `ss14-art/s-s-s`)

All seven owner-provided files in `assets/` were inventoried and preserved untouched. Vector inspection confirmed that `icon.svg` (4 `<path>`), `logo-long.svg` (9 `<path>`), and `logo-tall.svg` (10 `<path>`) contain **pure vector outlines with zero embedded `<text>` or `@font-face` binaries**.

![Space Station Social Brand Assets Dark and Light Surface Contrast Preview](assets/swk/10-brand-logos-contrast.png)

### Verified Legal Provenance & Attribution Findings

| Component of Composite Logo | Source | Verified License | Attribution Requirement |
| --- | --- | --- | --- |
| **"SPACE"** white stylized lettering | `space-wizards/space-station-14` PR #44473 (`Resources/Textures/Logo/attribution.yml`) | `CC-BY-SA-4.0` | `AftrLite` (explicit `copyright: "By AftrLite"` in upstream `attribution.yml`; PR #44473 submitted by `Errant-4`) |
| **"STATION"** gray stylized lettering | `spacestation13/assets` (`images/logo-stylized.svg`, root `LICENSE`) | `CC-BY-SA-4.0` | `ZeWaka` / SS13 Contributors |
| **Red letter "S"** | `cryals` using `Lakki Reddy` typeface outlines | `SIL OFL 1.1` (font; outlines permitted in logos) -> composite artwork `CC-BY-SA-4.0` | `cryals` (font: Lakki Reddy, SIL OFL 1.1) |

!!! warning "Two Actionable Brand Findings for Stage 03"
    1. **Attribution discrepancy**: `assets/author.txt` currently lists `Errant-4` (PR submitter) without naming `AftrLite` (copyright holder recorded in SS14 `Resources/Textures/Logo/attribution.yml`) and omits the explicit `CC-BY-SA-4.0` URL and modification notice. Tracked in [OWNER_DECISIONS.md](OWNER_DECISIONS.md) to update credits before public launch.
    2. **Light-mode contrast**: As shown in the preview above, the white `"SPACE"` lettering vanishes against light surfaces (`#eef1f7`). In Stage 03 light mode, either render the wordmark inside a dark Navy header badge or supply a dark-ink light-mode variant (also under `CC-BY-SA-4.0`).

## Reuse Classification Summary

- **`reuse`**: Owner brand assets (`icon.{svg,png}`, `logo-long.png`, `logo-tall.png`, `author.txt` with updated notice) and SWK chamfer/focus SCSS mixins (`_sbox-compat.scss`).
- **`adapt`**: SWK 4-theme token sheet (`_themes.scss`), M3E motion tokens/keyframes (with `prefers-reduced-motion` fixes), component SCSS (with Bootstrap z-index remapping), self-hosted `Inter` + `JetBrains Mono` (adding weight `700`) WOFF2 subsets, subsetted/inline-SVG `Material Symbols Sharp` (avoiding the 3.56 MB full font), and light-mode logo treatment.
- **`reference-only`**: SWK React 19 TSX components (`packages/components/**/*.tsx`), SWK showcase SPA (`apps/docs/**`), and global `_reset.scss` (do not import verbatim into HumHub Bootstrap DOM).
- **`blocked-license`**: `humhub/documentation` checkout (missing root `LICENSE`; All Rights Reserved — never copy verbatim prose/images).
- **`unused`**: SWK README banners (`banner-dark.svg`, `banner-light.svg`).

## Stage 05 Derived & Bundled Assets

- **SWK Favicons (`themes/space-station-social/img/favicon.svg`, `favicon-512.png`, `favicon.ico`):** Derived from `assets/icon.svg` on SWK `nanotrasen` dark chamfer badge (`#1a1d27`/`#3a4259`/`#566182`), licensed under `CC-BY-SA-4.0` (`themes/space-station-social/img/ATTRIBUTION.txt`).
- **OG Card Fonts (`modules/sss-social/assets/fonts/Inter-Regular.ttf`, `Inter-Bold.ttf`, `OFL-1.1.txt`):** Official static TTF releases from `rsms/inter` v4.1 (`SIL-OFL-1.1`, full Latin + Cyrillic) used by `OgCardRenderer.php` for `1200×630` PNG cards.

## Compliance Boundaries

- **Never automatically declare third-party or `CC-BY-SA-4.0` assets as `AGPL-3.0-only`.** Keep brand media cleanly separated from `AGPL-3.0-only` HumHub/PHP code as an independent work in an aggregate, with full attribution in the site footer/credits page.
- Retain `Copyright (c) 2026 cryals` and the MIT license notice for all adapted SWK SCSS/tokens, `SIL OFL 1.1` notices for self-hosted `Inter` and `JetBrains Mono`, and `Apache-2.0` notice for `Material Symbols Sharp`.
