# Space Web Kit (SWK) Design System & Motion Inventory

> Audited source: `cryals/space-web-kit` @ `999c45910fb98381a19360d04666d2ecb1446fd3` (`MIT`, `Copyright (c) 2026 cryals`).
> Local build verification: `pnpm install --frozen-lockfile` (93 packages, zero lifecycle scripts in `package.json`) + `tsc --noEmit && vite build` **PASSED** (82 modules, 7.14 s).
> Headless screenshot verification: 10 real screens captured silently via `chrome-headless-shell` with **0 browser console errors** and **0 uncaught exceptions**.

## Visual Reference Captures (Headless Verification)

### Palettes, Modes & Geometry

| Navy Dark (`nanotrasen`, `nano` Chamfer, EN) | Cyan Dark (`ss14-system`, `tgui` Sharp, EN) |
| --- | --- |
| ![SWK Navy Dark Chamfer](assets/swk/01-home-nanotrasen-dark-nano.png) | ![SWK Cyan Dark Sharp](assets/swk/02-home-ss14-system-dark-tgui.png) |

| Navy Light (`nanotrasen`, `light`, Cyrillic RU verified) | Tokens & M3 Expressive Spring Physics |
| --- | --- |
| ![SWK Navy Light RU](assets/swk/03-home-light-mode-ru.png) | ![SWK Design Tokens and M3E](assets/swk/05-tokens-nanotrasen-dark.png) |

### Core Interactive Surfaces

| Button States & 1px Chamfer | Forms, Validation & TGUI Sliders | Cards (Chamfer & Square) |
| --- | --- | --- |
| ![SWK Button Playground](assets/swk/06-button-states.png) | ![SWK Form Controls](assets/swk/08-form-components.png) | ![SWK Cards](assets/swk/09-card-components.png) |

---

## 1. Critical Corrections vs Preliminary Report Hints

1. **Four themes (2x2 matrix), not three**: `packages/design-system/scss/_themes.scss` defines **4 complete semantic palettes** across `[data-swk-theme]` x `[data-swk-mode]`: `nanotrasen` Dark (`:root`), `ss14-system` Dark, `nanotrasen` Light (`light-neutral` alias), and `ss14-system` Light (cool cyan-tinted light palette omitted from SWK README).
2. **`TGUI Sharp` is a geometry mode, not a color palette**: `[data-swk-shape='nano']` ("Chamfer", 45-degree 1px cut corners) vs `[data-swk-shape='tgui']` ("Sharp", `0px` cuts + `2px` radius).
3. **Layer A -> Layer B token chain is unlinked in upstream SCSS**: `_themes.scss` specifies calibrated raw hex/rgba literals directly instead of `var(--swk-navy-*)` / `var(--swk-neutral-*)`; control height tokens (`26/34/42px`) are unused while components use `24/30/38px` (buttons) and `26/30/38px` (inputs).
4. **Heavy icon font bundle (`3.56 MB`)**: Vite production build emitted `dist/assets/material-symbols-sharp-*.woff2` at **3,561.10 kB**. Stage 03 MUST subset WOFF2 or render inline SVGs rather than shipping a 3.56 MB icon font.
5. **JetBrains Mono missing weight `700`**: `index.html:10` loads weights `400;500;600` only, causing faux-bold on badges, countdowns, and navbar brand; SSS must self-host weights `400;500;600;700` with `cyrillic` + `latin`.
6. **Mobile topbar overflow at 390px**: Headless capture at `390x844` showed the brand label colliding with the palette pill — keep mobile navbar controls compact in Stage 03.

---

## 2. Semantic Design Token Matrix (`packages/design-system/scss/_themes.scss`)

