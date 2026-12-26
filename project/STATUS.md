# Project status

| Field | State |
| --- | --- |
| Current stage | `05-release` packaging and Moldova pre-release legal governance (`1.0.0-rc.2`). Immutable multi-stage Docker image, 8 auto-discovered English Markdown legal docs, dynamic SWK OG cards, SWK favicons, and ops runbooks ready. **NOT publicly launched**. |
| Last updated | 2026-12-26 |
| Candidate baseline | [`ss14-art/s-s-s` @ `4d60e53`](https://github.com/ss14-art/s-s-s/commit/4d60e53c2964adadc1a7f05a5b93eeb72acff959) (changelog `eb42ce9`, product version `1.0.0-rc.2`, PRs #49–#52) |
| Immutable image digest | `sha256:3f46c7987d06715e5d9d5f7cef7a417b66bdd05e65ed9f800a02d475ec034fe6` (built & smoke-tested in [`52000402239`](https://github.com/ss14-art/s-s-s/actions/runs/52000402239), NOT pushed to GHCR) |
| Dependencies | [HumHub CE 1.19.6, Messenger 3.4.8, MariaDB 11.8, Redis 7.4 (or optional Valkey 8.0)](UPSTREAM_LOCK.md), SWK `999c4591` (adapted SCSS/tokens, zero React), `rsms/inter` v4.1 (`SIL-OFL-1.1`), `pragmarx/google2fa v9.1.0`, `npm audit`: `0`, `composer audit`: `0` |
| Account and guest policy | [OD-06 confirmed](OWNER_DECISIONS.md). Public Spaces and explicitly public profiles, mandatory password + TOTP + 8 recovery codes, native browser notifications only (no Email/SMTP/Mailpit). |
| Windows Docker checks | `BLOCKED` by host virtualization. All container, Playwright, axe, restore, load, and immutable-image checks run on Ubuntu 24.04 CI. |
| Linux CI baseline | `PASS` on [`52000402172`](https://github.com/ss14-art/s-s-s/actions/runs/52000402172) (`repo-hygiene`, `docker-smoke-test`, `rc-verification`: `E01–E15`, `V01–V08`, 21/21 `axe-core` WCAG 2.2 AA, `R01–R12`, `L01–L15`, `19s` restore RTO) and [`52000402239`](https://github.com/ss14-art/s-s-s/actions/runs/52000402239) (immutable `Dockerfile`, zero host mounts, Valkey 8.0 override). |
| Gate INIT | `PASS` ([Stage 01 handoff](handoffs/01-initialization.md)) |
| Gate MVP | `PASS` ([Stage 02 handoff](handoffs/02-mvp.md), `4fe027e`, `51938340172`) |
| Gate SWK | `PASS` ([Stage 03 handoff](handoffs/03-swk.md), `86b4b35`, `51948708942`) |
| Gate RC (`1.0.0-rc.1`) | `RC_READY` ([Stage 04 handoff](handoffs/04-release-candidate.md), `0bb6db3`, `51984187642`) |
| Gate RELEASE (`1.0.0-rc.2`) | **`READY_FOR_OWNER_DEPLOYMENT`** / **`NO-GO` (`PUBLIC_LAUNCH_BLOCKED`)**. See [RELEASE_REPORT.md](RELEASE_REPORT.md), [GO_NO_GO.md](GO_NO_GO.md), and [Stage 05 handoff](handoffs/05-release.md). |

## Stage 05 implementation (`1.0.0-rc.2`)

- [#47](https://github.com/ss14-art/s-s-s/pull/47) (`08ef685`) & [#48](https://github.com/ss14-art/s-s-s/pull/48) (`5ccd739`): Bilingual README (`README.md`, `README_RU.md`), `GNU AGPL-3.0-only` root `LICENSE`, `CC-BY-SA-4.0` asset boundary, removed legacy `artifacts/`, and automated `CHANGELOG.md` workflow.
- [#49](https://github.com/ss14-art/s-s-s/pull/49) (`1d3c489`, CI `51994785895`): Auto-discovered English Markdown legal hub (`modules/sss-moderation/legal/*.md`, Moldova Law No. 195/2024, Law No. 284/2004, Law No. 230/2022), `m261226_000400_legal_governance`, `CR-01`–`CR-08`, `child_safety` auto-escalation, unbundled signup checkboxes + `SSS_MIN_AGE`, DSR + copyright intake, and global footer `made in 🇲🇩 for 💕!`.
- [#50](https://github.com/ss14-art/s-s-s/pull/50) (`c463ed2`, CI `51997842645`): Dynamic `1200×630` PNG Open Graph cards (`/og/<type>/<id>.png`) on SWK `nanotrasen` tokens with bundled `rsms/inter` v4.1 TTFs and deduplicated `og:*` / `twitter:card="summary_large_image"` meta tags.
- [#51](https://github.com/ss14-art/s-s-s/pull/51) (`95787e8`, CI `51999058153`): SWK chamfered favicon set (`favicon.svg`, `favicon-512.png`, `/favicon.ico`), HumHub `img->icon` override, footer `logo-long.svg` nameplate, and sentence-case SWK UI cleanup.
- [#52](https://github.com/ss14-art/s-s-s/pull/52) (`4d60e53`, CI `52000402172` & `52000402239`): Multi-stage immutable production `Dockerfile`, `infra/docker/sss-entrypoint.sh`, zero-host-mount `compose.prod.yaml`, optional OSI-licensed `compose.valkey.override.yaml` (`valkey/valkey:8.0-alpine`), deterministic `1.0.0-rc.2` release bundle, and `.github/workflows/docker-image.yml`.

## Earlier Completed Stages

- **Stage 04 (`1.0.0-rc.1`):** PRs [#41](https://github.com/ss14-art/s-s-s/pull/41)–[#46](https://github.com/ss14-art/s-s-s/pull/46) (full manual moderation, `DM-03`, appeals, privacy export/delete, strict nonce CSP, ops scripts, `R01–R12`).
- **Stage 03 (SWK SSR theme):** PRs [#37](https://github.com/ss14-art/s-s-s/pull/37)–[#39](https://github.com/ss14-art/s-s-s/pull/39) (`themes/space-station-social`, `modules/sss-theme`, `V01–V08`, WCAG 2.2 AA).
- **Stage 02 (Core MVP):** PRs [#10](https://github.com/ss14-art/s-s-s/pull/10)–[#35](https://github.com/ss14-art/s-s-s/pull/35) (pinned Messenger, `OD-06` TOTP auth without SMTP, ACL guards, raster validation, `E01–E15`).

## Remaining Launch Blockers

1. **Owner governance & infrastructure (`OD-01`–`OD-05`, `OD-07`, `OD-08`):** See [OWNER_ACTIONS.md](OWNER_ACTIONS.md) and [GO_NO_GO.md](GO_NO_GO.md).
2. **Staging soak & production smoke:** `--profile staging-full` (`10k`/`100k`) and closed-access `L01–L10` await owner server provisioning.
3. **Separate secret custody:** Keep `SSS_FACTOR_KEY` and `SSS_BACKUP_PASSPHRASE_FILE` backed up separately from database/volume snapshots ([ops/BACKUP_RESTORE.md](ops/BACKUP_RESTORE.md)).
