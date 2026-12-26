# Design Token Map (`TOKEN_MAP.md`)

> Pinned upstream sources:
> - `cryals/space-web-kit` @ `999c45910fb98381a19360d04666d2ecb1446fd3` (`MIT`, `Copyright (c) 2026 cryals`)
> - HumHub CE `v1.19.6` (`52e49dba`) — `protected/humhub/resources/scss/{variables.scss,_root.scss,maps.scss}` (Bootstrap 5.3 + `--hh-*` custom properties)

This document is the single source of truth for Stage 03 (`space-station-social` HumHub theme). Every color, spacing, geometry, z-index, and typography value traces directly to pinned SWK tokens or is explicitly labeled **`SSS extension`**. Never introduce ad-hoc magic hex values in screen partials.

## 1. Theme & Geometry Attribute Matrix (`<html>`)

Set server-side in `themes/space-station-social/views/layouts/main.php` and `views/user/views/layouts/main.php` via `humhub\modules\sssTheme\Preference::htmlAttributes()` so SSR renders frame 0 without FOUC:

| Attribute | Allowed Values | Default | Purpose |
| --- | --- | --- | --- |
| `data-swk-theme` | `nanotrasen`, `ss14-system` | `nanotrasen` | Selects SWK Navy (`nanotrasen`) vs Cyan (`ss14-system`) palette |
| `data-swk-mode` | `dark`, `light` | `dark` | Selects SWK Dark vs Light surface hierarchy |
| `data-bs-theme` | `dark`, `light` | `dark` | Synchronizes HumHub CE 1.19.6 / Bootstrap 5.3 native color mode with `data-swk-mode` |
| `data-swk-shape` | `nano`, `tgui` | `nano` | Selects SWK 45° 1px Chamfer (`nano`) vs Rectilinear Sharp (`tgui`, `0px` cuts, `2px` radius) |
| `data-swk-motion` | *(omitted = auto)*, `expressive`, `standard`, `reduced`, `off` | *(omitted)* | **Left unset by default** so OS `@media (prefers-reduced-motion: reduce)` always takes effect automatically |

## 2. Color & Surface Token Bridge

