# Stage 05 Go / No-Go Checklist (`GO_NO_GO.md`)

Evaluated `2026-12-26` for Space Station Social `1.0.0-rc.2`.

- **Packaged Release Readiness:** `READY_FOR_OWNER_DEPLOYMENT`
- **Public Launch Decision:** **`NO-GO`** (`PUBLIC_LAUNCH_BLOCKED`)

No production deploy, DNS edit, GHCR publish, public Git tag, or public registration change occurred.

## Gate Evaluation Matrix

| Condition | Evidence | Owner | Status | Timestamp (UTC) |
| --- | --- | --- | --- | --- |
| **1. Technical candidate** | `1.0.0-rc.2` (`4d60e53` / image `sha256:3f46c798...`), `Repository CI` [`52000402172`](https://github.com/ss14-art/s-s-s/actions/runs/52000402172) and `Docker Release Image` [`52000402239`](https://github.com/ss14-art/s-s-s/actions/runs/52000402239) PASS, `0` P0/P1 defects, `0` npm/composer advisories, zero HumHub core edits. Dedicated staging `staging-full` soak awaits VPS (`OD-07`). | Engineering | `PASS` (CI) / `BLOCKED` (staging soak) | `2026-12-26T20:05Z` |
| **2. Owner authorization** | Owner deferred hosting (*"Доступ к серверу дам позже"*) and did not authorize public launch, DNS changes, GHCR publish, or public tag `1.0.0`. | Platform Owner | `BLOCKED` | `2026-12-26T20:05Z` |
| **3. Infrastructure** | Immutable `Dockerfile`, `compose.prod.yaml`, optional `compose.valkey.override.yaml`, and `infra/proxy/Caddyfile.prod.example` verified in CI. Real domain, VPS, DNS, TLS, and offsite backup storage not yet provisioned (`OD-07`). Email/SMTP permanently disabled (`OD-06`). | Platform Owner | `BLOCKED` | `2026-12-26T20:05Z` |
| **4. Secrets** | `.env.prod.example` enforces unique generated secrets and separate `SSS_FACTOR_KEY` / `SSS_BACKUP_PASSPHRASE_FILE` custody. Production secrets not yet provisioned on target host (`OD-07`). | Platform Owner | `BLOCKED` | `2026-12-26T20:05Z` |
| **5. Legal & community docs** | 8 English Markdown policies live at `modules/sss-moderation/legal/*.md` aligned with Republic of Moldova Law No. 195/2024, Law No. 284/2004, and Law No. 230/2022, with global footer `made in 🇲🇩 for 💕!`. Draft status remains until owner + counsel fill operator identity, contacts, minimum age, retention, and approve `1.0.0` (`OD-04`, `OD-05`). | Platform Owner + Legal Counsel | `BLOCKED` | `2026-12-26T20:05Z` |
| **6. Human moderation** | Technical roles (`ManageModerationQueue`, `SanctionAccounts`, `ReviewAppeals`, `ViewAuditLog`), `CR-01`–`CR-08`, `child_safety` auto-escalation, and TOTP appeal flow verified in CI. Real humans not yet assigned to [STAFF_ROSTER.template.md](operations/STAFF_ROSTER.template.md) (`OD-05`). | Platform Owner | `BLOCKED` | `2026-12-26T20:05Z` |
| **7. Recovery** | Automated encrypted backup/restore drill (`19s` RTO) and canary rollback verified on Ubuntu 24.04 CI (`R03`). Real production offsite backup schedule and separate key vault await VPS (`OD-07`). | Infrastructure Operator | `PASS` (CI) / `BLOCKED` (prod host) | `2026-12-26T20:05Z` |
| **8. Observability** | `/sss-diagnostics/probe/health`, `scripts/sss-ops.sh metrics`, and `infra/monitoring/alerts.example.yml` verified in CI. Alert receiver and host monitoring stack await VPS (`OD-07`). | Incident Commander | `PASS` (CI) / `BLOCKED` (prod host) | `2026-12-26T20:05Z` |
| **9. Licenses & AGPL §13** | Code licensed under `GNU AGPL-3.0-only` (`LICENSE`); brand logos and derived favicons under `CC-BY-SA-4.0`; `rsms/inter` v4.1 under `SIL-OFL-1.1`; SWK under `MIT`; `THIRD_PARTY_NOTICES.txt` and `sss-1.0.0-rc.2-source.tar.gz` generated deterministically. Public Corresponding Source URL (`OD-01`) and Valkey choice (`OD-08`) await owner sign-off. | Platform Owner | `BLOCKED` | `2026-12-26T20:05Z` |

## Required Action to Flip to `GO`

Complete all unchecked items in [OWNER_ACTIONS.md](OWNER_ACTIONS.md), execute `staging-full` soak and closed-access production `L01–L10`, and record explicit written approval before opening registration or pointing public DNS.
