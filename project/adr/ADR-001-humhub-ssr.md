# ADR-001: HumHub Community Edition (v1.19.6) + Yii2 SSR Architecture

- **Status:** Accepted
- **Date:** `2026-12-25`
- **Stage:** `01-initialization`
- **Verified Upstream:** `humhub/humhub` `v1.19.6` (`52e49dbab8b0bffd2c32f33b68967f446381e1ee`)

## Context

Space Station Social (SSS) needs a public, standalone social network for SS13/SS14 players, artists, mappers, developers, and roleplayers — supporting user profiles, friends/follows, posts/comments/likes, communities (Spaces), search, private messaging, notifications, and human-led moderation — delivered by a lean team as one maintainable modular monolith.

We audited `humhub/humhub` `v1.19.6`, `humhub/mail` `v3.4.8`, `humhub/reportcontent` `v1.3.1`, and `cryals/space-web-kit` `999c4591` to confirm whether HumHub CE's native Yii2 Server-Side Rendering (SSR) lifecycle can support SSS without forking HumHub core or rewriting the frontend into a React SPA.

## Decision

1. **Adopt HumHub CE `v1.19.6` (PHP 8.2+ / Yii2) as the sole social backend and SSR web runtime.**
2. **Never edit upstream HumHub core (`@humhub`).** All SSS customizations MUST live in:
   - Environment/config overrides (`HUMHUB_CONFIG__*`, `HUMHUB_WEB_CONFIG__*`, `HUMHUB_FIXED_SETTINGS__*`, `infra/humhub/common.php`).
   - Custom Yii2/HumHub modules mounted under `/data/modules-custom/<module-id>` using documented events (`WallEntryControls`, `Menu`, `BaseStack`, `StreamQuery`, `GateManager`, `ActiveRecord::EVENT_*`), widgets, migrations, and i18n message catalogs.
   - A custom HumHub theme under `/data/themes/<theme-name>` using SCSS compiled from Space Web Kit tokens and Yii2 `pathMap` view overrides (Stage 03).
3. **Preserve Yii2 SSR + HumHub PJAX (`humhub.client.pjax`) as the primary UI delivery model.**
   - Do **not** couple the frontend to `humhub/rest` (which is a separate external module, not in CE core) and never expose service API keys to browsers.
   - Adapt Space Web Kit (`MIT`) as compiled SCSS tokens/components plus lightweight `humhub.module(...)` progressive enhancement scripts. Isolated client islands are allowed only for self-contained interactive widgets with demonstrated value.
4. **Enforce strict human-led moderation and pseudonymous defaults via custom SSS extension modules** (not core patches), addressing verified upstream gaps found during Stage 01 audit.

## Verified Evidence & Known Constraints

- **Extension coverage verified in source**: HumHub v1.19.6 exposes comprehensive non-invasive hooks: `Menu::EVENT_INIT/RUN`, `BaseStack::EVENT_INIT/RUN`, `Widget::EVENT_CREATE`, `StreamQuery::EVENT_BEFORE/AFTER_FILTER`, `GateManager::EVENT_INIT` (post-auth user gates for onboarding/sanctions/appeals), `ModuleDiscoveryService` (`#[WithoutModuleAutoload]` for upgrade safety), and per-file `ThemeViews` `pathMap`.
- **Verified core limitations requiring custom modules in Stages 02–04**:
  1. `InitialData::bootstrap()` requires `firstname` + `lastname` by default — must be overridden so registration stays pseudonymous without real names or phone numbers.
  2. `UserController::actionDisable()` leaves `user_http_session` rows and `auth_key` intact — must attach a `User::EVENT_AFTER_UPDATE` listener for immediate session/token revocation.
  3. `Content` UI visibility is binary (`PRIVATE`/`PUBLIC`) and `User::getDefaultContentVisibility()` hardcodes `PUBLIC` — privacy defaults must be enforced explicitly.
  4. `humhub-reportcontent` v1.3.1 contains high-severity conflict-of-interest defects (comment reports check parent post author; Space queues leak `system_admin_only` reports) and lacks audit logging or user/Space/DM reporting — SSS must build/wrap a dedicated moderation module.
  5. MySQL boolean full-text search (`minAndTermLength = 3`) drops 2-char SS13/SS14 terms (`AI`, `RD`, `CM`, `TG`) and lacks Russian stemming — accepted for MVP with future `AbstractDriver` option in P1/P2.

## Consequences

- **Positive**: Zero core merge conflicts on HumHub security releases; native Yii2 CSRF, file ACL (`DownloadAction`), Altcha CAPTCHA, PJAX navigation, and built-in migrations/queue/cron out of the box.
- **Negative**: Tightly coupled PHP modules and HumHub themes form a combined work subject to `AGPL-3.0-only` (including Section 13 network corresponding-source disclosure); certain deep UX customizations must respect Bootstrap/HumHub DOM structures and PJAX lifecycle re-initialization.
