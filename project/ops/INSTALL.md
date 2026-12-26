# Installation Guide (`INSTALL.md`)

> Target Release Candidate: `1.0.0-rc.2` | Verified via `R01`, `R11`, and immutable `Docker Release Image` smoke tests on Ubuntu 24.04 CI.

This guide installs Space Station Social (SSS) as a digest-pinned single-host modular monolith on Linux (Docker Engine + Compose v2) for **staging** (`compose.staging.yaml`) or **production** (`compose.prod.yaml` using the immutable multi-stage `Dockerfile`, after all Stage 05 owner approvals are signed off). Never deploy `compose.yaml` (development) or `modules/sss-fixtures/` to staging or production.

## 0. Production Immutable Image Build (`Dockerfile` & `compose.prod.yaml`)

For production hosts, build or pull the self-contained immutable image built from the root `Dockerfile` (bakes `infra/php/99-sss.ini`, `infra/humhub/web.php`, pinned `modules/mail`, all production `modules/sss-*` + locked Composer `vendor/`, and `themes/space-station-social` under `/opt/sss/`, excluding `modules/sss-fixtures`, with zero host code bind mounts):

```bash
git clone https://github.com/ss14-art/s-s-s.git /srv/sss
cd /srv/sss
git checkout <pinned-release-sha>
git submodule update --init modules/mail

# Build the immutable image locally on the target Linux host (or pull an owner-published GHCR digest)
docker build \
  --build-arg SSS_VERSION="1.0.0-rc.2" \
  --build-arg SSS_GIT_SHA="$(git rev-parse HEAD)" \
  --build-arg SSS_BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -t sss-release:1.0.0-rc.2 .

cp .env.prod.example .env.prod
chmod 600 .env.prod
# Set SSS_APP_IMAGE=sss-release:1.0.0-rc.2 (or pinned GHCR digest) and replace all CHANGE_ME_* secrets.
# Optional OSI Valkey 8.0 override (OD-08 / ADR-003): add `-f compose.valkey.override.yaml` to compose commands.
docker compose --env-file .env.prod -f compose.prod.yaml up -d --no-build --wait --wait-timeout 150
```

The baked `/usr/local/bin/sss-entrypoint.sh` wrapper links `/data/themes/space-station-social -> /opt/sss/themes/space-station-social` and refreshes `/data/config/web.php` from `/opt/sss/config/web.php` on every container start without touching `/data/uploads` or `/data/config/dynamic.php`.

## 1. Prerequisites

- Linux host (Ubuntu 24.04 LTS recommended) with Docker Engine (`>= 24.0`), Docker Compose v2 (`docker compose`), `git`, `openssl`, and `python3`.
- Host firewall exposing only reverse proxy ports (`80`/`443`) externally; loopback `127.0.0.1` for internal Compose HTTP; **never** expose MariaDB (`3306`) or Redis (`6379`) on host interfaces.
- Separate secret custody for `SSS_FACTOR_KEY` (64 hex chars / 32 bytes) and `SSS_BACKUP_PASSPHRASE_FILE` outside the Git checkout and off-host from backup archives.

## 2. Clean Checkout & Dependency Preparation

```bash
git clone <repository-url> /srv/sss
cd /srv/sss
git checkout <pinned-release-sha>
git submodule update --init modules/mail

# Install locked TOTP PHP dependencies (pragmarx/google2fa, paragonie/constant_time_encoding)
bash scripts/sss-dev.sh install-deps
```

Verify tracked repository integrity and Compose syntax:

```bash
python3 scripts/check_repo.py
bash scripts/sss-ops.sh validate
```

## 3. Environment Configuration (Staging vs Production)

- **Staging:** copy `.env.staging.example` -> `.env.staging` (`chmod 600 .env.staging`). Keep `SSS_NOINDEX=true`, distinct credentials, and a distinct `SSS_FACTOR_KEY`.
- **Production (Stage 05 only, after owner approvals):** copy `.env.prod.example` -> `.env.prod` (`chmod 600 .env.prod`). Set `SSS_NOINDEX=false`, `SERVER_NAME=http://127.0.0.1:8080`, `SSS_TRUSTED_HOSTS=<exact-proxy-cidr>` (never `*` or `0.0.0.0/0`), and fresh generated secrets:

```bash
openssl rand -hex 16   # MARIADB_PASSWORD / MARIADB_ROOT_PASSWORD / REDIS_PASSWORD (unique each)
openssl rand -hex 32   # SSS_FACTOR_KEY (store in separate secret vault!)
```

- Configure TLS termination with `infra/proxy/Caddyfile.prod.example` (replacing `<PRODUCTION_DOMAIN>` and `<OPERATOR_TLS_EMAIL>` after owner approval `OD-07`).

## 4. First-Time Clean Bootstrap (`R01` Verified Sequence)

Example shown for staging (`compose.staging.yaml` / `.env.staging`; substitute `compose.prod.yaml` / `.env.prod` for production):

```bash
docker compose --env-file .env.staging -f compose.staging.yaml up -d --wait --wait-timeout 150

docker compose --env-file .env.staging -f compose.staging.yaml exec -T humhub /app/yii installer/install-db
docker compose --env-file .env.staging -f compose.staging.yaml exec -T humhub /app/yii installer/write-site-config "Space Station Social (Staging)" ""
docker compose --env-file .env.staging -f compose.staging.yaml exec -T humhub /app/yii installer/set-base-url "https://<staging-domain>"
# Create initial admin account (replace <ADMIN_PASS> interactively; never store in shell history or Git)
docker compose --env-file .env.staging -f compose.staging.yaml exec -T humhub /app/yii installer/create-admin-account "sssadmin" "" "<ADMIN_PASS>"

for mod in mail sss-social sss-moderation sss-media sss-access sss-theme sss-diagnostics; do
  docker compose --env-file .env.staging -f compose.staging.yaml exec -T humhub /app/yii module/enable "$mod"
done

docker compose --env-file .env.staging -f compose.staging.yaml exec -T humhub /app/yii sss-social/setup/index
docker compose --env-file .env.staging -f compose.staging.yaml exec -T humhub /app/yii theme/switch space-station-social
```

Note: Per [OD-06](../OWNER_DECISIONS.md), email delivery and SMTP are disabled (`null://null`). No Mailpit or SMTP container is started. On first browser sign-in at `/sss-access/auth/index`, `sssadmin` completes mandatory TOTP enrollment and saves the 8 single-use recovery codes offline.

## 5. Post-Install Hygiene Verification (`R11`)

```bash
# Health probe returns strictly {"status":"ok"}
curl -sSf http://127.0.0.1:8081/sss-diagnostics/probe/health
# Dev gallery MUST return 404; direct /uploads/file/* MUST return 403
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/sss-theme/gallery/index
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/uploads/file/x.txt
# Strict nonce CSP without wildcards, plus X-Robots-Tag: noindex on staging
curl -sS -D - -o /dev/null http://127.0.0.1:8081/dashboard/dashboard/index
# Zero published DB/Redis ports and zero sss-fixtures mount
docker compose --env-file .env.staging -f compose.staging.yaml port db 3306 || true
docker compose --env-file .env.staging -f compose.staging.yaml port redis 6379 || true
docker compose --env-file .env.staging -f compose.staging.yaml exec -T humhub /app/yii sss-diag/health --json=1
docker compose --env-file .env.staging -f compose.staging.yaml exec -T humhub /app/yii integrity/run
```