| SWK Original Token | SSS Semantic Alias | Bootstrap 5 / HumHub Mapping | Primary Consumers | Source (`999c4591`) |
| --- | --- | --- | --- | --- |
| `--swk-bg-canvas` | `--sss-bg-canvas` | `--bs-body-bg`, `--hh-background-color-page` | `body`, page canvas, behind cards/panels | `_themes.scss:11,100,179,256` |
| `--swk-bg-surface` | `--sss-bg-surface` | `--hh-background-color-main`, `--bs-tertiary-bg` | `.panel`, `.card`, stream wall entries, directory cards | `_themes.scss:12,101,180,257` |
| `--swk-bg-elevated` | `--sss-bg-elevated` | `--bs-secondary-bg`, dropdown/modal headers | `#topbar-second`, `.dropdown-menu`, `.modal-content`, popovers | `_themes.scss:13,102,181,258` |
| `--swk-bg-inset` | `--sss-bg-inset` | input/textarea/search/composer backgrounds | `.form-control`, `.form-select`, `.ProseMirror`, `code`, `pre`, comment wells | `_themes.scss:14,103,182,259` |
| `--swk-bg-subtle` | `--sss-bg-subtle` | `--hh-background-color-secondary`, hover fills | Table stripe/hover, active nav hover, list hover, badges | `_themes.scss:15,104,183,260` |
| `--swk-border-subtle` | `--sss-border-subtle` | `--bs-border-color-translucent`, dividers | `<hr>`, card header/footer hairlines, comment dividers | `_themes.scss:18,106,185,262` |
| `--swk-border-default` | `--sss-border-default` | `--bs-border-color`, `--hh-background3` | Panel/card 1px perimeter, inputs, tables, nav borders | `_themes.scss:19,107,186,263` |
| `--swk-border-strong` | `--sss-border-strong` | `--hh-background4`, modal/dropdown perimeter | Hover borders, modal frames, dropdown menus, active drawers | `_themes.scss:20,108,187,264` |
| `--swk-focus-border` | `--sss-focus-border` | `--bs-focus-ring-color`, focus border | `:focus-visible` border on controls, links, inputs | `_themes.scss:23,110,189,266` |
| `--swk-focus-halo` | `--sss-focus-halo` | `0 0 0 2px var(--swk-focus-halo)` / `drop-shadow` | Focus ring (rectilinear) & polygon halo (chamfered buttons) | `_themes.scss:24,111,190,267` |
| `--swk-text-primary` | `--sss-text-primary` | `--bs-body-color`, `--hh-text-color-highlight`, `--hh-text-color-main` | Headings, body copy, post text, input text, labels | `_themes.scss:28,114,193,270` |
| `--swk-text-secondary` | `--sss-text-secondary` | `--hh-text-color-default`, `--hh-text-color-secondary` | Form labels, nav links, secondary metadata, modal prose | `_themes.scss:29,115,194,271` |
| `--swk-text-muted` | `--sss-text-muted-raw` | Decorative icons / non-text hints only | Separator glyphs (`/`), non-critical icons | `_themes.scss:30,116,195,272` |
| *(SSS extension)* | `--sss-text-muted-aa` | `--hh-text-color-soft`, `--hh-text-color-soft2`, `--bs-secondary-color` | Timestamps, helper text, placeholders, captions (`>= 4.59:1` WCAG AA across all 4 themes) | `SSS extension` (calibrated from SWK slate/steel) |
| `--swk-text-disabled` | `--sss-text-disabled` | Disabled control text | `:disabled` buttons/inputs/links | `_themes.scss:31,117,196,273` |
| `--swk-text-on-accent` | `--sss-text-on-accent` | `--hh-primary-contrast`, `--hh-accent-contrast` | Text inside filled primary/secondary/positive/danger buttons & topbar | `_themes.scss:32,118,197,274` |
| `--swk-primary` / `hover` / `active` / `border` / `tint` | `--sss-primary*` | `--bs-primary`, `.btn-primary`, active indicators | Primary CTAs, active nav accent, topbar primary plate | `_themes.scss:35-40,120-125,199-204,276-281` |
| `--swk-secondary` / `hover` / `active` / `border` / `tint` | `--sss-secondary*` | `--bs-secondary`, `.btn-secondary` | Secondary actions, Space accent chips | `_themes.scss:43-48,127-132,206-211,283-288` |
| `--swk-default-bg` / `hover` / `active` / `border` | `--sss-control-*` | `.btn-default`, `.btn-light`, neutral toggles | Neutral buttons, filter selects, toolbar icons | `_themes.scss:51-56,134-139,213-218,290-295` |
| `--swk-positive` / `border` / `tint` | `--sss-positive*` | `--bs-success`, `--hh-*-color-success` | Save confirmation, accepted membership/friend, valid state | `_themes.scss:67-71,148-152,227-231,304-308` |
| `--swk-warning` / `border` / `tint` | `--sss-warning*` | `--bs-warning`, `--hh-*-color-warning` | Caution banners, moderation warning notices, pending review | `_themes.scss:73-75,154-156,233-235,310-312` |
| `--swk-danger` / `hover` / `active` / `border` / `tint` | `--sss-danger*` | `--bs-danger`, `--hh-*-color-danger` | Destructive actions, deactivation, form validation borders | `_themes.scss:59-64,141-146,220-225,297-302` |
| *(SSS extension)* | `--sss-danger-text` | Form inline error text (`>= 6.0:1` on surface) | `.help-block-error`, `.invalid-feedback`, `.alert-danger` text | `SSS extension` (`#f07579` dark / `#b42225` light) |
| *(SSS extension)* | `--sss-eyebrow-text` | Hero & dev styleguide eyebrow labels (`>= 5.8:1` on surface) | `.sss-guest-hero__eyebrow` across all 4 palettes (`#c9ae7d` Navy Dark, `#f07579` Cyan Dark, `#78603a` Navy Light, `#801b2c` Cyan Light) | `SSS extension` (replaces `#c74257` Cyan Dark eyebrow which measured `3.9:1`) |
| `--swk-highlight` / `border` / `tint` | `--sss-highlight*` | `--bs-accent`, `--hh-background-color-highlight` | Active tab underline, unread highlight, pinned focus accent | `_themes.scss:77-79,158-160,237-239,314-316` |
| `--swk-link-text` / `hover` | `--sss-link*` | `--bs-link-color`, `--bs-link-hover-color` | Body links, mention links, breadcrumb links, permalinks | `_themes.scss:89-90,168-169,247-248,324-325` |
| `--swk-backdrop` | `--sss-backdrop` | `.modal-backdrop`, `.sss-drawer-backdrop` | Modals, offcanvas mobile navigation, lightbox overlays | `_themes.scss:93,171,250,327` |

