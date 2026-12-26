# HumHub Theme Architecture & View Overrides (`THEME_OVERRIDES.md`)

> Pinned core engine: HumHub CE `v1.19.6` (`52e49dba`).
> Custom theme name: `space-station-social` (mounted read-only at `/data/themes/space-station-social:ro`).
> Companion UI module: `modules/sss-theme` (mounted read-only at `/data/modules-custom/sss-theme:ro`).

## 1. Architecture & Clean Separation from Core

HumHub CE `v1.19.6` publishes everything inside an active theme folder except `views/` and `scss/` into `/data/assets/<hash>/` (`protected/humhub/components/Theme.php:389-392`). To prevent build tooling (`package.json`, `node_modules/`, raw SCSS sources) from ever reaching the PHP container or public webroot:

1. **Build workspace (repo-only, never mounted in Docker):** `themes/swk-build/` contains `package.json`, `package-lock.json`, `build.mjs`, modular SWK-adapted SCSS (`scss/{tokens,foundations,components,patterns,motion}/`), and `js/sss-ui.js`.
2. **Runtime theme (read-only Docker mount):** `themes/space-station-social/` contains:
   - `scss/{variables.scss,build.scss,_root.scss,_theme.scss}` — HumHub-native `$baseTheme: "HumHub"` Sass bridge compiled by `ThemeHelper::buildCss()`.
   - `css/sss-swk.min.css` — deterministic pure-JS Dart Sass (`sass@2.3.0`) output built by `npm run build` in `themes/swk-build/`.
   - `fonts/*.woff2` + `fonts/LICENSES.txt` — self-hosted `Inter` & `JetBrains Mono` (`400–700`, `cyrillic` + `latin`, `SIL-OFL-1.1`).
   - `img/{logo-long.svg,logo-tall.svg,icon.svg,ATTRIBUTION.txt}` — owner-supplied `CC-BY-SA-4.0` brand logos with full attribution.
   - `js/sss-ui.js` — lightweight HumHub module (`humhub.module('sss.ui', ...)`, `initOnPjaxLoad = true`, zero React).
   - `views/` — minimal audited view overrides listed below.
3. **Companion UI module (`modules/sss-theme/`):**
   - Registers `css/sss-swk.min.css` and `js/sss-ui.js` on `View::EVENT_END_BODY` (immediately before Yii2 flushes `$assetBundles` into rendered `<head>`/`<body>` tags) **only when `Yii::$app->view->theme->name === 'space-station-social'`**.
   - Persists validated theme/mode/shape/motion preferences (`Preference.php`, `POST /sss-theme/preference/save`) via user settings + `HttpOnly`/`SameSite=Lax` cookie so SSR renders `<html>` attributes at frame 0 with zero FOUC.
   - Provides progressive accessibility enhancement (`enhanceA11y()` in `js/sss-ui.js`) that normalizes positive upstream `tabindex` (`#activity-box-content`), non-standard `autocomplete` values, unlabeled search DatePicker/Select2 controls, and icon-only upstream links without editing HumHub core or `modules/mail`.
   - Provides dev-only Component Gallery (`/sss-theme/gallery/index`), strictly gated to `SSS_ENV_MARKER === 'sss-dev-local'` and loopback `http://127.0.0.1[:port]` `baseUrl` (`404` everywhere else).
   - Performs zero ACL, authentication, moderation, or social model mutations.

## 2. Deterministic Build & Reproducibility (`V07`)

```bash
npm ci --prefix themes/swk-build --ignore-scripts
npm run --prefix themes/swk-build build
git diff --exit-code themes/space-station-social
```

GitHub Actions `Repository Hygiene & Static Validation` executes this build on every PR and fails if generated assets drift from source SCSS/JS.

## 3. Theme Switching & Instant Diagnostic Rollback (`V07`)

HumHub CE `v1.19.6` provides built-in CLI theme switching (`protected/humhub/commands/ThemeController.php`):

