# Backup & Restore Runbook (`BACKUP_RESTORE.md`)

> Verified via `R03` separate-environment restore & rollback drill on Ubuntu 24.04 CI ([run `51984187642`](https://github.com/ss14-art/s-s-s/actions/runs/51984187642))

## 1. Recovery Objectives & Policy

| Parameter | Proposed Target (Pending Owner Confirmation `OD-04`/`OD-07`) | Measured CI Drill (`R03`, `51984187642`) |
| --- | --- | --- |
| **RPO** (Recovery Point Objective) | `<= 24 hours` (daily automated encrypted snapshot, off-host copy) | N/A (automated daily schedule pending prod host `OD-07`) |
| **RTO** (Recovery Time Objective) | `<= 2 hours` for initial single-host deployment | **`19 seconds`** on small seeded dataset (`2` PNG attachments, `14` users, `7` moderation cases, `8` TOTP factors) |
| **Encryption** | `AES-256-CBC` with `PBKDF2` (`200,000` iterations, salted) | Verified (`encrypted: true`) |
| **Key Separation** | `SSS_FACTOR_KEY` and `SSS_BACKUP_PASSPHRASE_FILE` NEVER stored inside backup archive | Verified (`factor_key_included: false`) |
| **Retention** | Configurable (e.g., 7 daily + 4 weekly) | `[PENDING OWNER DECISION: OD-04 / OD-07]` |

!!! warning "Mandatory Secret Custody Rule"
    `scripts/sss-ops.sh backup` intentionally excludes `.env*` and `SSS_FACTOR_KEY` from the archive. If `SSS_FACTOR_KEY` is lost, enrolled TOTP secrets in `sss_factor` cannot be decrypted and users will require operator-assisted recovery. Back up `SSS_FACTOR_KEY` and `SSS_BACKUP_PASSPHRASE_FILE` separately in an encrypted vault off-host.

## 2. What Is Included vs Excluded

- **Included:**
  - Consistent MariaDB dump (`mariadb-dump --single-transaction --quick --routines --triggers --default-character-set=utf8mb4`), covering users, profiles, posts, comments, Spaces, Messenger DMs, `sss_factor`, `sss_mod_case`, `sss_mod_report_link`, `sss_mod_sanction`, and `sss_mod_audit_log`.
  - `/data` uploads and runtime state (`humhub-data.tar.gz`), excluding regenerated caches/logs (`assets`, `logs`, `caddy`) and read-only Git mounts (`config/web.php`, `modules-custom`, `themes`).
  - `backup-manifest.json` (UTC timestamp, duration, Git SHA, encryption flag, `factor_key_included: false`).
  - `SHA256SUMS.txt` covering all archive files and manifest.
- **Excluded:** `.env*`, `SSS_FACTOR_KEY`, Redis ephemeral cache/queue (flushed intentionally on restore so stale jobs are never replayed), Caddy ACME certificates.

## 3. Taking a Verified Encrypted Backup

```bash
export SSS_COMPOSE_FILE=compose.prod.yaml
export SSS_ENV_FILE=.env.prod
export SSS_BACKUP_PASSPHRASE_FILE=/etc/sss/backup.pass  # chmod 600, outside Git and backup dir

bash scripts/sss-ops.sh backup "/var/backups/sss/$(date -u +%Y%m%dT%H%M%SZ)"
```

Verify checksums immediately and copy the backup directory to off-host encrypted storage (target pending `OD-07`).

## 4. Restoring Into a Clean Environment (`R03` Verified Procedure)

1. Provision a clean target host/environment with the exact pinned Git SHA matching `backup-manifest.json` (`git_sha`), `git submodule update --init modules/mail`, and `bash scripts/sss-dev.sh install-deps`.
2. Populate `.env.staging` / `.env.prod` with the **matching `SSS_FACTOR_KEY`** (from separate secret custody) and fresh DB/Redis credentials.
3. Start the clean stack so `db` and `redis` initialize, then run `sss-ops.sh restore`:

```bash
export SSS_COMPOSE_FILE=compose.prod.yaml
export SSS_ENV_FILE=.env.prod
export SSS_BACKUP_PASSPHRASE_FILE=/etc/sss/backup.pass
# Optional: override baseUrl when restoring into a staging/drill hostname
# export SSS_RESTORE_BASE_URL="https://staging.example.invalid"

docker compose --env-file "$SSS_ENV_FILE" -f "$SSS_COMPOSE_FILE" up -d --wait --wait-timeout 150
bash scripts/sss-ops.sh restore "/var/backups/sss/<snapshot-dir>"
```

What `scripts/sss-ops.sh restore` executes automatically:
1. Verifies `sha256sum -c SHA256SUMS.txt` (aborts immediately on any corruption or tampering).
2. Decrypts archives into a temporary directory cleaned up via `trap`.
3. Stops `humhub` to prevent concurrent writes.
4. Recreates the target MariaDB database (`utf8mb4_unicode_ci`) and imports `db.sql.gz`.
5. Executes `redis-cli FLUSHDB` (prevents replaying stale queue jobs; per `OD-06`, outbound email is also permanently `null://null`).
6. Restarts `humhub`, restores `/data/uploads` (and `/data/config/dynamic.php` if present) with `--no-overwrite-dir` and `www-data` ownership.
7. Flushes Yii cache, verifies `migrate/up`, `migrate/new` (`No new migrations found`), `/app/yii integrity/run`, and `/app/yii sss-diag/health --json=1`, and prints measured elapsed restore time.

## 5. Measured `R03` Drill Evidence (`51984187642`)

In CI run `51984187642`, an encrypted backup from `sss-dev` was restored into an independent clean Compose project (`sss-restore-drill` on port `8082`, separate DB name and passwords, shared `SSS_FACTOR_KEY`):
- **Checksums & decryption:** `db.sql.gz.enc: OK`, `humhub-data.tar.gz.enc: OK`, `backup-manifest.json: OK`.
- **Measured restore RTO:** **`19 seconds`**.
- **Verified restored objects:** Public Space (`QA Station B`), stream post (`QuasarGarden`), `/sss-diagnostics/probe/health` (`{"status":"ok"}`), `>= 4` moderation cases, `>= 8` audit entries, `>= 2` sanctions, `>= 5` TOTP factors, and `2` decoded PNG attachment binaries via `File::store->getContent()`.
- **Rollback canary test:** Inserted `sss_rollback_canary` row -> enabled maintenance mode -> restored pre-canary backup -> disabled maintenance mode -> confirmed `sss_rollback_canary` count returned to `0`.
