# Release Scope & Freeze List (`1.0.0-rc.1`)

> Updated: `2026-12-26` | Candidate SHA: [`0bb6db3`](https://github.com/ss14-art/s-s-s/commit/0bb6db3bad90fdede07e1f4c5c9d3fc1e63b27d2) | Verification CI Run: [`51984187642`](https://github.com/ss14-art/s-s-s/actions/runs/51984187642)

This document freezes the engineering scope for **Space Station Social (SSS) `1.0.0-rc.1`** (product release candidate version, distinct from upstream HumHub CE `v1.19.6`). No new P2 features may enter the `1.0.0` release line without a separate owner decision and ADR.

## 1. Defect Severity & Release Gate Policy

| Class | Meaning | Release Policy | Current Open Count (`1.0.0-rc.1`) |
| --- | --- | --- | --- |
| **P0 / Blocker** | Data leak, account takeover, RCE, data loss, broken install/restore/rollback, non-functioning moderation | Immediate fix mandatory; blocks RC and launch | **0** |
| **P1 / Major** | Broken primary user journey, sanction bypass, serious accessibility/privacy defect, severe performance degradation | Must be fixed before release | **0** |
| **P2 / Minor** | Localized non-critical UX/polish gap or future scale optimization | May be deferred with documented risk acceptance | **4** (documented below; non-blocking for technical RC) |

## 2. Frozen Requirements Coverage (`1.0.0-rc.1`)

| ID | Requirement | Priority | Target | Implementation | Acceptance Summary | Verification Evidence | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `AUTH-01` | Guest entry & public surfaces | P0 | `02-mvp` | Core, `sss-access`, `sss-social` | Guests read landing, public Spaces, public profiles; writes denied; local-only post-login redirects | `E01`, `E02`, `E06`, `E08`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `AUTH-02` | Mandatory TOTP enrollment (`OD-06`) | P0 | `02-mvp` | Core, `sss-access` | Username + password + TOTP without email/real name/game ID; 8 single-use recovery codes; Redis rate limits | `E01`, `E02`, `factor.php`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `AUTH-03` | Session revocation & recovery | P0 | `02-mvp` | Core, `sss-access`, `sss-social` | Recovery via TOTP + recovery code; device replacement rotates codes & kills active sessions | `E01`, `E02`, `E13`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `PROFILE-01` | Identity & voluntary community fields | P0 | `02-mvp` | `ProfileField`, `sss-social` | Pseudonyms, optional games/roles/projects; HTML escaped; private fields excluded from public views/filters | `E03`, `E14`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `PROFILE-02` | Ownership & registered-only default | P0 | `02-mvp` | Core, `sss-social` | Only owners/authorized staff edit; defaults to registered-only; respects live container ACL | `E03`, `E06`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `GRAPH-01` | Friends & follows | P0 | `02-mvp` | Core, `sss-social` | Distinct follows vs mutual friend requests; rejects self-links; handles duplicate/concurrent requests | `E04`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `GRAPH-02` | Bilateral account blocks | P0 | `02-mvp` | Core, `sss-social` | Stops new contact both ways; unblocking does not restore friendship; does not pretend to hide public pages from guests | `E04`, `E06`, `E09`, `E10`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `FEED-01` | Profile & Space posts | P0 | `02-mvp` | Core, `sss-social`, `sss-media` | Native editor CRUD, length/rate limits, raster validation, foreign edit rejection | `E05`, `E14`, `limits.php`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `FEED-02` | Comments & likes | P0 | `02-mvp` | Core, `sss-social` | CRUD, counters, parallel like race check, denied interaction on deleted/private targets | `E05`, `E10`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `FEED-03` | Personal & public streams | P0 | `02-mvp` | Core | Visibility filters, chronological ordering, bounded pagination without repeats/omissions | `E06`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `FEED-04` | Permalinks & safe previews | P0 | `02-mvp` / `04-rc` | Core, `sss-social` | Honor live object/container ACL; `UrlOembed` disabled (zero SSRF); zero private metadata leak | `E05–E08`, `R04`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `SPACE-01` | Community creation | P0 | `02-mvp` | Core, `sss-social` | Permission-gated creation, unique slug, 10-Space creator cap, game-agnostic metadata | `E07`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `SPACE-02` | Discoverability & private content | P0 | `02-mvp` | Core, `sss-social` | Separates Space visibility, join policy, post visibility across lists, search, files, counts, notifications | `E06–E08`, `E10`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `SPACE-03` | Membership & ownership transfer | P0 | `02-mvp` / `04-rc` | Core | Invites, applications, leave, expulsion, rapid cycles, ownership transfer prior to account deletion | `E07`, `R07`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `SPACE-04` | Scoped Space roles | P0 | `02-mvp` / `04-rc` | Core, `sss-moderation` | Local authority strictly bounded to Space; game roles grant zero authority | `E05`, `E07`, `E11`, `E12`, `R05`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `SEARCH-01` | Permission-aware search | P0 | `02-mvp` | Core `MysqlDriver`, `sss-social` | Live visibility filtering, Latin/Cyrillic queries, pagination, empty results, instant revocation | `E08`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `SEARCH-02` | Neutral directories | P0 | `02-mvp` | Core, `sss-social` | Public filters only; zero email/PII leaks; no game-server bias | `E03`, `E06`, `E08`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `DM-01` | Messenger conversations | P0 | `02-mvp` | `humhub/mail`, `sss-social` | Pairwise friendship gate, 2-party & 3-party DMs, rate limit (`429`), explicit non-E2EE disclosure | `E09`, `E10`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `DM-02` | Thread & attachment privacy | P0 | `02-mvp` | `humhub/mail`, `sss-media` | Strict participant-only reads across direct URLs, staff, leavers, blocks, disabled accounts | `E09`, `E13`, `E14`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `DM-03` | Selected-message reporting | P1 | `04-rc` | `sss-moderation` (`ConversationEntryMenu`) | Single-message explicit report (`<= 1000` chars), `global_only = 1`, 30-day UTC retention, audited read, zero conversation exposure | `R05`, `review.php`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `MEDIA-01` | Raster validation & private downloads | P0 | `02-mvp` | Core, `sss-media`, Caddy | PNG/JPEG GD re-encode, EXIF strip, 8 MiB / 4096 px / 12 MP caps, Caddy `403 /uploads/file/*`, permission recheck | `raster.php`, `E05–E07`, `E09`, `E14`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `NOTIF-01` | Native browser notifications (`OD-06`) | P0 | `02-mvp` | Core `WebTarget`, `mail`, `sss-moderation` | Live unread badge, entry link `404` on access revocation, zero mail/SMTP/Telegram delivery | `E07`, `E09–E11`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `REPORT-01` | Unified target reporting & dedup | P0 | `02-mvp` / `04-rc` | `sss-moderation` | Posts, comments, profiles, Spaces, single DM; duplicate linking (`sss_mod_report_link`); reporter identity private | `E11`, `E12`, `R05`, `R06`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `MOD-01` | Scoped human review & COI recusal | P0 | `02-mvp` / `04-rc` | `sss-moderation` | Scoped queues, self-recusal, staff escalation, separate permissions, optimistic-lock `claim`/`decide` | `E11–E13`, `R05`, `R06`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `MOD-02` | Timed sanctions, appeals & audit separation | P1 | `04-rc` | `sss-moderation` | `warn`, reversible `hide`, `remove`, `space_restrict`, `global_mute`, `temp_suspend`, `deactivate`; live UTC expiry; independent `ReviewAppeals` + TOTP suspended appeal form; `ViewAuditLog` + sanitized export | `R05`, `R06`, `review.php`, `51984187642` | Engineering / Owner (`OD-04`, `OD-05`) | `VERIFIED_TECH_PENDING_OWNER` |
| `PRIV-01` | Privacy defaults, self-export/delete, SEO, legal drafts & AGPL §13 | P0/P1 | `02-mvp` / `04-rc` | `sss-social`, `sss-moderation` | TOTP-verified self-scoped JSON export; ownership transfer gate + soft-delete factor/evidence cleanup; public-only OG/canonical/sitemap; bilingual legal policy drafts (`1.0.0-rc.1-draft`); AGPL-3.0-only §13 + `CC-BY-SA-4.0` `AftrLite` footer | `R04`, `R07`, `51984187642` | Engineering / Owner (`OD-01`, `OD-03`, `OD-04`, `OD-05`) | `VERIFIED_TECH_PENDING_OWNER` |
| `SEC-01` | Strict nonce CSP, headers, proxy trust, Marketplace lock, maintenance | P0/P1 | `02-mvp` / `04-rc` | `infra/humhub/web.php`, `sss-access`, `sss-social` | Wildcard-free nonce CSP; `X-Frame-Options: DENY`, `nosniff`, `Permissions-Policy`; validated `SSS_TRUSTED_HOSTS`; web Marketplace disabled; clean HTTP 503 maintenance gate; `0` npm/composer audit advisories | `R08`, `R10`, `R11`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `I18N-01` | Bilingual EN + RU UI | P0 | `02-mvp` / `03-swk` / `04-rc` | Core, all custom modules | All custom navigation, forms, policies, moderation labels routed via `Yii::t` catalogs | `E03`, `E12`, `V01`, `V04`, `R10`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `UI-01` | Space Web Kit (SWK) SSR theme | P0 | `03-swk` | `themes/space-station-social`, `modules/sss-theme` | 4 palettes x 2 geometries, deterministic build, zero FOUC, zero React, 18/18 `axe-core` WCAG 2.2 AA PASS, 106/106 responsive checks (`0px` overflow), instant `HumHub` rollback | `V01–V08`, `51984187642` | Engineering / Owner (`OD-02`, `OD-03`) | `VERIFIED_IN_CI` |
| `OPS-01` | Pinned local Compose stack | P0 | `01-init` / `02-mvp` | `compose.yaml`, `scripts/sss-dev.sh` | Digest-pinned HumHub `1.19.6`, MariaDB `11.8`, Redis `7.4`; loopback HTTP only; zero SMTP/Mailpit | `51984187642` (Windows local Docker `BLOCKED`) | Engineering | `VERIFIED_IN_CI` |
| `OPS-02` | Diagnostics, health probe & sanitized metrics | P0/P1 | `01-init` / `04-rc` | `modules/sss-diagnostics` | `/sss-diagnostics/probe/health` (`{"status":"ok"}`) + `/app/yii sss-diag/metrics` (Prometheus/JSON, zero PII/DM/tokens) | `R01`, `R09`, `R10`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `OPS-03` | Staging/prod packaging, encrypted backup/restore, rollback, RC bundle | P1 | `04-rc` / `05-release` | `compose.{staging,prod}.yaml`, `infra/`, `scripts/sss-ops.sh`, `scripts/build_rc_artifact.py` | Clean staging install (`R01`/`R11`), upgrade drill (`R02`), AES-256-CBC encrypted backup -> separate-stack restore (`19s` RTO) + rollback drill (`R03`), deterministic `1.0.0-rc.1` bundle + CycloneDX 1.5 SBOM + AGPL source archive (`R12`) | `R01–R03`, `R11`, `R12`, `51984187642` | Engineering / Owner (`OD-07`, `OD-08`) | `VERIFIED_TECH_PENDING_OWNER` |
| `OPS-05` | Isolated dev fixtures & restart persistence | P0 | `02-mvp` | `modules/sss-fixtures` | Excluded from `compose.staging.yaml` and `compose.prod.yaml`; verified persistence across container restart | `E15`, `R11`, `51984187642` | Engineering | `VERIFIED_IN_CI` |
| `OPS-04` | Federation (ActivityPub), Kubernetes, native mobile apps | P2 | Deferred | Out of scope | Excluded from `1.0` modular monolith | N/A | Owner | `DEFERRED` |
| `PROFILE-03` | Verified game account linking (OAuth / server challenge) | P2 | Deferred | Out of scope | Requires owner approval & ADR | N/A | Owner | `DEFERRED` |
| `FEED-05` | Complex emoji reactions, stories, ML ranking feed | P2 | Deferred | Out of scope | Excluded from `1.0` | N/A | Owner | `DEFERRED` |
| `SEARCH-03` | Custom Cyrillic stemming / 2-char SS13/SS14 acronym search driver | P2 | Deferred | Out of scope | Evaluate post-launch if `MysqlDriver` relevance requires tuning | N/A | Owner | `DEFERRED` |
| `MEDIA-02` | Self-hosted video transcoding/streaming | P2 | Deferred | Out of scope | Excluded from `1.0` | N/A | Owner | `DEFERRED` |

## 3. Upstream & Dependency Verification Summary

Checked against official releases and CI lockfile scanners on `2026-12-26`:
- **HumHub CE `v1.19.6`** (`52e49dba`, `sha256:c73f024bfa5841d018a29fb50caf3ee60c1da74fbaf32e21159ea8165e3af8a4`): Latest stable `1.19.x` patch release (`2026-12-17`); includes all documented 1.19 security advisories (`UPSTREAM_LOCK.md`). Zero upstream core files edited.
- **HumHub Messenger (`humhub/mail`) `v3.4.8`** (`8d38a0f5`, `2026-12-17`): Latest stable release for HumHub `1.19`; `GHSA-hx69-px7q-rf37` patched upstream.
- **Web Marketplace Mutation Lock:** `infra/humhub/web.php` disables `modules.marketplace.enabled` and `params.humhub.apiEnabled` for web requests so production/staging modules cannot be modified via browser clicks outside version control, while CLI `/app/yii module/enable` remains functional.
- **Dependency Audits (CI `repo-hygiene`, zero suppressions):**
  - `npm audit --prefix themes/swk-build --audit-level=high`: **`0` vulnerabilities** (`sass@2.3.0`, `@fontsource/inter@6.0.0`, `@fontsource/jetbrains-mono@6.0.0`).
  - `composer audit --working-dir=modules/sss-access --locked`: **`0` advisories** (`pragmarx/google2fa@v9.1.0`, `paragonie/constant_time_encoding@v3.1.5`).

## 4. Known Residual P2 Items (Accepted for RC, Non-Blocking)

1. **`P2-01` — Full 10k-user / 100k-post / 100-session soak test:** Verified on CI `ci-smoke` profile (`200` users / `150` posts / `12` workers, warm p95 `277.5ms`); full `staging-full` soak is `BLOCKED` until dedicated staging VPS hardware (`OD-07`) is provisioned ([LOAD_TEST.md](LOAD_TEST.md)).
2. **`P2-02` — Local Windows Docker workstation checks:** `BLOCKED` by host virtualization limitation; all live Docker/Playwright/axe/restore/load runs are verified on Ubuntu 24.04 GitHub Actions CI.
3. **`P2-03` — Cumulative image attachment count across edits:** `sss-media` enforces per-request upload/reference caps (4 images, 8 MiB, 4096 px, 12 MP) and per-minute account burst limits (24 validations/min); cross-edit total attachment quotas remain a future enhancement.
4. **`P2-04` — Light-mode SVG brand emblem variant:** Untouched `CC-BY-SA-4.0` SVG wordmark uses the dark Navy brand plate (`--sss-brand-plate-bg`, `> 15:1` contrast) pending owner decision `OD-03` on whether to commission a dedicated dark-ink SVG derivative.