### Verified WCAG 2.2 AA Contrast Audit (Computed Luminance Ratios)

| Pair | `nanotrasen` Dark | `ss14-system` Dark | `nanotrasen` Light | `ss14-system` Light | Target |
| --- | --- | --- | --- | --- | --- |
| `--swk-text-primary` on `--swk-bg-surface` | `14.76:1` | `14.88:1` | `17.03:1` | `16.92:1` | `>= 4.5:1` |
| `--swk-text-secondary` on `--swk-bg-surface` | `8.21:1` | `8.41:1` | `7.61:1` | `7.75:1` | `>= 4.5:1` |
| `--sss-text-muted-aa` (`SSS extension`) on `--swk-bg-surface` | `5.69:1` (`#8d96ae`) | `5.70:1` (`#8c98a5`) | `5.93:1` (`#5a647a`) | `6.14:1` (`#526471`) | `>= 4.5:1` |
| `--sss-text-muted-aa` on `--swk-bg-subtle` | `4.77:1` | `4.59:1` | `4.87:1` | `5.02:1` | `>= 4.5:1` |
| `--swk-link-text` on `--swk-bg-surface` | `8.01:1` | `7.59:1` | `8.61:1` | `6.96:1` | `>= 4.5:1` |
| `--swk-text-on-accent` on `--swk-primary` | `7.37:1` | `7.53:1` | `8.10:1` | `7.18:1` | `>= 4.5:1` |
| `--swk-text-on-accent` on `--swk-secondary` | `8.22:1` | `8.99:1` | `8.65:1` | `8.75:1` | `>= 4.5:1` |
| `--swk-text-on-accent` on `--swk-positive` | `5.08:1` | `5.15:1` | `6.16:1` | `6.16:1` | `>= 4.5:1` |
| `--swk-text-on-accent` on `--swk-danger` | `6.77:1` | `6.86:1` | `6.57:1` | `6.57:1` | `>= 4.5:1` |
| `--sss-danger-text` (`SSS extension`) on `--swk-bg-surface` | `6.03:1` (`#f07579`) | `6.00:1` (`#f07579`) | `6.57:1` (`#b42225`) | `6.57:1` (`#b42225`) | `>= 4.5:1` |
| `#151518` on `--swk-warning` | `6.24:1` | `6.24:1` | `4.89:1` | `4.89:1` | `>= 4.5:1` |

> **Why `--sss-text-muted-aa` exists:** Upstream SWK `--swk-text-muted` (`#788096` / `#798490` / `#707b92` / `#687c8a`) measures `3.82:1`–`4.40:1` on surface/elevated panels, just below WCAG 2.2 AA `4.5:1` for small body text. Keeping `--swk-text-muted` intact while routing readable metadata/captions to `--sss-text-muted-aa` preserves exact SWK hue character and guarantees AA compliance.

## 3. Typography, Spacing, Geometry & Shadows