| Token | `nanotrasen` Dark (`:root`) | `ss14-system` Dark | `nanotrasen` Light | `ss14-system` Light |
| --- | --- | --- | --- | --- |
| `--swk-bg-canvas` | `#13151d` | `#131619` | `#f3f5f8` | `#f1f5f7` |
| `--swk-bg-surface` | `#1a1d27` | `#1a1e23` | `#ffffff` | `#ffffff` |
| `--swk-bg-elevated` | `#222634` | `#22272e` | `#ffffff` | `#ffffff` |
| `--swk-bg-inset` | `#0f1118` | `#0f1215` | `#ebeff5` | `#e8eff3` |
| `--swk-bg-subtle` | `#262b3b` | `#292f37` | `#e4e9f2` | `#e0eaef` |
| `--swk-border-subtle` / `default` / `strong` | `#262b3b` / `#3a4259` / `#576282` | `#272d35` / `#3a434e` / `#586575` | `#dfe4ee` / `#c3ccdc` / `#909cb5` | `#dae5ec` / `#bcccd6` / `#87a0b0` |
| `--swk-focus-border` / `--swk-focus-halo` | `#c9ae7d` / `rgba(201,174,125,0.34)` | `#7bb9d9` / `rgba(123,185,217,0.34)` | `#484d75` / `rgba(72,77,117,0.24)` | `#2a657d` / `rgba(42,101,125,0.24)` |
| `--swk-text-primary` / `secondary` / `muted` | `#eef0f6` / `#aeb5c9` / `#788096` | `#eef2f5` / `#afb9c3` / `#798490` | `#181c26` / `#4a5468` / `#707b92` | `#141e24` / `#435561` / `#687c8a` |
| `--swk-primary` / `hover` / `active` / `border` | `#4b5076` / `#5b618e` / `#3c4060` / `#6f76ab` | `#3b5568` / `#496980` / `#2e4352` / `#5f84a1` | `#484d75` / `#3b3f63` / `#2e3250` / `#333757` | `#2d5d73` / `#244d60` / `#1b3b4a` / `#1f4454` |
| `--swk-secondary` / `hover` / `border` | `#384e60` / `#456076` / `#597991` | `#43474d` / `#535860` / `#6a717c` | `#384e60` / `#2d404f` / `#273745` | `#434c54` / `#353d44` / `#2f363c` |
| `--swk-positive` / `warning` / `danger` | `#367843` / `#c18e36` / `#a82428` | `#367843` / `#c18e36` / `#a82428` | `#2e6e3b` / `#ad7b22` / `#b42225` | `#2e6e3b` / `#ad7b22` / `#b42225` |
| `--swk-highlight` / `border` | `#a88b5e` / `#c9ae7d` | `#9b2236` / `#c74257` | `#8f7448` / `#78603a` | `#9b2236` / `#801b2c` |
| `--swk-link-text` / `hover` | `#94b4ec` / `#bcd2f7` | `#7cb6d6` / `#a5d0e8` | `#3d4785` / `#2b3261` | `#21607a` / `#17475c` |
| `--swk-backdrop` | `rgba(8,10,16,0.72)` | `rgba(8,10,14,0.72)` | `rgba(16,20,30,0.45)` | `rgba(14,22,28,0.45)` |

### Typography, Geometry & Shadows (`_tokens-primitives.scss`, `_themes.scss`, `_sbox-compat.scss`)
- **Fonts**: `--swk-font-sans: 'Inter', 'Noto Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`; `--swk-font-mono: 'JetBrains Mono', 'Cascadia Mono', 'Consolas', monospace`.
- **Type scale**: `xs: 11px`, `sm: 12px`, `md: 13px`, `base: 14px`, `lg: 15px`, `xl: 18px`, `2xl: 22px`, `3xl: 28px`; line heights `1.2 / 1.35 / 1.5`.
- **Spacing**: `0, 2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 32, 40px`.
- **Geometry**: `nano` sets `--swk-surface-cut-sm/md/lg: 5px / 7px / 9px` and `--swk-control-radius: 2px`; `tgui` sets all cuts to `0px`.
- **1px Chamfer Perimeter (`_sbox-compat.scss:57-171`)**: Two-layer pseudo-element polygon (`::before` `inset: 0` border layer + `::after` `inset: 1px` fill layer with inner cut `max(0px, calc(var(--_sf-cut) - 0.6px))`), animated via CSS Typed OM `@property --_btn-cut` and `@property --_sf-cut`.
- **Shadows (outer only, zero `inset`)**: `--swk-shadow-sm: 0 1px 2px rgba(0,0,0,0.28)`, `--swk-shadow-md: 0 4px 12px rgba(0,0,0,0.36)`.
- **Focus**: Rectilinear `box-shadow: 0 0 0 2px var(--swk-focus-halo)`; chamfered polygons use `filter: drop-shadow(0 0 3px var(--swk-focus-halo))`.

