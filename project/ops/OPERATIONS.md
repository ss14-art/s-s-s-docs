# Operations, Monitoring & Incident Runbook (`OPERATIONS.md`)

> Stage: `04-rc` (`1.0.0-rc.1`) | Incident Commander: `[PENDING OWNER ASSIGNMENT]` | Secondary Operator: `[PENDING OWNER ASSIGNMENT]`

## 1. Health Probes & Sanitized Operational Metrics

SSS separates public readiness probes from operator-only telemetry so zero internal stack details, usernames, message content, or tokens are exposed:

| Endpoint / Command | Exposure | Output |
| --- | --- | --- |
| `GET /sss-diagnostics/probe/health` | Reverse proxy / uptime probe (exempt from maintenance mode) | Strictly `{"status":"ok"}` (`200`) or `{"status":"degraded"}` (`503`) |
| `bash scripts/sss-ops.sh metrics` | Local operator / restricted scrape host only | Prometheus exposition text (`sss_up`, `sss_db_ok`, `sss_cache_ok`, `sss_queue_waiting`, `sss_queue_delayed`, `sss_queue_reserved`, `sss_cron_last_run_age_seconds`, `sss_disk_used_ratio`, `sss_mod_cases_open`, `sss_mod_sanctions_active`, `sss_maintenance_mode`) |
| `bash scripts/sss-ops.sh metrics --json=1` | Local operator / CLI | Identical sanitized JSON counters (zero PII/DM/tokens) |
| `/app/yii sss-diag/health --json=1` | Local operator / CLI | Deep DB, session table, Redis roundtrip, security invariants (`email_search_disabled`, `impersonation_disabled`) |

Starter Prometheus alerting rules are provided in `infra/monitoring/alerts.example.yml`:
- `SssAppDown`: `sss_up == 0` for `2m` (critical)
- `SssHighHttp5xxRate`: `> 1%` 5xx over `5m` (critical)
- `SssHighReadLatencyP95`: `p95 > 800ms` over `10m` (warning)
- `SssQueueBacklogGrowing`: `sss_queue_waiting > 50` for `10m` (warning)
- `SssSchedulerStalled`: `sss_cron_last_run_age_seconds > 300` for `5m` (critical)
- `SssDiskUsageHigh`: `sss_disk_used_ratio > 0.85` for `10m` (warning)
- `SssBackupStale`: backup age `> 26h` (critical)
- `SssRateLimitSpike`: HTTP `429` burst rate `> 5 req/s` for `5m` (warning — raid/abuse triage)

## 2. Routine Scheduled Maintenance

- **Built-in HumHub scheduler (`HUMHUB_DOCKER__AUTOSTART_SCHEDULER=true`):** Automatically triggers `sss-moderation` hourly cleanup (`Sanction::expireAll()` and `Sanction::pruneExpiredEvidence()` — 30-day retention on single-item DM evidence excerpts). Note that sanction expiry is ALSO enforced live on every request (`Sanction::syncUserState()`), so cron lag never extends a temporary mute or suspension.
- **Manual CLI maintenance helpers (if needed):**
  - `/app/yii sss-mod/expire` — synchronize expired timed sanctions immediately.
  - `/app/yii sss-mod/prune-evidence` — purge expired evidence excerpts immediately (automatically skips rows with `legal_hold = 1`).
  - `/app/yii sss-mod/retention` — dry-run retention report summarizing proposed retention windows, expiring DM excerpts, and legal-hold counts.
  - `/app/yii sss-mod/publish-policy <slug> <revision> [requires_acceptance]` — publish a new effective revision for an auto-discovered Markdown legal document in `modules/sss-moderation/legal/<slug>.md` (triggers user re-acceptance gate when `requires_acceptance=1`).
  - `/app/yii sss-mod/audit-export` — export sanitized moderation audit JSON (excludes reporter free-text details and DM excerpts).
  - `/sss-moderation/rules/notices` — authorized global moderator review queue for copyright/illegal-content notices (`sss_legal_notice`).
- **Daily off-host backup cron (host-level, pending `OD-07`):** Schedule `scripts/sss-ops.sh backup` daily with `SSS_BACKUP_PASSPHRASE_FILE` and alert on failure or backup age `> 26h`.

## 3. Incident Response Runbook

### Phase 1: Triage (`0–15 min`)
1. Confirm scope via `/sss-diagnostics/probe/health`, `scripts/sss-ops.sh metrics --json=1`, reverse-proxy logs, and `docker compose logs --tail=200 humhub db redis`.
2. Classify severity:
   - **Sev-1 (P0):** Active data leak, unauthorized access, account takeover, RCE, data corruption, or complete outage.
   - **Sev-2 (P1):** Coordinated raid/spam storm, broken core workflow, degraded latency (`p95 > 800ms`), or stalled queue/scheduler.

### Phase 2: Containment
- For Sev-1 security/data incidents or active corruption, immediately enable maintenance mode:
  ```bash
  SSS_COMPOSE_FILE=compose.prod.yaml SSS_ENV_FILE=.env.prod bash scripts/sss-ops.sh maintenance on
  ```
  - Non-admin traffic receives HTTP `503` (zero redirect loop); active non-admin sessions are logged out; `SuperAdmin` retains TOTP sign-in access; `/sss-diagnostics/probe/health` remains `200`.
- For active raid/DoS without core compromise: tighten reverse-proxy rate limits (`infra/proxy/Caddyfile.prod.example`), preserve logs, and coordinate human moderators ([MODERATOR_GUIDE.md](MODERATOR_GUIDE.md)). Never deploy text-based auto-bans or AI moderation.

### Phase 3: Preserve Evidence & Backups
- Take a forensic pre-change encrypted backup (`scripts/sss-ops.sh backup /var/backups/sss/incident-...`) and archive relevant reverse-proxy and `sss_mod_audit_log` exports **without** publishing raw tokens, cookies, passwords, or private message contents.

### Phase 4: Fix, Verify & Recover
- Patch or roll back ([ROLLBACK.md](ROLLBACK.md)) via tested pinned commits.
- Verify `/app/yii integrity/run`, `/app/yii sss-diag/health --json=1`, and key user/ACL checks before turning maintenance mode off (`scripts/sss-ops.sh maintenance off`).

### Phase 5: Notification & Postmortem
- Notify the platform owner (`[PENDING OWNER CONTACT: OD-04]`) immediately on any Sev-1 security or personal-data breach. Under **Republic of Moldova Law No. 195/2024 Art. 33(1)**, assess whether personal-data breach notification to CNPDCP (`https://datepersonale.md/`, `centru@datepersonale.md`) is required within **`72` hours** of awareness (and data-subject notification under **Art. 34** for high risk).
- Publish a blameless internal postmortem within 72 hours documenting root cause, timeline (UTC), user impact, and preventive regression test added to CI.
