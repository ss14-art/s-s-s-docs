# SWK Visual Reference Board (`SWK_REFERENCE_BOARD.md`)

> Pinned SWK reference: `cryals/space-web-kit` @ `999c45910fb98381a19360d04666d2ecb1446fd3` (`MIT`, `Copyright (c) 2026 cryals`).
> All captures below are real headless screenshots from the pinned SWK showcase (`0` console errors, captured in Stage 01). No external stock images are used.

## 1. Art Direction for Space Station Social

Space Station Social applies Space Web Kit's **restrained technical panel aesthetic** to a daily-use social network:

- **Content first:** User posts, artwork, code snippets, Spaces, and conversations hold visual priority over chrome.
- **Calm technical depth:** Dark Navy (`#13151d` canvas -> `#1a1d27` surface -> `#222634` elevated) and Cyan (`#131619` -> `#1a1e23` -> `#22272e`) palettes plus calibrated Light pairs, separated by crisp `1px` borders (`--swk-border-subtle` / `default` / `strong`) and outer-only shadows.
- **Authentic SWK geometry:** User-selectable `nano` **Chamfer** (45° 2-layer `1px` top-right & bottom-left cuts on primary buttons, badges, and hero cards) and `tgui` **Sharp** (`0px` cuts, `2px` radius).
- **No decorative clutter:** No neon glow spam, CRT blur, constant scanlines, glassmorphism blur layers, or forced intro animations.

## 2. Palette & Geometry Captures

| Navy Dark (`nanotrasen` + `dark` + `nano` Chamfer) | Cyan Dark (`ss14-system` + `dark` + `tgui` Sharp) |
| --- | --- |
| ![SWK Navy Dark Chamfer](assets/swk/01-home-nanotrasen-dark-nano.png) | ![SWK Cyan Dark Sharp](assets/swk/02-home-ss14-system-dark-tgui.png) |
| Source: `_themes.scss:5-94,331-337` | Source: `_themes.scss:96-172,339-344` |

| Navy Light (`nanotrasen` + `light`, Cyrillic RU) | Tokens & M3 Expressive Motion Spec |
| --- | --- |
| ![SWK Navy Light RU](assets/swk/03-home-light-mode-ru.png) | ![SWK Tokens & M3E](assets/swk/05-tokens-nanotrasen-dark.png) |
| Source: `_themes.scss:174-251` | Source: `_tokens-primitives.scss:160-366`, `motion.ts` |

## 3. Component Primitives & Brand Contrast Captures

| Button States & 2-Layer 1px Chamfer | Form Controls & Validation | Cards (Chamfer & Square) |
| --- | --- | --- |
| ![SWK Buttons](assets/swk/06-button-states.png) | ![SWK Forms](assets/swk/08-form-components.png) | ![SWK Cards](assets/swk/09-card-components.png) |
| Source: `button/styles/index.scss:33-260` | Source: `forms/forms.scss:16-260` | Source: `layout/layout.scss:191-260` |

### Brand Wordmark Light-Mode Contrast Verification

![Brand Logos Contrast Verification](assets/swk/10-brand-logos-contrast.png)

- Verified defect on light surfaces: white `"SPACE"` letterforms in `assets/logo-long.svg` and `assets/logo-tall.svg` (`CC-BY-SA-4.0`) disappear against `#ffffff` / `#f3f5f8`.
- Stage 03 fix (`TOKEN_MAP.md` §5): render brand logos inside a compact dark Navy nameplate (`--sss-brand-plate-bg: #161923`) across all 4 themes so the untouched `CC-BY-SA-4.0` SVG artwork maintains `> 15:1` contrast on both dark and light palettes.

## 4. Typography & Icon Policy

- **UI Sans:** Self-hosted `Inter` (`400;500;600;700`, `cyrillic` + `latin` WOFF2, `SIL-OFL-1.1`) — zero Google Fonts CDN requests.
- **Technical Monospace:** Self-hosted `JetBrains Mono` (`400;500;600;700`, `cyrillic` + `latin` WOFF2, `SIL-OFL-1.1`) — adds weight `700` missing in upstream SWK to eliminate faux-bold on badges, timestamps, and recovery codes.
- **Icons:** HumHub core FontAwesome icons remain functional inside existing widgets; new SSS chrome controls (appearance popover, mobile drawer, skip link, gallery examples) use lightweight inline SVGs (`< 10 KB` total) rather than bundling SWK's `3.56 MB` `material-symbols-sharp.woff2` font.

## 5. Responsive Layout & Density Rules

- **Breakpoints tested (`V01`):** `320px`, `375px`, `390px`, `768px`, `1024px`, `1440px`, `1920px`, plus `200%` browser zoom in both Russian and English.
- **Desktop (`>= 1024px`):** Clean two-tier HumHub topbar (brand nameplate, centered notification/DM controls, right appearance switcher + account menu; secondary nav bar with Space chooser, top nav, search trigger) over fluid 2-column content + sidebar layout.
- **Tablet (`768px–991px`):** Right sidebar stacks cleanly below main stream; topbar stays single-line with zero overlap.
- **Mobile (`320px–767px`):** Single-column fluid layout, compact brand icon (`icon.svg` at narrow widths to prevent the 390px collision observed in Stage 01), accessible slide-out navigation drawer (`#sss-mobile-drawer`) with focus trap and `>= 44×44` CSS px primary touch targets, and zero duplicate tab-order trees.
