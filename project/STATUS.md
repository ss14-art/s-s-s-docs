# Project status

| Field | State |
| --- | --- |
| Current stage | `04-rc` — Release Candidate `1.0.0-rc.1` hardening, full manual moderation, privacy/SEO/legal drafts, strict CSP, ops packaging, and `R01–R12` drills. Isolated staging/CI only; **NOT publicly launched**. |
| Last updated | 2026-12-26 |
| Candidate baseline | [`ss14-art/s-s-s` @ `0bb6db3`](https://github.com/ss14-art/s-s-s/commit/0bb6db3bad90fdede07e1f4c5c9d3fc1e63b27d2) (Product version `1.0.0-rc.1`, PRs #41–#45) |
| Dependencies | [HumHub CE 1.19.6, Messenger 3.4.8, MariaDB 11.8, Redis 7.4](UPSTREAM_LOCK.md), SWK `999c4591` (adapted SCSS/tokens, zero React), `pragmarx/google2fa v9.1.0`, `npm audit`: `0` vulns, `composer audit`: `0` advisories |
| Account and guest policy | [OD-06 confirmed](OWNER_DECISIONS.md). Public Spaces and explicitly public profiles, mandatory password + TOTP + 8 recovery codes, native browser notifications only (no Email/SMTP/Mailpit). |
| Windows Docker checks | `BLOCKED` by host virtualization. Static checks and deterministic builds run locally; all container, Playwright, axe, restore, and load checks run on Ubuntu 24.04 CI. |
| Linux CI baseline | `PASS` on [Ubuntu 24.04 CI run 51984187642](https://github.com/ss14-art/s-s-s/actions/runs/51984187642) (`e430f9c`, merged as `0bb6db3`). All 3 jobs passed: `repo-hygiene` (`22s`), `docker-smoke-test` (`5m59s`: `E01–E15`, `V01–V08`, 18/18 `axe-core` WCAG 2.2 AA), and `rc-verification` (`4m20s`: `R01–R12`, `19s` encrypted restore RTO, canary rollback, `ci-smoke` load `warm p95 = 277.5ms` / `0%` 5xx, `0` browser console/CSP errors). |
| Gate INIT | `PASS` on the [Stage 01 Linux baseline](handoffs/01-initialization.md). |
| Gate MVP | `PASS` on the [Stage 02 Linux CI baseline](handoffs/02-mvp.md) (`4fe027e`, run `51938340172`). |
| Gate SWK | `PASS` on the [Stage 03 Linux CI baseline](handoffs/03-swk.md) (`86b4b35`, run `51948708942`). |
| Gate RC (`1.0.0-rc.1`) | **`RC_READY` (for verified candidate `0bb6db3`, run `51984187642`)** / **`PUBLIC_LAUNCH_BLOCKED`** pending unresolved [Owner Decisions](OWNER_DECISIONS.md) (`OD-01`–`OD-05`, `OD-07`, `OD-08`) and dedicated staging VPS soak (`staging-full`). See [Stage 04 handoff](handoffs/04-release-candidate.md). Stopped before Stage 05 (`05-release`). |

## Stage 04 implementation (`1.0.0-rc.1` Release Candidate)

- [#41](https://github.com/ss14-art/s-s-s/pull/41) (`e685129`, CI `51954012151`): Full manual moderation (`MOD-RC`, `DM-03`, `MOD-02`), upgrade-safe migration `m261226_000300_expand_rc_moderation`, transactional state machine with `FOR UPDATE` + optimistic version locking, live UTC request-time sanction enforcement (`warn`, reversible `hide`, `remove`, `space_restrict`, `global_mute`, `temp_suspend`, `deactivate`, `revoke`), dedicated `ReviewAppeals` & `ViewAuditLog` permissions, TOTP-verified suspended appeal channel (`/sss-moderation/appeal/index`), durable denied audit logging, and WCAG 2.5.8 `.language-chooser-toggle` target-size fix.
- [#42](https://github.com/ss14-art/s-s-s/pull/42) (`479409e`, CI `51972992994`): Self-scoped TOTP-verified JSON personal data export (`/sss-social/privacy/export`), soft-deletion cleanup of sessions/TOTP/evidence preserving Space ownership transfer, `UrlOembed` SSRF disable, public-only canonical/OG SEO metadata, authenticated HTML `Cache-Control: private, no-store` + `X-Robots-Tag: noindex`, permission-filtered `/robots.txt` & `/sitemap.xml`, and bilingual `1.0.0-rc.1-draft` policy hub (`AGPL-3.0-only` §13 + `CC-BY-SA-4.0` `AftrLite` credits).
- [#43](https://github.com/ss14-art/s-s-s/pull/43) (`660eae6`, CI `51974084585`): Read-only `infra/humhub/web.php` enforcing strict wildcard-free nonce CSP, security headers, web-only Marketplace/API disable, strict `SSS_TRUSTED_HOSTS` validation, `SssMaintenanceGate` (HTTP `503` without redirect loop), on-request suspension expiry at sign-in, and CI `npm audit` + `composer audit` enforcement.
- [#44](https://github.com/ss14-art/s-s-s/pull/44) (`f6e8917`, CI `51975275676`): Digest-pinned `compose.staging.yaml`, `compose.prod.yaml`, `.env.*.example`, `infra/proxy/Caddyfile.prod.example`, `infra/monitoring/alerts.example.yml`, `/sss-diagnostics/probe/health`, sanitized `/app/yii sss-diag/metrics`, `scripts/sss-ops.sh` (encrypted backup/restore/maintenance), deterministic `scripts/build_rc_artifact.py` (manifest, CycloneDX 1.5 SBOM, third-party notices, AGPL source tarball, `SHA256SUMS.txt`), `CHANGELOG.md`, and `SECURITY.md`.
- [#45](https://github.com/ss14-art/s-s-s/pull/45) (`0bb6db3`, CI `51984187642`): Parallel CI job `rc-verification` executing live `R01–R12` drills (`scripts/ci/rc-drill.sh`, `scripts/e2e/rc.mjs`, `scripts/load/rc-load.mjs`), port alignment across Compose files, `SssMaintenanceGate` sort-order priority + PWA service-worker exemptions, and optional `dynamic.php` restore handling.

## Stage 03 implementation (Space Web Kit SSR theme)

- [`ss14-art/s-s-s-docs` #12](https://github.com/ss14-art/s-s-s-docs/pull/12) (`7a38af5`) and [#13](https://github.com/ss14-art/s-s-s-docs/pull/13) (`fada5ee`) publish Stage 03 design specifications and handoff.
- [#37](https://github.com/ss14-art/s-s-s/pull/37) (`cfc1ada`), [#38](https://github.com/ss14-art/s-s-s/pull/38) (`c66c6ed`), [#39](https://github.com/ss14-art/s-s-s/pull/39) (`86b4b35`) deliver the deterministic SWK SSR theme (`space-station-social`), `modules/sss-theme`, 6 audited view overrides, instant `HumHub` rollback, and `V01–V08` + 18/18 `axe-core` WCAG 2.2 AA verification.

## Stage 02 implementation (Core MVP)

- PRs [#10](https://github.com/ss14-art/s-s-s/pull/10)–[#35](https://github.com/ss14-art/s-s-s/pull/35) deliver pinned Messenger, SMTP/Mailpit removal (`OD-06`), community profiles, ACL guards, mandatory TOTP + recovery codes, raster upload re-encoding, initial manual moderation, and full `E01–E15` Playwright verification (`4fe027e`, run `51938340172`).

## Gate Risks & Public Launch Blockers

1. **Public launch is `BLOCKED` until owner decisions are confirmed:** Legal operator, jurisdiction, minimum age/rules finalization, domain/VPS/TLS, offsite backup target/retention, moderation & on-call staff assignments, Redis vs Valkey decision, public AGPL-3.0-only corresponding source URL, and formal launch sign-off ([OWNER_DECISIONS.md](OWNER_DECISIONS.md)).
2. **Full 10k-user / 100k-post staging soak is `BLOCKED` until staging VPS (`OD-07`) is provisioned:** `ci-smoke` passed on Ubuntu 24.04 CI (`277.5ms` warm p95, `0%` 5xx), while `--profile staging-full` awaits dedicated staging hardware ([LOAD_TEST.md](LOAD_TEST.md)).
3. **Separate secret custody mandatory:** Keep `SSS_FACTOR_KEY` and `SSS_BACKUP_PASSPHRASE_FILE` backed up separately from database/volume snapshots ([ops/BACKUP_RESTORE.md](ops/BACKUP_RESTORE.md)).
