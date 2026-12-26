# Stage 05 Handoff: Release Packaging & Pre-Release Governance (`1.0.0-rc.2`)

Updated `2026-12-26`. Stage `05-release` stops at **`READY_FOR_OWNER_DEPLOYMENT`** (`PUBLIC_LAUNCH_BLOCKED`). No production server was touched, no DNS changed, no GHCR image pushed, and no public `1.0.0` tag created.

## 1. Completed Deliverables (`ss14-art/s-s-s`)

- **PR [#49](https://github.com/ss14-art/s-s-s/pull/49) (`1d3c489`, CI `51994785895` PASS):** Auto-discovered English Markdown legal hub (`modules/sss-moderation/legal/*.md`, 8 documents aligned with Republic of Moldova Law No. 195/2024, Law No. 284/2004, Law No. 230/2022), `m261226_000400_legal_governance`, `CR-01`–`CR-08` taxonomy with `child_safety` auto-escalation and `legal_hold`, 3 unbundled signup checkboxes + `SSS_MIN_AGE` (default `16`) + re-acceptance gate, Law No. 195/2024 DSR intake and export schema `1.1`, copyright/illegal notice intake, CLI `sss-mod/retention` and `sss-mod/publish-policy`, global footer `made in 🇲🇩 for 💕!`.
- **PR [#50](https://github.com/ss14-art/s-s-s/pull/50) (`c463ed2`, CI `51997842645` PASS):** Dynamic `1200×630` PNG Open Graph preview cards (`/og/<type>/<id>.png`) using pure SWK `nanotrasen` tokens and bundled official `rsms/inter` v4.1 static TTFs (`SIL-OFL-1.1`), deduplicated `og:*` and `twitter:card="summary_large_image"` meta tags, strict guest-only ACL verification (`modules/sss-social/tests/og.php`).
- **PR [#51](https://github.com/ss14-art/s-s-s/pull/51) (`95787e8`, CI `51999058153` PASS):** SWK chamfered favicon set (`favicon.svg`, `favicon-512.png`, `/favicon.ico`) wired into HumHub `img->icon` (Apple Touch Icons + PWA manifest), footer `logo-long.svg` nameplate, sentence-case SWK navigation and guest hero cleanup (21/21 `axe-core` WCAG 2.2 AA).
- **PR [#52](https://github.com/ss14-art/s-s-s/pull/52) (`4d60e53`, CI `52000402172` & `52000402239` PASS):** Multi-stage immutable production `Dockerfile` (`composer:2.11.4` + `humhub/humhub:1.19.6`), `infra/docker/sss-entrypoint.sh`, zero-host-mount `compose.prod.yaml`, optional OSI-licensed `compose.valkey.override.yaml` (`valkey/valkey:8.0-alpine`), deterministic `scripts/build_rc_artifact.py` updates, and `.github/workflows/docker-image.yml` (GHCR push disabled by default).
- **Docs & Governance:** [PRE_RELEASE_VERIFICATION.md](../release/PRE_RELEASE_VERIFICATION.md), [GO_NO_GO.md](../GO_NO_GO.md), [RELEASE_REPORT.md](../RELEASE_REPORT.md), [OWNER_ACTIONS.md](../OWNER_ACTIONS.md), [DEPLOYMENT_RECORD.md](../DEPLOYMENT_RECORD.md), [MAINTENANCE_PLAN.md](../MAINTENANCE_PLAN.md), [ADR-003](../adr/ADR-003-valkey-evaluation.md), [STAFF_ROSTER.template.md](../operations/STAFF_ROSTER.template.md), and `legal/{SOURCES,LEGAL_REQUIREMENTS_MATRIX,DATA_INVENTORY,OPEN_LEGAL_QUESTIONS}.md`.

## 2. Build & Verification Commands

Build the immutable production image and release bundle from clean `main`:

```bash
docker build -t sss:1.0.0-rc.2 .
python3 scripts/build_rc_artifact.py --version 1.0.0-rc.2 --image-digest <digest> --out dist/1.0.0-rc.2
(cd dist/1.0.0-rc.2 && sha256sum -c SHA256SUMS.txt)
```

Start production stack (default Redis 7.4 or optional Valkey 8.0):

```bash
docker compose --env-file .env.prod -f compose.prod.yaml up -d
# Optional OSI Valkey 8.0 (recreate ephemeral redis_data if switching from Redis 7.4):
docker compose --env-file .env.prod -f compose.prod.yaml -f compose.valkey.override.yaml up -d
```

## 3. Blockers & Owner Next Steps

See [OWNER_ACTIONS.md](../OWNER_ACTIONS.md) and [GO_NO_GO.md](../GO_NO_GO.md). Public launch remains `BLOCKED` until:
1. Staging and production VPS, domain, DNS, TLS, unique secrets, offsite backups, and host alerts are provisioned (`OD-07`).
2. Operator identity, public contacts, minimum age, NSFW/retention rules, and Moldova legal sign-off replace all `[PENDING OWNER DECISION]` markers (`OD-04`, `OD-05`).
3. Public `AGPL-3.0-only` Section 13 Corresponding Source URL is live (`OD-01`), SWK/logo notices and Redis vs Valkey choice are confirmed (`OD-02`, `OD-03`, `OD-08`), and human staff are assigned (`OD-05`).
4. `staging-full` soak and closed-access production `L01–L10` pass, followed by written owner `GO` approval to tag `1.0.0` and open registration.

## 4. Launch Announcement Draft (Do Not Publish Before `GO`)

> Space Station Social is an independent public social network for SS13 and SS14 communities. Find friends and Spaces, share art, development updates, stories, and discussions, and send private messages without tying your account to any single game server. Moderation is manual under shared platform rules. Version 1.0 is the initial release; report issues via `[verified contact channel]`. `[Verified public URL]` | `[Verified rules URL]` | `[Verified AGPL source URL]`.
