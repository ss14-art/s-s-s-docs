# Project Status

| Field | Value |
| --- | --- |
| Current stage | `01-initialization` (ready for Gate INIT review; stopped before Stage 02) |
| Last updated | `2026-12-25` |
| Main repository | `ss14-art/s-s-s` (private) |
| Docs repository | `ss14-art/s-s-s-docs` (public, MkDocs Material + GitHub Pages, optional submodule at `docs/`) |
| Pinned HumHub core | `v1.19.6` (`52e49dbab8b0bffd2c32f33b68967f446381e1ee`) |
| Pinned SWK source | `cryals/space-web-kit` (`999c45910fb98381a19360d04666d2ecb1446fd3`, `MIT`) |
| Local Windows Docker checks | `BLOCKED` (Docker Engine unavailable due to host virtualization restriction; never started per host policy) |
| Linux CI Docker & Module checks | `PASS` (`ubuntu-24.04` GitHub Actions runs `51816860702`, `51817650595`, `51817992870`, `51818475701`) |
| Overall Gate INIT verdict | `BLOCKED` locally on Windows Docker / `PASS` on CI-verified Linux baseline (see [01-initialization handoff](handoffs/01-initialization.md)) |

## Stage 01 Gate INIT Matrix

| Gate Criterion | Local Host Status | Linux CI Status | Evidence |
| --- | --- | --- | --- |
| 1. Workspace inventoried, owner `assets/` preserved, 6 upstream repos & 4 OCI digests pinned | `PASS` | `PASS` | `UPSTREAM_LOCK.md`, `upstream-lock.json`, `scripts/check_repo.py` |
| 2. Clean HumHub `v1.19.6` runtime (health, DB, migrations, Redis cache/queue, cron/worker, Caddy 403, Mailpit SMTP) | `BLOCKED` (no Docker/PHP on host) | `PASS` | `compose.yaml`, `scripts/sss-dev.sh`, CI run `51817650595` (1m 13s) |
| 3. Official modules compatibility (`mail v3.4.8`, `reportcontent v1.3.1`), code map, feature matrix & ACL audit | `PASS` | `PASS` | `HUMHUB_MAP.md`, `FEATURE_MATRIX.md`, `PERMISSIONS.md` |
| 4. SWK build, headless screenshots (0 console errors), token catalog & asset license register | `PASS` | `PASS` | `SWK_INVENTORY.md`, `ASSET_REGISTER.csv`, `artifacts/01/swk/` (10 PNGs) |
| 5. Custom project skills (9 skills + `demolab` plugin submodule) created, discoverable & validated | `PASS` (static + SWK/module checks; live E2E/restore marked `UNVERIFIED`) | `PASS` | `.agents/skills/*/SKILL.md`, `.agents/plugins/demolab`, `scripts/check_repo.py` |
| 6. Reproducible `README.md`, `AGENTS.md`, `ADR-001/002`, `REQUIREMENTS.md`, `THREAT_MODEL.md`, `STATUS.md`, `handoffs/01-initialization.md` | `PASS` | `PASS` | `ss14-art/s-s-s` & `ss14-art/s-s-s-docs` (GitHub Pages live) |
| 7. Zero secrets, zero live credentials in tracked files, zero unlicensed assets, zero HumHub core diff | `PASS` | `PASS` | `scripts/check_repo.py`, `docs-ci.yml` hygiene check |

## Open Risks Entering Stage 02 (`02-mvp`)

1. **High — `humhub/reportcontent` v1.3.1 COI defects (`MOD-01..03`)**: Do not deploy unmodified; build custom `sss-moderation` queue, comment-author escalation, recusal, and audit log.
2. **High — Guest directory disclosure (`ACL-01`)**: With `allowGuestAccess=1`, `/space/spaces` and `/meta-search` currently list `Space::VISIBILITY_REGISTERED_ONLY` Spaces to guests; enforce strict guest `VISIBILITY_ALL` guard in Stage 02.
3. **Medium — Session eviction gaps (`AUTH-01`)**: `admin/user/disable` and password resets leave active `user_http_session` rows; attach `User::EVENT_AFTER_UPDATE` / `Password` revocation listeners in Stage 02.
4. **Medium — Real-name signup bias (`PROFILE-01`)**: Override `InitialData` so `firstname`/`lastname` are optional and display names default to pseudonymous handles.
5. **Medium — Local Windows workstation Docker block**: Developers on this Windows host rely on Linux CI (`ubuntu-24.04`) or a Docker-capable Linux host for live HumHub runs and browser E2E.
6. **Legal / Owner decisions pending**: See [OWNER_DECISIONS.md](OWNER_DECISIONS.md) (`OD-01`–`OD-08`: AGPL public source offer, logo attribution/light-mode variant, operator/rules/age policy, domain/infra/budgets).