| SWK Original Token | SSS Alias / Bootstrap Mapping | Value | Consumers | Source (`999c4591`) |
| --- | --- | --- | --- | --- |
| `--swk-font-sans` | `--bs-font-sans-serif`, `--bs-body-font-family` | `'Inter', 'Noto Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif` (self-hosted WOFF2 `400;500;600;700`, `cyrillic`+`latin`) | All UI copy, headings, inputs, forms | `_tokens-primitives.scss:101` |
| `--swk-font-mono` | `--bs-font-monospace` | `'JetBrains Mono', 'Cascadia Mono', 'Consolas', monospace` (self-hosted WOFF2 `400;500;600;700`, `cyrillic`+`latin`) | Code blocks, recovery codes, badges, timestamps, case IDs, nav headers | `_tokens-primitives.scss:102` |
| `--swk-text-xs` .. `--swk-text-3xl` | `--sss-text-*`, `$font-size-root: 14px` | `11 / 12 / 13 / 14 / 15 / 18 / 22 / 28px` | Micro badges -> page hero titles | `_tokens-primitives.scss:104-111` |
| `--swk-leading-tight / snug / normal` | `--bs-body-line-height: 1.5` | `1.2 / 1.35 / 1.5` | Headings / cards / long-form posts | `_tokens-primitives.scss:118-120` |
| `--swk-space-0` .. `--swk-space-20` | `--sss-space-*` | `0, 2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 32, 40px` | Component padding, grid gaps, shell spacing | `_tokens-primitives.scss:123-135` |
| `--swk-surface-cut-sm / md / lg` | Chamfer polygon cut (`nano` vs `tgui`) | `5px / 7px / 9px` (`nano`) \| `0px` (`tgui`) | 2-layer 1px chamfered CTAs, hero cards, badges | `_themes.scss:332-344` |
| `--swk-control-radius` | `--bs-border-radius`, `--bs-border-radius-sm` | `2px` | Inputs, panels, dropdowns, modals, `tgui` buttons | `_themes.scss:336,343` |
| `--swk-shadow-sm / md` | Outer shadows only (zero `inset`) | `0 1px 2px rgba(0,0,0,0.28)` / `0 4px 12px rgba(0,0,0,0.36)` | Elevated cards, popovers, dropdowns, modals | `_tokens-primitives.scss:155-157` |

## 4. Z-Index Ladder (`SSS extension` — Bootstrap 5.3 Alignment)

Upstream SWK uses `z-index: 50..100`, which falls underneath HumHub/Bootstrap fixed topbars (`1029`–`1030`) and modals (`1050`). SSS remaps every layer explicitly:

| SSS Token (`SSS extension`) | Value | Upstream SWK Equivalent | Consumers |
| --- | --- | --- | --- |
| `--sss-z-sticky` | `1020` | `z-index: 50` | Sticky filter bars, table headers |
| `--sss-z-topbar-sub` | `1029` | HumHub `#topbar-second` | Secondary navigation bar |
| `--sss-z-topbar` | `1030` | HumHub `#topbar-first` | Primary fixed topbar |
| `--sss-z-dropdown` | `1035` | `z-index: 65` | Appearance popover, dropdowns, Select2, Space chooser |
| `--sss-z-backdrop` | `1040` | `z-index: 100` | Modal & mobile drawer backdrops |
| `--sss-z-drawer` | `1045` | `z-index: 100` | Mobile offcanvas navigation drawer |
| `--sss-z-modal` | `1055` | `z-index: 100` | HumHub `ui.modal` dialogs, confirmation modals |
| `--sss-z-tooltip` | `1070` | `z-index: 80` | Tooltips, popovers |
| `--sss-z-toast` | `1080` | `z-index: 90` | HumHub `ui.status` toasts, skip-link focus overlay |

## 5. Brand Assets & Light-Mode Plate (`SSS extension`)

- **Brand logos (`assets/logo-long.svg`, `assets/logo-tall.svg`, `assets/icon.svg`, `CC-BY-SA-4.0`)** contain white `"SPACE"` letter paths that lose contrast on light surfaces (documented in `SWK_INVENTORY.md` & `10-brand-logos-contrast.png`).
- **SSS extension (`--sss-brand-plate-bg: #161923`, `--sss-brand-plate-border: #3a4259`)**: On both dark and light modes, the brand wordmark renders inside a compact dark Navy chamfered/sharp nameplate (`min-height: 34px`, crisp `1px` perimeter), keeping the original `CC-BY-SA-4.0` SVG artwork untouched with `> 15:1` contrast across all 4 themes.
