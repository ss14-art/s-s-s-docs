# Rollback Guide (`ROLLBACK.md`)

> Verified via `R03` canary rollback drill (`51984187642`) and `V07` instant theme rollback (`51948708942`)

## Critical Rule: Never Run `docker compose down -v` as a Rollback

`docker compose down -v` **permanently destroys** MariaDB (`db_data`) and uploads (`humhub_data`) volumes. Never use it on staging or production.

## 1. Distinguish Rollback Types Before Acting

| Scenario | Safe Rollback Mechanism | Data Loss Window |
| --- | --- | --- |
| **Visual / Theme Regression Only** | Instant CLI theme switch (`/app/yii theme/switch HumHub`) — zero DB changes, zero downtime | **Zero** |
| **App Code / Image Only (No Schema Change)** | Enable maintenance mode -> checkout previous pinned Git SHA -> recreate `humhub` container -> exit maintenance mode | **Zero** |
| **Schema-Incompatible Upgrade Failure** | Enable maintenance mode -> checkout previous pinned Git SHA -> restore pre-upgrade encrypted DB + `/data` backup (`scripts/sss-ops.sh restore`) -> verify integrity -> exit maintenance mode | **Changes written after pre-upgrade backup** (explicitly communicate this to operator/users before executing) |

!!! danger "Do Not Run Older Code Against a Newer Database Schema"
    Never roll back only the container image/code after destructive or forward-only schema migrations have run. Always restore the paired pre-upgrade database and `/data` snapshot alongside the previous pinned Git SHA.

## 2. Instant Theme Rollback (Zero Downtime)

```bash
docker compose --env-file .env.prod -f compose.prod.yaml exec -T humhub /app/yii theme/switch HumHub
```

Re-enable the SWK theme after fixing:

```bash
docker compose --env-file .env.prod -f compose.prod.yaml exec -T humhub /app/yii theme/switch space-station-social
```

## 3. Full Schema-Safe Rollback From Pre-Upgrade Backup (`R03` Verified)

```bash
export SSS_COMPOSE_FILE=compose.prod.yaml
export SSS_ENV_FILE=.env.prod
export SSS_BACKUP_PASSPHRASE_FILE=/etc/sss/backup.pass

# 1. Freeze non-admin traffic immediately (HTTP 503)
bash scripts/sss-ops.sh maintenance on

# 2. Checkout the previous known-good pinned Git SHA & submodules
git checkout <previous-known-good-sha>
git submodule update --init modules/mail
bash scripts/sss-dev.sh install-deps

# 3. Restore paired pre-upgrade DB + /data backup (flushes Redis & runs integrity checks)
bash scripts/sss-ops.sh restore "/var/backups/sss/<pre-upgrade-snapshot>"

# 4. Recreate humhub on previous pinned image digest if image changed
docker compose --env-file "$SSS_ENV_FILE" -f "$SSS_COMPOSE_FILE" up -d --wait --wait-timeout 150

# 5. Verify health and exit maintenance mode
curl -sSf http://127.0.0.1:8080/sss-diagnostics/probe/health
bash scripts/sss-ops.sh maintenance off
```
