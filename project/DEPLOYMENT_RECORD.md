# Deployment Record (`DEPLOYMENT_RECORD.md`)

> Production Deployment Status: **`NOT_DEPLOYED`** (Owner explicitly deferred server provisioning: *"Доступ к серверу дам позже"* — no production server touched, no DNS modified, no public Git tag or GHCR push executed).

## 1. Current Verified Release Package (Pre-Deployment)

| Field | Value |
| --- | --- |
| Product | Space Station Social (SSS) |
| Release Candidate Version | `1.0.0-rc.2` |
| Production Status | **`NOT_DEPLOYED`** (`READY_FOR_OWNER_DEPLOYMENT` / `PUBLIC_LAUNCH_BLOCKED`) |
| Public URL | **`NOT_DEPLOYED`** |
| Container Image Build Path | Root multi-stage `Dockerfile` (`humhub/humhub:1.19.6@sha256:c73f024b...` + `composer:2.11.4@sha256:e9b7acaf...`), verified with zero host PHP/theme mounts in `.github/workflows/docker-image.yml` |
| Optional Valkey Override | `compose.valkey.override.yaml` (`valkey/valkey:8.0-alpine@sha256:7b26010f...`, `BSD-3-Clause`) |
| GHCR Publish Status | **NOT PUBLISHED** (workflow requires explicit manual `workflow_dispatch` with `publish_ghcr: true`) |
| Public Git Tag / GitHub Release | **NONE CREATED** |

## 2. Production Deployment Log Template (Complete When Server Access Is Provided)

Fill in this table during the real authorized production deployment window (never record secrets, passwords, cookies, or `SSS_FACTOR_KEY` values):

| Field | Recorded Value |
| --- | --- |
| Deployment Timestamp (UTC & Europe/Chisinau) | `[PENDING SERVER ACCESS]` |
| Deployed Git SHA | `[PENDING]` |
| Deployed Immutable OCI Image Digest (`sha256:...`) | `[PENDING]` |
| Target Hostname / Public Base URL | `[PENDING — OD-07]` |
| Reverse Proxy & TLS Certificate Verification | `[PENDING]` |
| Backing Services (`mariadb:11.8`, `redis:7.4-alpine` or `valkey:8.0-alpine`) | `[PENDING]` |
| Database Migrations Executed (`migrate/new` -> `No new migrations found`) | `[PENDING]` |
| Active Legal Policy Revision (`1.0.0`, `status=effective`, `SSS_PUBLIC_LAUNCH_APPROVED=true`) | `[PENDING — OD-04]` |
| Initial Off-Host Encrypted Backup Snapshot ID & `SHA256SUMS.txt` Verification | `[PENDING]` |
| Launch Smoke Suite (`L01–L10` under closed access before opening registration) | `[NOT_RUN]` |
| Operator / Incident Commander | `[PENDING — OD-05]` |
| Deviations from Verified RC | `[NONE]` |