```bash
# Inspect active theme and parent chain
docker compose exec -T humhub /app/yii theme/info

# Roll back instantaneously to stock HumHub theme (for diagnostics)
docker compose exec -T humhub /app/yii theme/switch HumHub

# Re-activate Space Station Social SWK theme
docker compose exec -T humhub /app/yii theme/switch space-station-social
```

Because `modules/sss-theme` checks `Yii::$app->view->theme->name === 'space-station-social'` before registering `SwkAsset`, and all view overrides live strictly inside `themes/space-station-social/views/`, switching to `HumHub` immediately restores stock HumHub without uninstalling modules or editing config. `scripts/sss-dev.sh bootstrap-cli` also honors `SSS_THEME=HumHub` to bootstrap directly on the stock theme.

## 4. Audited View Override Registry

Every view override mirrors an exact upstream HumHub CE `v1.19.6` template (`52e49dba`) and preserves all HumHub widget IDs, PJAX boundaries, CSRF metadata, and `data-action-*` hooks:

| Override Path (`themes/space-station-social/views/...`) | Upstream Original (`52e49dba`) | Purpose | Preserved Core Contracts & `data-*` Hooks | Compatibility Checks |
| --- | --- | --- | --- | --- |
| `layouts/main.php` | `protected/humhub/views/layouts/main.php` | SSR `<html>` attributes (`data-bs-theme`, `data-swk-*`), skip-to-content link, SWK topbar with appearance popover button, accessible mobile drawer | `AppAsset::register`, `beginPage`/`head`/`beginBody`, `#topbar-first`, `#topbar-second`, `#top-menu-nav`, `#search-menu-nav`, `SiteLogo`, `NotificationArea`, `AccountTopMenu`, `Chooser`, `TopMenu`, `TopMenuRightStack`, `<main id="main-content">` | `E01–E15`, `V01–V08` |
| `user/views/layouts/main.php` | `protected/humhub/modules/user/views/layouts/main.php` | SSR `<html>` attributes on auth/recovery layout + SWK brand nameplate header and centered container | `AppAsset::register`, `.login-container`, `FooterMenu::LOCATION_LOGIN`, `beginPage`/`endPage` | `E01`, `E02`, `V01`, `V04` |
| `humhub/widgets/views/logo.php` | `protected/humhub/widgets/views/logo.php` | Render `logo-long.svg` (desktop) and `icon.svg` (narrow mobile) inside dark Navy high-contrast brand plate without modifying `CC-BY-SA-4.0` SVGs | `SiteLogo::PLACE_TOP_MENU`, `SiteLogo::PLACE_LOGIN`, `Yii::$app->homeUrl`, custom admin logo fallback (`Yii::$app->img->logo->exists()`) | `V01` (`320–1920px`), `V04` |
| `dashboard/views/dashboard/index_guest.php` | `protected/humhub/modules/dashboard/views/dashboard/index_guest.php` | Add restrained SWK guest welcome & independence panel with real Sign in / Create account CTAs (zero fake counters) above public discovery stream | `Html::beginContainer`, `DashboardContent::widget`, `Sidebar`, `NewSpaces`, `FooterMenu::LOCATION_SIDEBAR`, `/sss-access/auth/{index,signup}` links with `data-pjax="0"` | `E01`, `E06`, `V01`, `V04`, `V06` |
| `error/index.php` | `protected/humhub/views/error/index.php` | Style `403`/`404`/`500` errors as restrained SWK diagnostic panels without leaking stack traces | `Html::encode($message)`, `Button::primary($buttonLabel)->link($buttonHref, false)`, `FooterMenu` | `V05`, `V06` |
| `error/401_guests.php` | `protected/humhub/views/error/401_guests.php` | Replace upstream modal login button (`user/auth/login`) with direct `data-pjax="0"` link to `/sss-access/auth/index` + back button | `Html::encode($message)`, `data-action-click="client.back"`, `FooterMenu` | `E06`, `V05` |

> **Admin UI Policy:** Upstream `/admin/*` views are intentionally **not** overridden; they inherit the SWK token bridge cleanly so administrative controls remain 100% functional, readable, and upgrade-safe.
