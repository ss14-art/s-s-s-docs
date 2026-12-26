# Post-Launch Maintenance & Patch Management Plan (`MAINTENANCE_PLAN.md`)

> Updated: `2026-12-26` | Applies once Space Station Social is deployed by the platform owner.
> Note: AI agents do **not** monitor production autonomously in the background. All recurring operational tasks below belong to the designated human operator (`STAFF_ROSTER.template.md`) and host monitoring stack (`infra/monitoring/alerts.example.yml`).

## 1. Cadence Matrix

| Frequency | Activity | Responsible Role | Concrete Procedure / Tooling |
| --- | --- | --- | --- |
| **Continuous (Automated Host Alerts)** | Availability, 5xx spikes, latency, queue backlog, scheduler liveness, disk capacity, backup freshness, 429 raid bursts | Incident Commander + Prometheus/Alertmanager | Scrape `scripts/sss-ops.sh metrics` and HTTP probe `GET /sss-diagnostics/probe/health`; load starter rules from `infra/monitoring/alerts.example.yml`. |
| **Daily (Automated Cron + Advisory Check)** | Encrypted off-host backup + security advisory monitoring | Infrastructure Operator | Run `scripts/sss-ops.sh backup <off-host-dir>` with `SSS_BACKUP_PASSPHRASE_FILE` (`chmod 600`, off-repo); alert if backup age `> 26h`. Review GitHub Dependabot / HumHub security advisories (`humhub/humhub`, `humhub/mail`, `mariadb`, `redis`/`valkey`, Composer/npm locks). |
| **Weekly** | Queue/latency trend review, disk growth check, moderation queue SLA & legal-notice/DSR deadline review | Incident Commander + Lead Moderator / Privacy Handler | Inspect `scripts/sss-ops.sh metrics --json=1`, check `/sss-moderation/rules/notices` and `sss_privacy_request` approaching the Law No. 195/2024 Art. 12(3) `1`-month target, and run `/app/yii sss-mod/retention` dry-run to review pending evidence expirations. |
| **Monthly** | Non-destructive restore drill & pinned dependency patch cycle | Infrastructure Operator | Restore latest encrypted production backup into an **isolated staging/drill host** (`scripts/sss-ops.sh restore`), verify checksums, RTO (`<= 2h`), TOTP login with vaulted `SSS_FACTOR_KEY`, and attachments. Update pinned digests (`humhub`, `mariadb`, `redis`/`valkey`, `composer.lock`, `package-lock.json`) via PR -> green CI (`Repository CI` + `Docker Release Image`) -> staging rehearsal -> production maintenance window. |
| **Quarterly / On Policy Change** | Legal policy review, staff roster & TOTP audit, secret rotation review | Platform Owner + Audit Viewer | Verify active staff accounts and role separation (`ManageModerationQueue` vs `ReviewAppeals` vs `ViewAuditLog`), review `/sss-moderation/audit/export`, rotate DB/Redis credentials on planned window if required, and publish any policy revisions via `/app/yii sss-mod/publish-policy` with advance user notice. |

## 2. Emergency Security Patching SLA (Proposed Targets)

| Severity | Examples | Proposed Response Target | Workflow |
| --- | --- | --- | --- |
| **Critical / High (`Sev-1`)** | Active ACL bypass, DM/private-file leak, RCE, HumHub/PHP critical CVE | Immediate containment (`scripts/sss-ops.sh maintenance on`); patch & redeploy within `24h` | Apply pinned fix on topic branch -> pass `Repository CI` & `Docker Release Image` -> take forensic pre-patch encrypted backup -> deploy new immutable image digest -> verify health & smoke -> exit maintenance. |
| **Medium (`Sev-2`)** | Non-critical XSS, dependency advisory, minor moderation defect | Patch in next scheduled release within `7` days | Standard PR -> CI -> staging -> production window. |
| **Low / Routine** | Minor UI polish, non-security dependency bump | Monthly maintenance batch | Standard PR -> CI -> staging -> production window. |

## 3. Hard Operational Invariants

- Never edit upstream HumHub core or enable the web Marketplace in production (`infra/humhub/web.php` keeps `apiEnabled => false` and `marketplace.enabled => false`).
- Never use floating `latest` tags in production; always deploy a verified immutable image digest (`compose.prod.yaml`).
- Never store `SSS_FACTOR_KEY` or `SSS_BACKUP_PASSPHRASE_FILE` inside Git or inside the same directory/bucket as encrypted database dumps.
- Never run `docker compose down -v` on staging or production hosts.
