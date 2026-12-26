# Stage 03 handoff - Space Web Kit (SWK) SSR theme & M3 Expressive motion

## Scope, Baseline & Provenance

Development and isolated CI only. No public deployment or Stage 04 (`04-rc`) hardening claimed.

| Field | Value |
| --- | --- |
| Application repository baseline | `ss14-art/s-s-s` @ `86b4b35` (PRs [#37](https://github.com/ss14-art/s-s-s/pull/37), [#38](https://github.com/ss14-art/s-s-s/pull/38), [#39](https://github.com/ss14-art/s-s-s/pull/39)) |
| Core engine | HumHub CE `v1.19.6` (`52e49dba`), zero upstream core edits |
| Design system source | `cryals/space-web-kit` @ `999c45910fb98381a19360d04666d2ecb1446fd3` (`MIT`, `Copyright (c) 2026 cryals`) |
| Theme runtime path | `themes/space-station-social/` (mounted read-only at `/data/themes/space-station-social:ro`) |
| Theme build workspace (repo-only) | `themes/swk-build/` (`sass@2.3.0`, `@fontsource/inter@6.0.0`, `@fontsource/jetbrains-mono@6.0.0`; never mounted in Docker) |
| Companion UI module | `modules/sss-theme/` (mounted read-only at `/data/modules-custom/sss-theme:ro`) |
| Linux CI verification run | [51948708942](https://github.com/ss14-art/s-s-s/actions/runs/51948708942) (`PASS`, `E01–E15` + `V01–V08` + 18/18 `axe-core` WCAG 2.2 AA, `0` console/asset errors) |
| Windows workstation Docker status | `BLOCKED` by host virtualization (static checks and deterministic Sass build ran locally; all container/Playwright/axe checks ran on Ubuntu 24.04 CI) |

Design and architecture specifications published alongside this stage:
- [TOKEN_MAP.md](../TOKEN_MAP.md) — SWK -> SSS -> Bootstrap 5.3 / HumHub `--hh-*` mapping, WCAG 2.2 AA luminance audit, z-index ladder, and explicit `SSS extension` tokens.
- [MOTION_MAP.md](../MOTION_MAP.md) — Material Design 3 Expressive spatial vs effects split, interaction matrix, PJAX teardown, and fixes for all 3 upstream `prefers-reduced-motion` defects.
- [SWK_REFERENCE_BOARD.md](../SWK_REFERENCE_BOARD.md) — Pinned SWK visual reference board, typography/icon budgets, and responsive contracts.
- [THEME_OVERRIDES.md](../THEME_OVERRIDES.md) — Build/runtime isolation, deterministic build, CLI rollback to stock `HumHub`, and the audited 6-file view override registry.
- [ASSET_REGISTER.csv](../ASSET_REGISTER.csv) & [ASSET_REGISTER.md](../ASSET_REGISTER.md) — Full provenance and license separation (`AGPL-3.0-only` code, `MIT` adapted SWK SCSS, `SIL-OFL-1.1` self-hosted fonts, `CC-BY-SA-4.0` untouched brand logos).

## Build, Theme Switching & Rollback Commands

```bash
# Deterministic SWK theme asset build (reproduced byte-for-byte in CI on every PR)
npm ci --prefix themes/swk-build --ignore-scripts
npm run --prefix themes/swk-build build
git diff --exit-code themes/space-station-social

# Inspect active HumHub theme
docker compose exec -T humhub /app/yii theme/info

# Instant diagnostic rollback to stock HumHub theme (zero SWK CSS/JS/view overrides loaded)
docker compose exec -T humhub /app/yii theme/switch HumHub

# Re-activate Space Station Social SWK theme
docker compose exec -T humhub /app/yii theme/switch space-station-social

# Full Stage 02 + Stage 03 verification on a disposable Linux Docker host
bash scripts/sss-dev.sh up
bash scripts/sss-dev.sh bootstrap-cli
bash scripts/sss-dev.sh bootstrap-cli
bash scripts/sss-dev.sh smoke-test
npm install --prefix scripts/e2e --no-save --ignore-scripts playwright@1.58.2 @axe-core/playwright@4.14.1
scripts/e2e/node_modules/.bin/playwright install chromium --only-shell
bash scripts/e2e/social.sh
docker compose stop && docker compose up -d --wait --wait-timeout 120
docker compose exec -T -e SSS_ENV_MARKER=sss-dev-local humhub /app/yii sss-qa/verify
node scripts/e2e/swk.mjs
```

## Functional (`E01–E15`) & Visual / A11y / Motion / Perf (`V01–V08`) Results

All 15 Stage 02 functional/security scenarios (`E01–E15`, including persistence across container restart) and all 8 Stage 03 visual/a11y/motion/rollback/perf checks (`V01–V08`) passed on [Ubuntu 24.04 CI run 51948708942](https://github.com/ss14-art/s-s-s/actions/runs/51948708942) with **`0` browser console/page errors**, **`0` failed static assets**, **`0` external/CDN requests**, and **`hasReact: false`** on every page.

| Check | Result | Verified Scope (`51948708942`) |
| --- | --- | --- |
| `E01–E15` | `PASS` | Full Stage 02 MVP regression suite (TOTP auth/recovery, profile, friendships/blocks, posts/comments/likes, guest & Space ACL, Cyrillic/paginated search, Messenger + 429 rate limit, web notifications, moderation/recusal/deactivation, media re-encode/CSRF, restart persistence) under active `space-station-social` theme. |
| `V01` | `PASS` | `106` responsive checks across 13 EN/RU screens (guest, auth, feed, profile, people, spaces, space, search, messenger, rules, gallery) at `1920`, `1440`, `1024`, `768`, `640` (`200%` zoom reflow proxy), `390`, `375`, `320` CSS px — **`maxOverflowPx: 0`**, zero clipped topbar controls. |
| `V02` | `PASS` | Native HumHub skip link (`#main-content`) focused on first Tab; keyboard open/close of `#sss-appearance-popover`; server-persisted `POST /sss-theme/preference/save` surviving full reload on SSR frame 0; `Escape` focus restoration; `44x44` CSS px mobile drawer button; drawer Tab/Shift+Tab focus trap and scroll-lock cleanup. |
| `V03` | `PASS` | OS `prefers-reduced-motion: reduce` with `motion=auto` (unset `data-swk-motion`) zeroes `--swk-motion-travel-sm: 0px`, `--swk-motion-stagger-step: 0ms`, clamps spatial duration to `160ms`, and sets `.sss-skeleton` `animation-name: none`; explicit `motion=off` sets `0ms`; rapid popover/drawer toggles leave zero stuck state; PJAX navigation to Spaces closes open popovers cleanly. |
| `V04` | `PASS` | Pinned `@axe-core/playwright@4.14.1` (`wcag2a`, `wcag2aa`, `wcag21aa`, `wcag22aa`) across **18 screen x theme combinations** (12 screens in Dark Navy, 4 in Light Navy, 2 in Dark Cyan Sharp): **18/18 passed with `0` violations** (`blockingCount: 0`, zero critical, serious, moderate, or minor violations). |
| `V05` | `PASS` | `404` diagnostic error panel (desktop + mobile zero overflow), guest private `401`/`403` panel leaking zero private Space title/content, empty search results, empty reports view, and dev gallery disabled/validation/checkbox/skeleton states. |
| `V06` | `PASS` | Caddy `/uploads/file/*` `403`, private post/attachment/preview/DM denials under SWK theme, invalid preference allowlist sanitization (`nanotrasen`/`dark`/`nano`/`auto`), and missing-CSRF `400` rejection on `POST /sss-theme/preference/save`. |
| `V07` | `PASS` | Deterministic build verified in CI (`git diff --exit-code themes/space-station-social`); live CLI rollback `/app/yii theme/switch HumHub` removes all SWK CSS/JS/`data-swk-*` attributes and restores cleanly via `/app/yii theme/switch space-station-social`. |
| `V08` | `PASS` | Before/after performance metrics collected on identical CI runner & fixtures (table below); `externalBlocked: []`, `failedAssets: []`, `consoleErrors: []`, zero React runtime, all LCP/CLS/bundle budgets met. |

## Before / After Performance Baseline (`V08`, CI Run `51948708942`)

Single-run lab proxy measurements collected sequentially on the same Ubuntu 24.04 CI runner against identical seeded fixtures (not field RUM data):

| Surface | Metric | Stock `HumHub` | `space-station-social` (SWK) | Target (Lab Proxy) |
| --- | --- | --- | --- | --- |
| Guest (`/`) | `DCL` / `Load` / `LCP` | `527ms` / `575ms` / `292ms` | `518ms` / `519ms` / `292ms` | `LCP <= 2500ms` |
| Guest (`/`) | `CLS` / Fonts | `0.0027` / `11` (`246 KB`) | `0.0025` / `6` (`185 KB`) | `CLS <= 0.1` |
| Feed (`/dashboard`) | `DCL` / `Load` / `LCP` | `530ms` / `563ms` / `320ms` | `593ms` / `593ms` / `348ms` | `LCP <= 2500ms` |
| Feed (`/dashboard`) | `CLS` / Fonts | `0.0163` / `9` (`212 KB`) | `0.0206` / `5` (`165 KB`) | `CLS <= 0.1` |
| Space (`QA Station B`) | `DCL` / `Load` / `LCP` | `474ms` / `475ms` / `228ms` | `527ms` / `527ms` / `272ms` | `LCP <= 2500ms` |
| Space (`QA Station B`) | `CLS` / Fonts | `0.0112` / `11` (`246 KB`) | `0.0096` / `7` (`205 KB`) | `CLS <= 0.1` |
| Search (`QuasarGarden`) | `DCL` / `Load` / `LCP` | `460ms` / `506ms` / `620ms` | `459ms` / `460ms` / `620ms` | `LCP <= 2500ms` |
| Search (`QuasarGarden`) | `CLS` / Fonts | `0.0009` / `10` (`228 KB`) | `0.0006` / `7` (`208 KB`) | `CLS <= 0.1` |
| Dev Gallery (`/sss-theme/gallery`) | `DCL` / `Load` / `LCP` / `CLS` | N/A | `504ms` / `508ms` / `548ms` / `0.0005` | `LCP <= 2500ms`, `CLS <= 0.1` |

Compiled deterministic SWK bundle weights:
- `themes/space-station-social/css/sss-swk.min.css`: `93,987 B` raw / **`13,705 B` gzip** / **`11,369 B` brotli** (SHA-256 prefix `ac62fd9faf7a4a90`)
- `themes/space-station-social/js/sss-ui.js`: `17,637 B` raw / **`4,272 B` gzip** / **`3,573 B` brotli** (SHA-256 prefix `949198667a1da07b`)
- `themes/space-station-social/fonts/*.woff2` (16 `cyrillic` + `latin` subsets, `400–700`): `218,540 B` total on disk (only active unicode ranges requested by browser: `165–227 KB`)

## Masked Visual Evidence (`swk-qa` Artifact, Run `51948708942`)

Full 21-capture artifact downloadable within 14 days via `gh run download 51948708942 -R ss14-art/s-s-s -n swk-qa -D artifacts/03`. Representative masked captures embedded below:

### Before (Stock `HumHub`) vs After (`space-station-social` SWK)

![Before: Stock HumHub guest screen](../assets/swk-stage03/before-stock-guest.png)

![After: Space Station Social SWK guest screen](../assets/swk-stage03/after-swk-guest.png)

### Four-Palette / Two-Geometry Dev Component Gallery & Light Mode

![SWK Component Gallery — SS14 Navy Dark Chamfer](../assets/swk-stage03/gallery-navy-dark-nano.png)

![SWK Component Gallery — SS14 Cyan Dark Sharp](../assets/swk-stage03/gallery-cyan-dark-tgui.png)

![Feed in SS14 Navy Light mode with dark Navy brand plate](../assets/swk-stage03/feed-navy-light.png)

### Mobile Russian Viewport, Appearance Switcher & Focus-Trapped Drawer

![Mobile 390px Russian guest view](../assets/swk-stage03/guest-ru-mobile.png)

![Appearance switcher popover with keyboard focus ring](../assets/swk-stage03/appearance-popover-open.png)

![Mobile offcanvas drawer with focus trap](../assets/swk-stage03/mobile-drawer-open.png)

## Known Deviations from Upstream SWK (`SSS extensions`)

1. **WCAG 2.2 AA contrast tokens:** `--sss-text-muted-aa` (`4.59:1–6.14:1`), `--sss-danger-text` (`6.00:1–6.57:1`), `--sss-eyebrow-text` (`5.8:1–8.3:1`), and `.space-acronym` (`>= 7.2:1`) supplement SWK raw muted/highlight tokens where small text fell below `4.5:1`.
2. **Dark Navy brand plate (`--sss-brand-plate-bg`):** Wraps untouched `CC-BY-SA-4.0` brand SVGs so white `"SPACE"` lettering keeps `> 15:1` contrast in light mode without creating derivative vector artwork.
3. **Bootstrap 5.3 z-index & child-theme asset safety:** Z-index layers remapped to `1020..1080`; HumHub core relative `../img/{select_arrow,placeholder-postform-arrow,mime/*}.png` URLs replaced with inline SVG data URIs so child-theme asset directories produce zero `404` requests.
4. **Progressive `enhanceA11y()` in `sss-ui.js`:** Normalizes upstream HumHub positive `tabindex` (`#activity-box-content[tabindex="1"]`), invalid `autocomplete` tokens, unlabeled search DatePicker/Select2 controls, and icon-only upstream buttons (`#icon-messages`, `#mail-conversation-create-button`, `a[data-bs-target="#globalModal"]`) without touching upstream PHP.
5. **Pure-JS Sass (`sass@2.3.0`) & Zero React:** Replaces native `sass-embedded` for cross-platform `npm ci --ignore-scripts` determinism across Windows and Ubuntu Linux; zero React runtime loaded on SSR pages.
6. **Three upstream `prefers-reduced-motion` defects fixed:** `data-swk-motion` left unset by default (`auto`), media-query parity mirrored for offcanvas/pulse/skeletons, and zero hardcoded spatial travel px left in reduced-motion paths.

## Gate SWK Verdict & Remaining Stage 04 (`04-rc`) Backlog

- **Gate SWK verdict: `PASS` on the Linux CI baseline (`86b4b35`, run `51948708942`).** Local Windows Docker checks remain `BLOCKED` by host virtualization.
- **Stop here — do not deploy publicly, declare production-ready, or start Stage 04 automatically.**
- **Stage 04 (`04-rc`) backlog:** Selected-message reporting (`DM-03`), appeals/timed sanctions/retention (`MOD-02`), account self-deletion and prominent AGPL-3.0-only §13 source offer + updated `AftrLite` `CC-BY-SA-4.0` credits footer (`PRIV-01` RC), strict CSP without `*` and `TRUSTED_HOSTS` proxy hardening (`SEC-01` RC), backup/restore + rollback drill (`OPS-03`), and resolving open owner decisions in [OWNER_DECISIONS.md](../OWNER_DECISIONS.md).