---

## 3. Motion Physics & `prefers-reduced-motion` Audit

SWK implements Material Design 3 Expressive motion split across **Spatial** springs (`damping < 1`, overshoot permitted for `transform`/corners) and **Effects** springs (`damping = 1.0`, critically damped for `opacity`/colors), plus faster critically damped exits (`_tokens-primitives.scss:167-366`, `tokens/motion.ts`):

| Token | Expressive (`:root`) | Standard | Reduced | Off |
| --- | --- | --- | --- | --- |
| `--swk-motion-spatial-fast` | `cubic-bezier(0.42, 1.67, 0.21, 0.90)` / `350ms` (ζ=0.6, k=800) | `cubic-bezier(0.27, 1.06, 0.18, 1.00)` / `350ms` | `cubic-bezier(0.31, 0.94, 0.34, 1.00)` / `140ms` | `0ms` |
| `--swk-motion-spatial-default` | `cubic-bezier(0.38, 1.21, 0.22, 1.00)` / `500ms` (ζ=0.8, k=380) | `cubic-bezier(0.27, 1.06, 0.18, 1.00)` / `500ms` | `cubic-bezier(0.34, 0.80, 0.34, 1.00)` / `160ms` | `0ms` |
| `--swk-motion-spatial-slow` | `cubic-bezier(0.39, 1.29, 0.35, 0.98)` / `650ms` (ζ=0.8, k=200) | `cubic-bezier(0.27, 1.06, 0.18, 1.00)` / `750ms` | `cubic-bezier(0.34, 0.88, 0.34, 1.00)` / `200ms` | `0ms` |
| `--swk-motion-effects-fast / default / slow` | `150ms / 200ms / 300ms` (ζ=1.0) | `150ms / 200ms / 300ms` | `120ms / 150ms / 180ms` | `0ms` |
| `--swk-motion-exit-fast / default / slow` | `130ms / 180ms / 240ms` (ζ=1.0) | `130ms / 180ms / 240ms` | `100ms / 120ms / 140ms` | `0ms` |
| `--swk-motion-stagger-step` (cap 8) | `26ms` | `16ms` | `0ms` | `0ms` |
| `--swk-motion-press-scale` / `morph-cut-press` | `0.945` / `3px` | `0.97` / `5px` | `1` / unchanged | `1` |

### Verified `prefers-reduced-motion` Defects to Fix in SSS Stage 03
1. SWK docs root hardcodes `data-swk-motion="expressive"` (`index.html:2`, `App.tsx:119`), defeating `:root:not([data-swk-motion='expressive'])` under OS reduced motion. **SSS rule**: leave `data-swk-motion` unset unless user explicitly overrides in settings.
2. `.swk-offcanvas` fade-only and `.swk-video__status-dot` live-pulse suppression match only `[data-swk-motion='reduced']`, omitting `@media (prefers-reduced-motion: reduce)`.
3. Keyframes in `media.scss:504-515` (`swk-slide-*`, `swk-shake`, `swk-spring-pop`) and drawer `±100%` slides hardcode pixel distances instead of `--swk-motion-travel-*`.

### Performance Guardrails
- **GPU-safe**: All 53 `@keyframes` animate `transform` and `opacity` only.
- **Avoid layout thrash on dense social streams**: Upstream animates `height` (`Accordion`/`Toggle`/`Alert`), `width`/`left` (`Progress`/`Range`/`Tab`), and `padding`/`flex-grow` (`ButtonGroup` neighbor shift). In SSS stream cards, avoid `padding`/`flex-grow` transitions on action bars and prefer `transform: scaleX()/translateX()` for live indicators.

---

## 4. Component Catalog & HumHub SSR Portability Summary (89 Components / 81 Catalog Entries)

