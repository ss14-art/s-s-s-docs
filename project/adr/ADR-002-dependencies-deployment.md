# ADR-002: Pinned Dependencies, Runtime Topology & Deployment Baseline

- **Status:** Accepted
- **Date:** `2026-12-25`
- **Stage:** `01-initialization`
- **Verified Upstream:** `humhub/docker` (`3ad732eda0d5bbc84e68a083ab26b552d34820a8`)

## Context

SSS targets a single maintainable modular monolith (no Kubernetes, microservices, federation, or native mobile apps) with reproducible local development, CI verification, and clean upgrade paths. We audited `humhub/docker` (`Dockerfile`, `docker-entrypoint.sh`, `supervisord.conf`, `humhub-backup.sh`, `examples/`) to determine the exact supported container topology, environment variable contract, and storage layout.

## Decision

1. **Single All-in-One Official HumHub Container for Local Dev & Initial Launch**:
   - Run pinned `humhub/humhub:1.19.6@sha256:c73f024bfa5841d018a29fb50caf3ee60c1da74fbaf32e21159ea8165e3af8a4`.
   - Rely on the image's built-in `supervisord` services (`frankenphp`, `humhub-scheduler`, `humhub-worker`, `humhub-app-log`, embedded `mercure`). **Never run external cron jobs or duplicate worker containers alongside this configuration.**
   - *Rationale*: Splitting `worker`/`scheduler` containers breaks the image's embedded Mercure hub (`docker-entrypoint.sh` generates per-container random HS256 keys on `127.0.0.1:9080` with `transport local`). Split topology is deferred until production load requires an external Mercure service.
2. **Backing Services (All Digest-Pinned, Zero `latest`)**:
   - **Database**: `mariadb:11.8@sha256:2b25eed044d8a905fc485627cd479a424b44561ae5f5a39b63cc3e89edbb20d8` (`utf8mb4_unicode_ci`, InnoDB, internal network only).
   - **Cache & Queue**: `redis:7.4-alpine@sha256:7f7d30b7fdd09467bac58198a1f166dd69789d348d4fe859cccb20e0cf287fbe` wired strictly to `cache` (`yii\redis\Cache`) and `queue` (`humhub\modules\queue\driver\Redis`) via bundled pure-PHP `predis/predis v3.8.1`.
   - **Sessions stay in MariaDB (`humhub\modules\user\components\Session` -> `user_http_session`)**: Switching sessions to Redis breaks `User::softDelete()` (`Session::deleteAll`), `Session::getOnlineUsers()`, and `MailSummaryProcessor`.
   - **Local/CI SMTP Sink**: `axllent/mailpit:v1.35.1@sha256:1f1a10999bb1ff72519f4d2693b1e08d878dd90f3beeb6abb5ecf1889f960721`, wired via `HUMHUB_FIXED_SETTINGS__BASE__MAILER_TRANSPORT_TYPE=dsn` and `HUMHUB_FIXED_SETTINGS__BASE__MAILER_DSN=smtp://mailpit:1025`.
3. **Strict Network Loopback Binding**:
   - Publish only `127.0.0.1:8080:8080` (`humhub`) and `127.0.0.1:8025:8025` (`mailpit` Web UI) on loopback.
   - `db` (3306) and `redis` (6379) expose **zero** host ports.
   - Set `SERVER_NAME=http://127.0.0.1:8080` locally so Caddy disables ACME/HTTPS, avoids FrankenPHP port-mismatch URL bugs, and keeps `/app/bin/humhub-simple-healthcheck.sh` functional.
4. **Canonical Mount & Config Boundaries**:
   - Custom modules mount into `/data/modules-custom/<module-id>` (searched before marketplace `/data/modules`).
   - Custom themes mount into `/data/themes/<theme-name>` (never named `HumHub`).
   - Web-only Yii config (such as `REQUEST__TRUSTED_HOSTS`) MUST use `HUMHUB_WEB_CONFIG__*`, never `HUMHUB_CONFIG__*`, to avoid crashing `/app/yii`.
   - Security defaults pinned immediately: `HUMHUB_CONFIG__MODULES__USER__INCLUDE_EMAIL_IN_SEARCH=false` and `HUMHUB_CONFIG__MODULES__ADMIN__ALLOW_USER_IMPERSONATE=false` (verified in live Linux CI; note that `Impersonation::$allowPrivateContentAccess` belongs to web-only component `HUMHUB_WEB_CONFIG__COMPONENTS__USER__IMPERSONATION__ALLOW_PRIVATE_CONTENT_ACCESS`).
5. **Documentation Separation via Optional Submodule**:
   - Engineering documentation lives in standalone public repository `ss14-art/s-s-s-docs` (MkDocs Material + GitHub Pages CI/CD) and mounts as an optional Git submodule at `docs/` inside `ss14-art/s-s-s`.
   - Upstream source references remain outside both repos in `../sss-reference/`.

## Consequences

- **Positive**: Deterministic, digest-locked local and CI environments; zero duplicate cron/worker race conditions; clean separation between core, marketplace modules, custom extensions, and documentation.
- **Negative**: Local Windows workstations without virtualization/Docker Engine cannot run the container stack locally and rely on Linux GitHub Actions CI (`ubuntu-24.04`) for live container smoke tests; bind-mounting `:ro` inside `/data/modules-custom/` emits harmless `chown` warnings in entrypoint logs on boot.
