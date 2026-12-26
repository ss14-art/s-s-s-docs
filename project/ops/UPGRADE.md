# Upgrade Guide (`UPGRADE.md`)

> Verified via `R02` schema upgrade drill on Ubuntu 24.04 CI ([run `51984187642`](https://github.com/ss14-art/s-s-s/actions/runs/51984187642))

SSS upgrades are strictly version-pinned and Git-controlled. Web Marketplace updates are disabled in `infra/humhub/web.php` so production and staging modules cannot drift outside version control.

## 1. Pre-Upgrade Rules

1. **Always rehearse on staging first** with a copy of realistic data before touching production.
2. **Always take a verified, encrypted backup first** ([BACKUP_RESTORE.md](BACKUP_RESTORE.md)). Never upgrade without a fresh `SHA256SUMS.txt`-verified backup and confirmed separate custody of `SSS_FACTOR_KEY`.
3. **Never run migrations from multiple replicas simultaneously.** SSS runs a single `humhub` container (`HUMHUB_DOCKER__AUTOSTART_FRANKENPHP=true`), so `humhub-startup.sh` runs migrations sequentially before FrankenPHP serves traffic.

## 2. Standard Upgrade Procedure

```bash
export SSS_COMPOSE_FILE=compose.staging.yaml
export SSS_ENV_FILE=.env.staging
export SSS_BACKUP_PASSPHRASE_FILE=/etc/sss/backup.pass

# 1. Enable maintenance mode (HTTP 503 for non-admins; health probe stays 200)
bash scripts/sss-ops.sh maintenance on

# 2. Take a consistent encrypted pre-upgrade backup off-repo
bash scripts/sss-ops.sh backup "/var/backups/sss/pre-upgrade-$(date -u +%Y%m%dT%H%M%SZ)"

# 3. Checkout the audited target release SHA and update pinned submodules/deps
git fetch origin
git checkout <target-release-sha>
git submodule update --init modules/mail
bash scripts/sss-dev.sh install-deps
bash scripts/sss-ops.sh validate

# 4. Pull or build the target immutable production image digest (or recreate humhub on staging)
# For compose.prod.yaml (immutable image built from root Dockerfile):
#   docker build --build-arg SSS_VERSION="<version>" --build-arg SSS_GIT_SHA="$(git rev-parse HEAD)" -t "sss-release:<version>" .
#   (or update SSS_APP_IMAGE in .env.prod to the pinned GHCR digest and run `docker compose pull`)
docker compose --env-file "$SSS_ENV_FILE" -f "$SSS_COMPOSE_FILE" up -d --no-build --wait --wait-timeout 150

# 5. Re-apply idempotent setup invariants and verify migrations & integrity
docker compose --env-file "$SSS_ENV_FILE" -f "$SSS_COMPOSE_FILE" exec -T humhub /app/yii sss-social/setup/index
docker compose --env-file "$SSS_ENV_FILE" -f "$SSS_COMPOSE_FILE" exec -T humhub /app/yii migrate/new
docker compose --env-file "$SSS_ENV_FILE" -f "$SSS_COMPOSE_FILE" exec -T humhub /app/yii integrity/run
docker compose --env-file "$SSS_ENV_FILE" -f "$SSS_COMPOSE_FILE" exec -T humhub /app/yii sss-diag/health --json=1

# 6. Exit maintenance mode once health and smoke checks pass
bash scripts/sss-ops.sh maintenance off
```

## 3. Verified Stage 02 -> RC Schema Upgrade Behavior (`R02`)

`modules/sss-moderation/migrations/m261226_000300_expand_rc_moderation.php` safely extends Stage 02 `sss_mod_case` and `sss_mod_audit_log` tables without data loss:
- Existing Stage 02 resolved cases (`decision IS NOT NULL`) are automatically backfilled to `status = 'RESOLVED'`, `version = 1`, `duplicate_count = 1`.
- New tables `sss_mod_report_link` and `sss_mod_sanction` and covering indexes (`mod_case_status`, `mod_case_target_open`, `mod_sanction_user_active`, `mod_audit_created`, `mod_audit_action`) are added automatically on container restart.
- Verified end-to-end in `R02` (`51984187642`): rolling back `m261226_000300_expand_rc_moderation`, inserting a legacy Stage 02 case, restarting `humhub`, and verifying backfill + `No new migrations found` + `integrity/run` all passed cleanly.
