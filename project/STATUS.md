# Project status

| Field | State |
| --- | --- |
| Current stage | `03-swk` — Space Web Kit (SWK) HumHub SSR theme (`space-station-social` + `modules/sss-theme`). Development and isolated CI only. |
| Last updated | 2026-12-26 |
| Application baseline | [ss14-art/s-s-s at 86b4b35](https://github.com/ss14-art/s-s-s/commit/86b4b35) |
| Dependencies | [HumHub CE 1.19.6, Messenger 3.4.8, MariaDB 11.8, Redis 7.4](UPSTREAM_LOCK.md), SWK `999c4591` (adapted SCSS/tokens, zero React), self-hosted `Inter` + `JetBrains Mono` WOFF2 |
| Account and guest policy | [OD-06 confirmed](OWNER_DECISIONS.md). Public Spaces and explicitly public profiles, mandatory password and TOTP, recovery codes, native browser notifications only. |
| Windows Docker checks | `BLOCKED` by host virtualization. No local container startup or Docker-dependent browser runs. |
| Linux baseline | `PASS` on [Ubuntu 24.04 CI run 51948708942](https://github.com/ss14-art/s-s-s/actions/runs/51948708942) (PR #39 head `fade194`, merged as `86b4b35`). Deterministic SWK build, double bootstrap, 8/8 smoke checks including instant `HumHub` theme rollback, `E01–E15`, `V01–V08`, 106/106 responsive checks (`0px` overflow), and 18/18 `axe-core` WCAG 2.2 AA scans (`0` violations). |
| Gate INIT | `PASS` on the [Stage 01 Linux baseline](handoffs/01-initialization.md). Mailpit evidence applies only to that historical stack. |
| Gate MVP | `PASS` on the [Stage 02 Linux CI baseline](handoffs/02-mvp.md) (`4fe027e`, run `51938340172`, `0` browser console errors). |
| Gate SWK | `PASS` on the [Stage 03 Linux CI baseline](handoffs/03-swk.md) (`86b4b35`, run `51948708942`, `E01–E15` + `V01–V08` PASS, 18/18 `axe-core` WCAG 2.2 AA PASS, `0` console/asset errors). Local Windows Docker remains `BLOCKED` by host virtualization. Stopped before Stage 04 (`04-rc`). |

## Stage 03 implementation (Space Web Kit SSR theme)

- [`ss14-art/s-s-s-docs` #12](https://github.com/ss14-art/s-s-s-docs/pull/12) (`7a38af5`) publishes Stage 03 design specifications: [TOKEN_MAP.md](TOKEN_MAP.md), [MOTION_MAP.md](MOTION_MAP.md), [SWK_REFERENCE_BOARD.md](SWK_REFERENCE_BOARD.md), and [THEME_OVERRIDES.md](THEME_OVERRIDES.md).
- [#37](https://github.com/ss14-art/s-s-s/pull/37) (`cfc1ada`) adds the isolated deterministic build workspace (`themes/swk-build/` with pure-JS `sass@2.3.0`, `@fontsource/inter@6.0.0`, `@fontsource/jetbrains-mono@6.0.0`), compiled `themes/space-station-social/` CSS/JS/WOFF2/SVG runtime assets, and CI build reproducibility enforcement.
- [#38](https://github.com/ss14-art/s-s-s/pull/38) (`c66c6ed`, CI `51944608283`) adds `modules/sss-theme` (strict allowlist SSR appearance preferences on `View::EVENT_END_BODY`, RU/EN i18n, loopback-dev-only Component Gallery), 6 audited view overrides, instant `/app/yii theme/switch HumHub` rollback check `[8/8]`, child-theme inline SVG asset overrides, chamfer shadow cleanup, and profile header clearance fixes.
- [#39](https://github.com/ss14-art/s-s-s/pull/39) (`86b4b35`, CI `51948708942`) adds the full Stage 03 `scripts/e2e/swk.mjs` (`V01–V08`) Playwright + `@axe-core/playwright@4.14.1` QA suite (`swk-qa` artifact) and resolves all WCAG 2.2 AA contrast, target-size, keyboard tab-order, mobile `44x44` trigger, gallery checkbox, and upstream widget ARIA findings across Dark Navy, Light Navy, and Dark Cyan Sharp themes.

## Stage 02 implementation

- [#10](https://github.com/ss14-art/s-s-s/pull/10) mounts pinned Messenger and checks its schema. [#11](https://github.com/ss14-art/s-s-s/pull/11) removes Mailpit and SMTP from the stack.
- [#12](https://github.com/ss14-art/s-s-s/pull/12) configures pseudonyms, optional community fields, Space visibility, friendships, contact restrictions and session revocation.
- [#13](https://github.com/ss14-art/s-s-s/pull/13) adds manual reporting, review scopes, sanctions, UTC case history and draft rules. Report Content remains disabled because of the [recorded conflicts of interest](PERMISSIONS.md).
- [#14](https://github.com/ss14-art/s-s-s/pull/14) validates PNG and JPEG uploads and rechecks access to attachments. [#15](https://github.com/ss14-art/s-s-s/pull/15) adds mandatory TOTP, recovery and browser-only notifications.
- [#17](https://github.com/ss14-art/s-s-s/pull/17) corrects reaction and session checks. [#18](https://github.com/ss14-art/s-s-s/pull/18) preserves the site secret on repeat installation. [#19](https://github.com/ss14-art/s-s-s/pull/19) limits posting and image upload bursts.
- [#16](https://github.com/ss14-art/s-s-s/pull/16) runs the browser suite and saves eight masked stock UI captures and a sanitized report.
- [#21](https://github.com/ss14-art/s-s-s/pull/21) uses HumHub polling and checks the live unread badge in a browser.
- [#22](https://github.com/ss14-art/s-s-s/pull/22) checks simultaneous requests and comment ownership. [#23](https://github.com/ss14-art/s-s-s/pull/23) checks escalation, recusal and closed cases. [#24](https://github.com/ss14-art/s-s-s/pull/24) checks invitation, expulsion and owner transfer.
- [#25](https://github.com/ss14-art/s-s-s/pull/25) adds bilingual rules captures and Cyrillic search. [#26](https://github.com/ss14-art/s-s-s/pull/26) checks stable pagination and public discovery.
- [#27](https://github.com/ss14-art/s-s-s/pull/27) exercises upload limits and thumbnail revocation. [#28](https://github.com/ss14-art/s-s-s/pull/28) checks web preferences and notification retry handling.
- [#29](https://github.com/ss14-art/s-s-s/pull/29) checks reserved names and access from an older browser session after recovery. [#20](https://github.com/ss14-art/s-s-s/pull/20) aligns the local and QA guides with the stock interface.
- [#30](https://github.com/ss14-art/s-s-s/pull/30) checks warnings, removals and private notices. [#31](https://github.com/ss14-art/s-s-s/pull/31) checks Space notices and membership transitions. [#32](https://github.com/ss14-art/s-s-s/pull/32) syncs the initial Stage 02 handoff and UI inventory.
- [#34](https://github.com/ss14-art/s-s-s/pull/34) adds `Access::notificationEntry()` to block `/notification/entry` redirects (`404` without `Location` slug disclosure) after Space expulsion or block, adds shell/JS syntax checks to static CI, and broadens failure-only error diagnostics.
- [#35](https://github.com/ss14-art/s-s-s/pull/35) fixes `Guard::safeReturnUrl()` to safely normalize same-origin absolute post-login URLs while blocking foreign hosts, scheme/port mismatches, userinfo, and auth loops, and adds live E2E checks for all remaining Stage 02 P0 criteria (EN/RU profile & report validation, People directory game/role filters, empty/oversized posts & comments, parallel likes, paginated search, Space creation permissions/slugs/10-Space cap, 3-party group DM leave revocation, live HTTP `429` DM rate limit, notification entry link revocation, and 5x rapid consecutive membership cycles).

## Gate risks

Stage 03 (`03-swk`) is complete on the custom Space Web Kit SSR theme (`space-station-social`). Keep public deployment closed until Stage 04 (RC hardening: strict CSP, self-deletion, selected-message reporting, appeals/timed sanctions, restore drill, AGPL §13 notice) and Stage 05 release gates pass.

Preserve the factor key separately from the database backup. Verify restoration, retention, emergency operator access and independent appeals before release. [Owner decisions](OWNER_DECISIONS.md) on licensing, branding, policies and hosting remain pending.
