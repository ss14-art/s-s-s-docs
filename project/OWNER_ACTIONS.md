# Owner Actions Required Before Public Launch (`OWNER_ACTIONS.md`)

> Updated: `2026-12-26` | Product Build Status: **`READY_FOR_OWNER_DEPLOYMENT`** (`1.0.0-rc.2`) | Public Launch Status: **`PUBLIC_LAUNCH_BLOCKED`**
>
> Already confirmed and implemented (no further action needed):
> - **`OD-06` (Auth & Notifications):** Username + password + mandatory TOTP + 8 single-use recovery codes; Email/SMTP permanently disabled (`null://null`); native browser notifications only; Telegram deferred; guests may browse landing, public feed, public Spaces, and explicitly public profiles.
> - **Code & Asset Licensing:** Code licensed under `GNU AGPL-3.0-only` (`LICENSE`), brand logos & derived favicons under `CC-BY-SA-4.0` (`assets/author.txt`, `themes/space-station-social/img/ATTRIBUTION.txt`).
> - **Legal Document Architecture & Footer:** All 8 legal documents stored as standalone auto-discovered English Markdown files under `modules/sss-moderation/legal/*.md`; global footer displays the SWK `logo-long.svg` nameplate, legal links, and exact `made in 🇲🇩 for 💕!`.

## Actions Only the Platform Owner Can Complete

### 1. Legal Entity, Contacts & Policy Sign-Off (`OD-04`, `OD-05`)
- [ ] Confirm operator legal identity (individual or legal entity), postal/registered address, and Republic of Moldova governing-law review of the 8 draft files in `modules/sss-moderation/legal/*.md` (and confirm with Moldovan counsel whether Romanian translations are required alongside English — see [OPEN_LEGAL_QUESTIONS.md](legal/OPEN_LEGAL_QUESTIONS.md)).
- [ ] Populate real public contact channels (support, personal-data requests, copyright/illegal-content takedowns, security disclosure) in `modules/sss-moderation/legal/contact.md`, `privacy.md`, `copyright.md`, and root `SECURITY.md`, removing every `[PENDING OWNER DECISION]` placeholder.
- [ ] Confirm final minimum age (`SSS_MIN_AGE`, default `16`), NSFW/ERP policy (`CR-04`), and formal data retention schedule (`privacy.md`).
- [ ] Publish finalized effective `1.0.0` legal revisions via `/app/yii sss-mod/publish-policy` and set `SSS_PUBLIC_LAUNCH_APPROVED=true` in `.env.prod` only after legal sign-off.

### 2. Public AGPL-3.0-only Corresponding Source & Asset Confirmation (`OD-01`, `OD-02`, `OD-03`, `OD-08`)
- [ ] Publish the public Corresponding Source repository URL (or public download link for `sss-1.0.0-source.tar.gz`) required by `AGPL-3.0-only` Section 13 before any external user accesses the live service, and replace `[PENDING OWNER DECISION: OD-01]` in `modules/sss-moderation/legal/licenses.md`.
- [ ] Confirm `MIT` (`cryals/space-web-kit`) and `CC-BY-SA-4.0` (`AftrLite` / `Errant-4`, `ZeWaka`, `cryals`) attribution notices (`OD-02`, `OD-03`).
- [ ] Choose whether production uses default `redis:7.4-alpine` (`RSALv2/SSPLv1`) or the CI-tested `compose.valkey.override.yaml` (`valkey/valkey:8.0-alpine`, `BSD-3-Clause` — see [ADR-003](adr/ADR-003-valkey-evaluation.md)).

### 3. Human Moderation & Operations Roster (`OD-05`)
- [ ] Copy [STAFF_ROSTER.template.md](operations/STAFF_ROSTER.template.md) off-repo and assign real humans to `Superadmin / Incident Commander`, at least two `Global Moderators`, `Independent Appeal Reviewer` (`ReviewAppeals`), `Audit Viewer` (`ViewAuditLog`), and `Privacy & Takedown Handler`.
- [ ] Complete mandatory TOTP enrollment + offline recovery code custody and run the synthetic staging moderation drill for every assigned staff member.

### 4. Production & Staging Infrastructure (When Hosting Is Provided Later — `OD-07`)
- [ ] Provision Linux VPS host(s) (staging + production) with firewall exposing only ports `80`/`443` externally, domain DNS records, and TLS reverse proxy (`infra/proxy/Caddyfile.prod.example`) with exact `SSS_TRUSTED_HOSTS`.
- [ ] Generate unique production secrets (`.env.prod`, `chmod 600`) and store `SSS_FACTOR_KEY` and `SSS_BACKUP_PASSPHRASE_FILE` in a separate encrypted off-host vault.
- [ ] Run `node scripts/load/rc-load.mjs --profile staging-full` (`10k` users / `100k` posts) and a full staging backup/restore drill on the staging VPS.
- [ ] Configure daily automated encrypted off-host backups (`scripts/sss-ops.sh backup`), Prometheus/Alertmanager notifications (`infra/monitoring/alerts.example.yml`), and update hosting/transfer region details in `modules/sss-moderation/legal/privacy.md`.
- [ ] Issue explicit written Stage 05 Go/No-Go authorization before tagging `1.0.0`, optionally pushing the immutable container image to GHCR (`workflow_dispatch` with `publish_ghcr: true`), deploying production, and opening public registration.