| Category | Count | Components | Portability Breakdown |
| --- | --- | --- | --- |
| **Icons & Buttons** | 3 | `Icon`, `Button`, `ButtonGroup` | **3 Pure CSS/HTML** (`P-CSS`) |
| **Actions** | 4 | `Close`, `Link`, `Toggle`, `Totop` | **2 P-CSS**, **2 Lightweight JS** (`P-JS`) |
| **Content & Typography** | 9 | `Base`, `Heading`, `Text`, `Article`, `Comment`, `DescriptionList`, `List`, `Leader`, `Divider` | **9 P-CSS** |
| **Layout & Utilities** | 18 | `Container`, `Section`, `Grid`, `Flex`, `Column`, `Card`, `Tile`, `Align`, `Margin`, `Padding`, `Width`, `Height`, `Position`, `Sticky`, `Visibility`, `UtilityPanel`, `Inverse`, `Print` | **18 P-CSS** |
| **Data Display & Feedback** | 12 | `Alert`, `Badge`, `Label`, `NotificationStack`, `Placeholder`, `Progress`, `Spinner`, `Countdown`, `Table`, `Accordion`, `Filter`, `Sortable` | **6 P-CSS**, **6 P-JS** (map `NotificationStack` -> HumHub `ui.status`, `Table` -> Yii2 `GridView`) |
| **Forms & Input** | 9 | `FormField`, `Input`, `Textarea`, `Select`, `Checkbox`, `Radio`, `Range`, `Search`, `Upload` | **5 P-CSS** (convert checkbox/radio to `:checked +` sibling CSS), **4 P-JS** (`Upload` -> HumHub `file`, `Select` -> native/Select2 skin) |
| **Navigation** | 13 | `Breadcrumb`, `Nav`, `Navbar`, `Subnav`, `Tab`, `Switcher`, `Pagination`, `Dotnav`, `Iconnav`, `Thumbnav`, `Slidenav`, `SlidenavContainer`, `Dropnav` | **6 P-CSS** (`Pagination` -> Yii2 `LinkPager`), **7 P-JS** |
| **Overlays & Popups** | 8 | `Modal`, `Offcanvas`, `Dropdown`, `Drop`, `Dropbar`, `Tooltip`, `Overlay`, `Lightbox` | **1 P-CSS**, **7 P-JS** (skin HumHub `ui.modal`, Bootstrap dropdown/tooltip, Blueimp Lightbox) |
| **Media & Motion Utilities** | 13 | `Svg`, `Image`, `Background`, `Cover`, `Marker`, `Video`, `Slider`, `Slideshow`, `Animation`, `Transition`, `ScrollTrigger`, `Scrollspy`, `Parallax` | **6 P-CSS**, **4 P-JS**, **3 Optional Island candidates** (`Marker`, `Video`, `Sortable` only if bespoke interactive feature is approved) |

### Accessibility Gaps in Upstream SWK to Fix During Stage 03 Porting
- `Modal`: add focus trap and `aria-labelledby` (delegated cleanly via HumHub/Bootstrap modal).
- `Select`: add `ArrowUp`/`ArrowDown` keyboard navigation (or use native `<select>` / Select2).
- `Table`: add `aria-sort` on sortable `<th>` headers.
- `Accordion`: add `aria-controls` linking trigger buttons to panels.
- `FormField`: use Yii2 `ActiveField` so `<label for="...">` always binds to input `id`.

## 5. HumHub Yii2 SSR Adaptation Strategy (Stage 03)

1. Compile selected SWK token + component SCSS via Dart Sass (`sass-embedded`) into a custom HumHub theme under `/data/themes/sss-swk/` (zero React runtime required for core social pages).
2. **Never import `_reset.scss` verbatim** — bridge `--swk-*` tokens onto HumHub/Bootstrap CSS variables (`--hh-*`, `--bs-*`) so ProseMirror, Select2, and core widgets remain intact.
3. **Remap Z-Index ladder** from SWK `50..100` to Bootstrap-compatible CSS variables (`--sss-z-sticky: 1020`, `--sss-z-dropdown: 1035`, `--sss-z-backdrop: 1040`, `--sss-z-modal: 1050`, `--sss-z-tooltip: 1070`, `--sss-z-toast: 1080`).
4. Persist `data-swk-theme`, `data-swk-mode`, and `data-swk-shape` server-side in user settings/cookie so SSR renders the chosen palette on frame 0 without FOUC.
5. Bind progressive-enhancement JS behaviors (sliding tab indicator, offcanvas mobile drawer, search clear, toast enter/exit) via `humhub.module('sss.ui', ...)` with `module.initOnPjaxLoad = true`.
