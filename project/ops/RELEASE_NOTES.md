# Release Notes: `1.0.0-rc.2` (`RELEASE_NOTES.md`)

Candidate version `1.0.0-rc.2` (Core Engine: HumHub CE `v1.19.6`). Candidate SHA: [`4d60e53`](https://github.com/ss14-art/s-s-s/commit/4d60e53c2964adadc1a7f05a5b93eeb72acff959) (changelog `eb42ce9`). Verified `2026-12-26` on Ubuntu 24.04 CI ([`52000402172`](https://github.com/ss14-art/s-s-s/actions/runs/52000402172) and [`52000402239`](https://github.com/ss14-art/s-s-s/actions/runs/52000402239)).

Status: **`READY_FOR_OWNER_DEPLOYMENT`** / **`PUBLIC_LAUNCH_BLOCKED`**. No public Git tag, GitHub Release, GHCR image, or production deployment has been published.

## Added in `1.0.0-rc.2` (Since `1.0.0-rc.1`)

### 1. Moldova Legal Hub, Rules Taxonomy & Governance (`PR #49`)
- Auto-discovered standalone English Markdown legal documents in `modules/sss-moderation/legal/*.md` (`rules`, `moderator-code`, `terms`, `privacy`, `copyright`, `cookies`, `contact`, `licenses`) routed at clean canonical paths (`/rules`, `/terms`, `/privacy`, `/cookies`, `/copyright`, `/moderator-code`, `/contact`, `/licenses`) alongside legacy `/sss-moderation/rules/*` routes.
- Aligned with Republic of Moldova Law No. 195/2024 (in force `23 August 2026`), Law No. 284/2004, and Law No. 230/2022, preserving explicit `[PENDING OWNER DECISION]` markers until legal counsel sign-off.
- Migration `m261226_000400_legal_governance.php`: `CR-01`–`CR-08` rule taxonomy, `child_safety` auto-escalation to `global_only`, `legal_hold` preservation flag, 3 unbundled signup checkboxes + `SSS_MIN_AGE` (default `16`) + re-acceptance gate, optional OFF-by-default consent, Law No. 195/2024 DSR intake (`+1` month due date) and export schema `1.1`, copyright/illegal notice intake, and CLI commands `sss-mod/retention` and `sss-mod/publish-policy`.
- Global footer displaying `made in 🇲🇩 for 💕!`, legal links, and `AGPL-3.0-only` / `CC-BY-SA-4.0` notices.

### 2. Dynamic Social Open Graph Preview Cards (`PR #50`)
- Server-rendered `1200×630` PNG Open Graph cards at `GET /og/<type>/<id>.png` (`OgCardRenderer.php`) built on Space Web Kit `nanotrasen` tokens (`#13151d`/`#1a1d27`/`#3a4259`/`#4b5076`) and bundled official `rsms/inter` v4.1 static TTFs (`SIL-OFL-1.1`, full Latin + Cyrillic).
- Strict guest-only ACL enforcement (`404` on non-public Spaces, profiles, and posts for both guests and authenticated members; verified by 6 positive + 16 negative checks in `modules/sss-social/tests/og.php`).
- Deduplicated `og:*` and `twitter:card="summary_large_image"` meta tags aligned with HumHub `ViewMeta` keys.

### 3. SWK Favicons, Footer Brand Nameplate & Typography Cleanup (`PR #51`)
- Pure SWK chamfered favicon set (`favicon.svg`, `favicon-512.png`, `/favicon.ico`) wired into HumHub `components.img.definitions.icon.defaultFile` (Apple Touch Icons, PNG icons, PWA manifest).
- Horizontal `logo-long.svg` nameplate in the global footer and sentence-case `Inter` cleanup across navigation, guest hero, popover, and drawer headers (21/21 `axe-core` WCAG 2.2 AA pass).

### 4. Immutable Production Docker Image & Valkey Override (`PR #52`)
- Multi-stage root `Dockerfile` (`composer:2.11.4` + `humhub/humhub:1.19.6`) baking all SSS modules, compiled SWK assets, Composer dependencies, and configs into `/opt/sss/` without `sss-fixtures`.
- `infra/docker/sss-entrypoint.sh` syncing bundled modules/themes/configs into runtime `/data` before delegating to upstream `docker-entrypoint.sh`.
- Zero-host-mount `compose.prod.yaml`, optional OSI-licensed `compose.valkey.override.yaml` (`valkey/valkey:8.0-alpine`, `BSD-3-Clause`), updated `scripts/build_rc_artifact.py`, and `.github/workflows/docker-image.yml` (manual-only GHCR publish).

### 5. Licensing, README & Automated Changelog (`PR #47`, `PR #48`)
- Root `GNU AGPL-3.0-only` `LICENSE` for code, `CC-BY-SA-4.0` attribution for brand media, bilingual `README.md` / `README_RU.md`, removed legacy `artifacts/`, and automated `CHANGELOG.md` workflow on `main`.

## Inherited `1.0.0-rc.1` Capabilities

- Complete manual moderation state machine, selected-message DM reporting (`DM-03`), timed sanctions, independent appeals, TOTP suspended appeal channel, and separated audit logs.
- Mandatory username + password + TOTP + 8 recovery codes, native browser notifications only (`OD-06`, no Email/SMTP), TOTP-verified self-scoped JSON export, and soft-deletion cleanup.
- Strict wildcard-free nonce CSP, web Marketplace lock, `SssMaintenanceGate` (`HTTP 503`), encrypted backup/restore (`19s` CI RTO), and `ci-smoke` load validation.

## Known Limitations & Roadmap (`1.1+`, Deferred)

- Public launch remains `BLOCKED` pending [OWNER_ACTIONS.md](../OWNER_ACTIONS.md) and staging VPS soak (`--profile staging-full`).
- Deferred to `1.1+` (requires separate approval): Telegram notification forwarding, extended reactions, media polish, project directory, custom MySQL/search stemming (`SEARCH-03`), verified game account linking (`PROFILE-03`), and external API/mobile apps.
