# Stage 04 Handoff — Release Candidate (`1.0.0-rc.1`)

> Date: `2026-12-26` | Stage: `04-rc` (4 of 5) | **STOP HERE — Do NOT deploy production, change DNS, push public tags/releases, or enable public registration.**

## 1. Gate RC Dual Verdict

- **Candidate Engineering Readiness (`1.0.0-rc.1` @ `0bb6db3`):** **`RC_READY`** — All `P0` and technical `P1` engineering deliverables, `R01–R12`, `E01–E15`, `V01–V08`, `18/18` `axe-core` WCAG 2.2 AA scans, `npm audit` (`0`), `composer audit` (`0`), encrypted separate-environment restore (`19s` RTO) + rollback drill, schema upgrade drill, and `ci-smoke` load + `EXPLAIN` query plans passed on [Ubuntu 24.04 CI run `51984187642`](https://github.com/ss14-art/s-s-s/actions/runs/51984187642) with **`0` browser console/CSP errors** and **`0` open P0/P1 defects**.
- **Public Launch Readiness:** **`PUBLIC_LAUNCH_BLOCKED`** — Blocked by unresolved owner governance, legal, infrastructure, staffing, and licensing decisions (`OD-01`–`OD-05`, `OD-07`, `OD-08` in [OWNER_DECISIONS.md](../OWNER_DECISIONS.md)) and by the absence of a dedicated staging VPS to execute the `staging-full` (`10k` users / `100k` posts) soak test ([LOAD_TEST.md](../LOAD_TEST.md)). Local Windows Docker workstation execution remains `BLOCKED` by host virtualization.

## 2. Candidate Provenance, Pinning & Artifact Checksums

| Field | Verified Value |
| --- | --- |
| Product Candidate Version | `1.0.0-rc.1` (local / staging candidate only — **no public Git tag or GitHub Release created**) |
| Application Repository SHA | `0bb6db3bad90fdede07e1f4c5c9d3fc1e63b27d2` (`ss14-art/s-s-s` `main`, PRs [#41](https://github.com/ss14-art/s-s-s/pull/41)–[#45](https://github.com/ss14-art/s-s-s/pull/45)) |
| Core Engine | `humhub/humhub:1.19.6@sha256:c73f024bfa5841d018a29fb50caf3ee60c1da74fbaf32e21159ea8165e3af8a4` (`52e49dba`, zero core edits) |
| Messenger Module | `humhub/mail` `v3.4.8` (`8d38a0f5968852f48c4c562615e95b34fef5f04a`) |
| Backing Services | `mariadb:11.8@sha256:2b25eed044d8a905fc485627cd479a424b44561ae5f5a39b63cc3e89edbb20d8`, `redis:7.4-alpine@sha256:7f7d30b7fdd09467bac58198a1f166dd69789d348d4fe859cccb20e0cf287fbe` |
| Design System Source | `cryals/space-web-kit` @ `999c45910fb98381a19360d04666d2ecb1446fd3` (`MIT`) |
| Compiled Theme Asset Hashes | `sss-swk.min.css`: `c281b3d980cb6f9efd31efc64cf8f35501ce95ad21fed47f9a92c0fdf21b308d` \| `sss-ui.js`: `949198667a1da07b50a592646c3cd9b60cbf5e44cc08f9f0dfed51945002ffff` |
| Custom Migrations Included | `m261225_000100_create_sss_moderation`, `m261225_000200_create_sss_factor`, `m261226_000300_expand_rc_moderation` |
| Lockfile Audit Scans | `npm audit --prefix themes/swk-build --audit-level=high` (`0` vulns) \| `composer audit --working-dir=modules/sss-access --locked` (`0` advisories) |
| Linux CI Verification Run | [`51984187642`](https://github.com/ss14-art/s-s-s/actions/runs/51984187642) (`repo-hygiene`: `PASS` 22s, `docker-smoke-test`: `PASS` 5m59s, `rc-verification`: `PASS` 4m20s) |
| Local `0bb6db3` Bundle `SHA256SUMS.txt` | `manifest.json`: `f918656951c30c91fd1e705de218e3dc9318a1af5b0112109c9ee5e8dca53332` \| `sbom.cdx.json`: `d0794b6096abef812729015b9e5c42c26e8e9e84e1c95ee34479524eff489c40` \| `THIRD_PARTY_NOTICES.txt`: `3eb4635c7609af77973fafd4b8512c22cd1f3eec0e738eb82881240eb0b795c9` \| `sss-1.0.0-rc.1-source.tar.gz`: `046af41caf6987bb65af5ac31828f9959b786234f3f496d7c5bd251c84223b1e` |

Rebuild the local candidate bundle at any time from clean `0bb6db3`:

```bash
python3 scripts/build_rc_artifact.py --version 1.0.0-rc.1 --out dist/1.0.0-rc.1
(cd dist/1.0.0-rc.1 && sha256sum -c SHA256SUMS.txt)
```

## 3. Complete Verification Matrix (`R01–R12`, `E01–E15`, `V01–V08`)

All checks below ran live on Ubuntu 24.04 GitHub Actions CI ([run `51984187642`](https://github.com/ss14-art/s-s-s/actions/runs/51984187642), `rc-evidence` + `swk-qa` artifacts):

| Check | Status | Measured Evidence (`51984187642`) |
| --- | --- | --- |
| **`R01`** Clean staging install from `compose.staging.yaml` | `PASS` | Fresh DB/Redis/HumHub bootstrap without unknown manual steps; `/sss-diagnostics/probe/health` -> `{"status":"ok"}`, `sss-diag/health`, `integrity/run` PASS. |
| **`R02`** Schema upgrade drill from Stage 02 data | `PASS` | Rolled back `m261226_000300_expand_rc_moderation`, inserted legacy Stage 02 `sss_mod_case`, restarted `humhub` -> automatic `humhub-startup.sh` migration backfilled `status=RESOLVED`, `version=1`, `duplicate_count=1`, `No new migrations found`, `integrity/run` PASS. |
| **`R03`** Encrypted backup -> separate clean restore + rollback drill | `PASS` | `AES-256-CBC` PBKDF2 (`200k` iters, `factor_key_included: false`) -> `SHA256SUMS.txt` verified -> restored into independent `sss-restore-drill` stack on port `8082` in **`19s` measured RTO**; verified Spaces, stream post, decoded PNG attachments, TOTP factors, cases/sanctions/audit; canary rollback drill restored pre-canary state cleanly (`canary_left = 0`). |
| **`R04`** Privacy, SSR SEO, robots/sitemap & OEmbed SSRF disable | `PASS` (`282ms`) | `oembedProvidersCount === 0`; guest OG + canonical present; auth HTML `Cache-Control: private, no-store` + `X-Robots-Tag: noindex`; `/robots.txt` disallows sensitive routes; `/sitemap.xml` includes only `VISIBILITY_ALL` surfaces; `/sss-moderation/rules/licenses` renders `AGPL-3.0-only` §13 + `CC-BY-SA-4.0` `AftrLite` credits. |
| **`R05`** Full manual moderation, `DM-03`, timed sanctions, appeals & audit | `PASS` (`6971ms`) | `DM-03` button injected, 30d excerpt stored `global_only=1`, Space mod `403`, GlobalMod read + denied read audited; `NEW -> claim -> hide -> appeal -> original decider 403 -> independent overturn -> post restored`; `global_mute` `403` write + live UTC expiry without cron; `space_restrict` `403` in Space B; `temp_suspend` session eviction + TOTP appeal channel without session + overturn reactivation; `ViewAuditLog` separation + sanitized JSON export. |
| **`R06`** Duplicate report dedup & concurrent claim/decide race | `PASS` (`535ms`) | Repeat report linked via `sss_mod_report_link` (`duplicate_count = 2`); concurrent `GlobalMod` vs `SuperAdmin` `claim` (`version=1`) produced exactly 1 winner + 1 `HTTP 409 Conflict`; loser `decide` rejected (`409`). |
| **`R07`** Self-scoped export, Space ownership transfer & soft-deletion | `PASS` (`2675ms`) | Bad export credentials rejected; valid password + fresh TOTP exported `Cache-Control: private, no-store` JSON strictly excluding Bob's DM messages & secrets; `/user/account/delete` blocked while owning `QA Deleter Owned Space`; transferred ownership to Bob; soft-deletion purged sessions, `sss_factor`, and `evidence_excerpt`. |
| **`R08`** Defensive security review (CSP, headers, cookies, Marketplace, CSRF, XSS, IDOR) | `PASS` (`1435ms`) | Strict wildcard-free nonce CSP, `X-Frame-Options: DENY`, `nosniff`, `Permissions-Policy`, `PHPSESSID` `HttpOnly`+`SameSite=Lax`, web Marketplace blocked, missing CSRF `400`, arbitrary duration `9999d` `400`, XSS probe HTML-escaped (`__sssXss=false`), third-party IDOR appeal `403`. |
| **`R09`** Synthetic load test & `EXPLAIN` query plans | `PASS` (`ci-smoke`) / `BLOCKED` (`staging-full`) | `ci-smoke` (Ubuntu 24.04 2 vCPU / 7.9 GiB, `200` users + `150` posts): cold p95 **`263.5ms`**, warm `120/120` OK (`0%` 5xx), p50 **`177.7ms`**, p95 **`277.5ms`** (`<= 800ms`), p99 **`307.9ms`**, **`62.2 RPS`**, `sss_queue_waiting = 0`, all 4 `EXPLAIN` plans indexed (`range`/`ref`). Full `10k`/`100k` soak `BLOCKED` pending VPS (`OD-07`). |
| **`R10`** Maintenance mode, EN/RU, mobile, keyboard, reduced-motion | `PASS` (`14251ms`) | `maintenance on`: HTML redirects `302 -> /sss-access/auth/index` (`HTTP 503`, zero loop), API gets `403`, `/sss-diagnostics/probe/health` stays `200`, PWA service worker exempt, `SuperAdmin` TOTP sign-in succeeds, `maintenance off` restores `200`; `0` console errors. Paired with `V01–V05` EN/RU, mobile `320–1920px`, keyboard, reduced-motion, and `18/18` `axe-core` PASS. |
| **`R11`** Staging hygiene (no fixtures, gallery `404`, no open DB/Redis) | `PASS` | `compose.staging.yaml`: `/sss-theme/gallery/index` `404`, `/uploads/file/*` `403`, `robots.txt` `Disallow: /`, `X-Robots-Tag: noindex`, zero DB/Redis host ports, `/data/modules-custom/sss-fixtures` absent. |
| **`R12`** Deterministic RC bundle, SBOM, notices & AGPL archive | `PASS` | `manifest.json`, CycloneDX 1.5 `sbom.cdx.json`, `THIRD_PARTY_NOTICES.txt`, `sss-1.0.0-rc.1-source.tar.gz`, `SHA256SUMS.txt` verified via `sha256sum -c`. |
| **`E01–E15` & `V01–V08`** Full Stage 02 + Stage 03 regression | `PASS` | Full social/ACL/TOTP/DM/restart persistence (`E01–E15`) + SWK visual/responsive/keyboard/motion/rollback/perf + `18/18` `axe-core` WCAG 2.2 AA (`0` violations) verified on identical head in parallel job `docker-smoke-test`. |
| **Local Windows Docker workstation** | `BLOCKED` | Host virtualization unavailable (per global workstation constraint); all live Docker runs executed on Ubuntu 24.04 CI. |

## 4. Published Stage 04 Engineering & Operations Documentation

- Scope & Freeze List: [RELEASE_SCOPE.md](../RELEASE_SCOPE.md)
- Defensive Security Review: [SECURITY_REVIEW.md](../SECURITY_REVIEW.md)
- Load Test & Query-Plan Report: [LOAD_TEST.md](../LOAD_TEST.md)
- Updated Permissions & Threat Model: [PERMISSIONS.md](../PERMISSIONS.md), [THREAT_MODEL.md](../THREAT_MODEL.md)
- Owner Decisions & Launch Blockers: [OWNER_DECISIONS.md](../OWNER_DECISIONS.md)
- Operational Runbooks: [INSTALL.md](../ops/INSTALL.md), [UPGRADE.md](../ops/UPGRADE.md), [BACKUP_RESTORE.md](../ops/BACKUP_RESTORE.md), [ROLLBACK.md](../ops/ROLLBACK.md), [OPERATIONS.md](../ops/OPERATIONS.md), [MODERATOR_GUIDE.md](../ops/MODERATOR_GUIDE.md), [RELEASE_NOTES.md](../ops/RELEASE_NOTES.md)
- Root Repo Release Files: `CHANGELOG.md`, `SECURITY.md`, `compose.staging.yaml`, `compose.prod.yaml`, `.env.staging.example`, `.env.prod.example`, `infra/proxy/Caddyfile.prod.example`, `infra/monitoring/alerts.example.yml`.

## 5. Residual P2 Items (Deferred, Non-Blocking for RC)

1. **`P2-01`:** Full `staging-full` (`10k` users / `100k` posts / `100` concurrent sessions) soak awaits dedicated staging VPS (`OD-07`).
2. **`P2-02`:** Windows workstation Docker tests remain `BLOCKED` by host virtualization.
3. **`P2-03`:** Cumulative image attachment count quota across multiple post edits (per-request & per-minute burst caps are enforced).
4. **`P2-04`:** Optional dedicated dark-ink light-mode brand SVG derivative (`OD-03`; dark Navy brand plate maintains `> 15:1` WCAG AAA contrast in light mode).

## 6. Step-by-Step Stage 05 (`05-release`) Launch Plan (After Owner Sign-Off)

1. **Resolve all `PENDING_OWNER` decisions** in [OWNER_DECISIONS.md](../OWNER_DECISIONS.md) (`OD-01`–`OD-05`, `OD-07`, `OD-08`), replace every `[PENDING OWNER DECISION]` placeholder in `modules/sss-moderation/views/rules/` and `SECURITY.md`, and merge via PR + green CI.
2. **Provision dedicated staging & production Linux VPS hosts (`OD-07`)** with firewalling (`80`/`443` only), TLS proxy (`infra/proxy/Caddyfile.prod.example`), exact `SSS_TRUSTED_HOSTS`, separate `SSS_FACTOR_KEY` & `SSS_BACKUP_PASSPHRASE_FILE` custody, and automated daily off-host encrypted backups.
3. **Run `staging-full` soak & staging restore drill on real VPS:** Execute `node scripts/load/rc-load.mjs --profile staging-full` and `scripts/sss-ops.sh backup` / `restore` on the staging VPS; confirm latency, memory, disk, and RTO budgets hold under target scale.
4. **Publish AGPL-3.0-only Corresponding Source (`OD-01`):** Make the public corresponding-source repository / release archive live and confirm `/sss-moderation/rules/licenses` points to the verified live URL.
5. **Assign human staff roles (`OD-05`):** Enroll `Superadmin`, `Global Moderator`, `Independent Appeal Reviewer`, and `Audit Viewer` accounts with mandatory TOTP and offline recovery codes; verify Prometheus scrape & alert delivery (`infra/monitoring/alerts.example.yml`).
6. **Cut `1.0.0` release & open production (explicit owner Go/No-Go):** Tag `1.0.0` only after written owner approval, deploy `compose.prod.yaml` with `SSS_NOINDEX=false`, verify live TLS, HSTS, `Secure` cookies, health probe, and smoke checks, then open public registration under active monitoring.
