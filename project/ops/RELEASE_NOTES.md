# Release Notes — `1.0.0-rc.1` (`RELEASE_NOTES.md`)

> Candidate Version: `1.0.0-rc.1` (Product RC; Core Engine: HumHub CE `v1.19.6`) | Candidate SHA: [`0bb6db3`](https://github.com/ss14-art/s-s-s/commit/0bb6db3bad90fdede07e1f4c5c9d3fc1e63b27d2) | Date: `2026-12-26`

!!! info "Release Candidate Notice — Not Publicly Launched"
    `1.0.0-rc.1` is a **local / staging Release Candidate** verified in isolated Ubuntu 24.04 CI ([run `51984187642`](https://github.com/ss14-art/s-s-s/actions/runs/51984187642)). **Public launch remains blocked** until all pending owner decisions (`OD-01`–`OD-05`, `OD-07`, `OD-08`) and dedicated staging VPS soak testing are completed. No public GitHub release or public tag has been published.

## Highlights in `1.0.0-rc.1`

### 1. Complete Manual Moderation, Appeals & Audit (`PR #41`)
- **Selected-message reporting (`DM-03`):** Explicit per-message **Report message** action in Messenger (`ConversationEntryMenu`), capturing strictly that single message (`<= 1,000` chars) into the global queue with 30-day UTC retention, audited `evidence_read`, and zero access to surrounding messages.
- **Transactional moderation state machine (`MOD-RC`):** `NEW -> IN_REVIEW -> ESCALATED -> RESOLVED -> APPEALED -> RESOLVED` with InnoDB row locking (`FOR UPDATE`) and optimistic version checks preventing concurrent double sanctions (`409 Conflict`).
- **Full sanction lifecycle (`MOD-02`):** `dismiss`, `warn`, reversible post `hide` (restorable on overturned appeal), irreversible `remove`, timed `space_restrict`, timed `global_mute`, timed `temp_suspend`, permanent `deactivate`, and `revoke`, with live UTC request-time expiry and immediate session eviction.
- **Independent appeals & audit separation:** Dedicated `ReviewAppeals` (blocking original deciders from deciding appeals) and `ViewAuditLog` permissions; TOTP-verified suspended-user appeal channel (`/sss-moderation/appeal/index`, no HumHub session opened); durable denied-action audit logging outside rolled-back transactions.

### 2. Privacy Tools, Public SSR SEO & Policy Drafts (`PR #42`)
- **Self-scoped personal data export:** Password + fresh TOTP re-verified JSON download (`/sss-social/privacy/export`, 3/hour limit, `Cache-Control: private, no-store`), strictly excluding other participants' DMs, third-party profiles, reporter IDs, and security secrets.
- **Account self-deletion hardening:** Preserves HumHub Space ownership transfer gate (`/user/account/delete`) and purges sessions, `auth_key`, `sss_factor` secrets/recovery codes, and moderation `evidence_excerpt` upon soft deletion.
- **SSRF & SEO hygiene:** Clears `UrlOembed` server-side link preview providers; adds trusted-`baseUrl` canonical and Open Graph tags strictly on public pages; enforces `X-Robots-Tag: noindex, nofollow` + `Cache-Control: private, no-store` on authenticated HTML and `SSS_NOINDEX=true` staging; adds permission-filtered `/robots.txt` and `/sitemap.xml` (`VISIBILITY_ALL` only).
- **Bilingual policy drafts (`1.0.0-rc.1-draft`):** EN/RU Terms, Privacy, Community Rules, Moderation & Appeals, Independence Charter, Copyright/Takedown, Contact, and Source & Licenses (`AGPL-3.0-only` §13 offer + `CC-BY-SA-4.0` `AftrLite`/`ZeWaka`/`cryals` credits) with explicit `[PENDING OWNER DECISION]` markers.

### 3. Defensive Security Hardening (`PR #43`)
- **Strict wildcard-free nonce CSP:** Read-only `/data/config/web.php` (`infra/humhub/web.php`) enforces `script-src {{ nonce }} 'self'`, `object-src 'none'`, `frame-ancestors 'none'`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, and `Permissions-Policy`.
- **Web Marketplace & proxy hardening:** Disables web Marketplace/API mutations while retaining CLI module enablement; validates `SSS_TRUSTED_HOSTS` against wildcards (`*`, `0.0.0.0/0`, `::/0`).
- **Maintenance mode gate (`SssMaintenanceGate`):** Eliminates redirect loops with `sss-access`, returns `HTTP 503` + `Retry-After: 300`, exempts `/sss-diagnostics/probe/health` and PWA service worker routes, and allows `SuperAdmin` TOTP sign-in.
- **Zero-advisory lockfiles:** `npm audit --audit-level=high` (`0` vulnerabilities) and `composer audit --locked` (`0` advisories) enforced in CI on every PR.

### 4. Production/Staging Operations, Packaging & Verification (`PR #44`, `PR #45`)
- Adds digest-pinned `compose.staging.yaml`, `compose.prod.yaml`, `.env.staging.example`, `.env.prod.example`, `infra/proxy/Caddyfile.prod.example`, and `infra/monitoring/alerts.example.yml`.
- Adds `/sss-diagnostics/probe/health`, sanitized `/app/yii sss-diag/metrics`, `scripts/sss-ops.sh` (encrypted backup/restore/rollback/maintenance), and deterministic `scripts/build_rc_artifact.py` (manifest, CycloneDX 1.5 SBOM, third-party notices, AGPL-3.0-only corresponding source archive, `SHA256SUMS.txt`).
- Live Ubuntu 24.04 CI (`51984187642`) verifies **`R01–R12`**, **`E01–E15`**, **`V01–V08`**, `18/18` `axe-core` WCAG 2.2 AA scans, `19s` encrypted restore RTO, canary rollback, and `ci-smoke` load (`warm p95 = 277.5ms`, `0%` 5xx, zero full-table scans).

## Known Limitations & Owner Launch Blockers

- **Owner decisions required before Stage 05 public launch:** See [OWNER_DECISIONS.md](../OWNER_DECISIONS.md) (`OD-01`–`OD-05`, `OD-07`, `OD-08`).
- **Full `10,000`-user / `100,000`-post soak test (`staging-full`):** `BLOCKED` pending dedicated staging VPS provisioning (`OD-07`); see [LOAD_TEST.md](../LOAD_TEST.md).
- **Local Windows workstation Docker execution:** `BLOCKED` by host virtualization; Linux CI is the verified runtime baseline.
- **No Email / SMTP / Telegram (`OD-06`):** Confirmed product design; account authentication uses mandatory password + TOTP + 8 single-use recovery codes with native browser notifications only.
