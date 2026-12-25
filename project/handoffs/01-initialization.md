# Stage 01 Handoff — Initialization & Agent Readiness (`01-initialization`)

- **Date:** `2026-12-25`
- **Stage:** `01/05` (`01-initialization`) — **STOPPED before Stage 02 (`02-mvp`)**
- **Repositories:**
  - Main private repo: `https://github.com/ss14-art/s-s-s`
  - Public documentation repo (MkDocs Material + GitHub Pages): `https://github.com/ss14-art/s-s-s-docs` (live site: `https://ss14-art.github.io/s-s-s-docs/`, mounted as optional Git submodule at `docs/`)
  - External agent plugin submodule: `https://github.com/google-gemini/demolab` (`19edd061dae1c4d792928177b7b8a16f0de8e7b6`, `Apache-2.0`, mounted at `.agents/plugins/demolab`)
  - Read-only upstream references (outside repo & runtime): `../sss-reference/`

---

## 1. Environment & Toolchain Inventory

| Tool / Component | Local Host Status | Version / Details |
| --- | --- | --- |
| OS & Shell | Available | Windows 10 (`10.0.19045.0`), Windows PowerShell `5.1.19041.6456` |
| Git & GitHub CLI | Available | `git 2.56.0.windows.4`, `gh 2.103.2` (authenticated via HTTPS) |
| Node / npm / pnpm | Available | `node v24.22.3`, `npm 11.19.1`, `pnpm 9.15.0` |
| Python / MkDocs | Available | `Python 3.14.6`, `mkdocs 1.6.1`, `mkdocs-material 9.8.2`, `pymdown-extensions 13.1.2`, `Pillow 13.0.0`, `PyYAML 6.0.4` |
| Headless Browser | Available | Cached Playwright `chrome-headless-shell` (`chromium_headless_shell-1254`) + Chrome/Edge |
| Docker CLI / Compose | Client only | `Docker 29.8.1`, `Docker Compose v5.5.1` (used strictly for offline `docker compose config`) |
| **Docker Engine / WSL / Hyper-V** | **`BLOCKED`** | Unavailable on this Windows host due to known virtualization issue; strictly not started/restarted per host policy |
| **PHP / Composer / MariaDB / Redis / Mailpit (native)** | **Missing locally** | Provided via pinned container images in `compose.yaml` and verified live in `ubuntu-24.04` GitHub Actions CI |

### Preserved Owner Assets (`assets/` in `ss14-art/s-s-s`)

All 7 existing files in `assets/` (`author.txt`, `icon.{png,svg}`, `logo-long.{png,svg}`, `logo-tall.{png,svg}`) were preserved untouched and cataloged with SHA-256 hashes, dimensions, SVG path verification (zero embedded font binaries), and `CC-BY-SA-4.0` provenance in [ASSET_REGISTER.csv](../ASSET_REGISTER.csv).

---

## 2. Pinned Upstream Sources & Container Digests

Full machine-readable manifest: [upstream-lock.json](../upstream-lock.json) | Human reference: [UPSTREAM_LOCK.md](../UPSTREAM_LOCK.md).

- `humhub/humhub` `v1.19.6`: `52e49dbab8b0bffd2c32f33b68967f446381e1ee` (`AGPL-3.0-only`)
- `humhub/docker` `main`: `3ad732eda0d5bbc84e68a083ab26b552d34820a8` (`AGPL-3.0-only`)
- `humhub/documentation` `master`: `63e13cac50ae999d5d562ad1af3f47d6c67398be` (All Rights Reserved — reference only)
- `humhub/mail` `v3.4.8`: `8d38a0f5968852f48c4c562615e95b34fef5f04a` (`AGPL-3.0-only` via `docs/LICENCE.md`)
- `humhub/reportcontent` `v1.3.1`: `94a99345e21ae8ca2073cecfc5960a0284cf7428` (`AGPL-3.0-or-later` via `module.json`; missing `LICENSE` file)
- `cryals/space-web-kit` `main`: `999c45910fb98381a19360d04666d2ecb1446fd3` (`MIT`)
- `google-gemini/demolab` `main`: `19edd061dae1c4d792928177b7b8a16f0de8e7b6` (`Apache-2.0`)
- Container images:
  - `humhub/humhub:1.19.6@sha256:c73f024bfa5841d018a29fb50caf3ee60c1da74fbaf32e21159ea8165e3af8a4` (matches build `1.19.6-20261218064116-52e49db`)
  - `mariadb:11.8@sha256:2b25eed044d8a905fc485627cd479a424b44561ae5f5a39b63cc3e89edbb20d8`
  - `redis:7.4-alpine@sha256:7f7d30b7fdd09467bac58198a1f166dd69789d348d4fe859cccb20e0cf287fbe`
  - `axllent/mailpit:v1.35.1@sha256:1f1a10999bb1ff72519f4d2693b1e08d878dd90f3beeb6abb5ecf1889f960721`

---

## 3. Executed Pull Requests, Commands & Verification Evidence

All work after repository bootstrap was delivered via small, single-purpose Pull Requests merged one by one via Squash and Merge after waiting for green GitHub Actions CI.

### `ss14-art/s-s-s-docs` History
- Base (`ad12b08`): MkDocs Material config, PR template, strict PR CI, and GitHub Pages CD.
- PR #1 (`FixDocsCi` -> `6296954`): Fixed `pip --no-cache-dir` vs `cache: pip`; GitHub Pages deployed (`51812244059`, 32 s).
- PR #2 (`UpstreamLock` -> `469b1be`): `UPSTREAM_LOCK.md`, `upstream-lock.json`, `SKILLS_EVALUATION.md`, `ADR-001`, `ADR-002` (CI `51814384950`).
- PR #3 (`HumHubMap` -> `da1185c`): `HUMHUB_MAP.md`, `FEATURE_MATRIX.md`, `PERMISSIONS.md` (CI `51814735718`).
- PR #4 (`SwkInventory` -> `7a0d898`): `SWK_INVENTORY.md`, `ASSET_REGISTER.csv`, `ASSET_REGISTER.md`, 8 embedded PNG screenshots (CI `51815058461`).
- PR #5 (`BacklogThreatModel` -> `2a42764`): `REQUIREMENTS.md`, `THREAT_MODEL.md`, `OWNER_DECISIONS.md` (CI `51815352514`).
- PR #6 (`InitHandoff`): This handoff, final `STATUS.md`, and config doc sync (`HUMHUB_CONFIG__MODULES__ADMIN__ALLOW_USER_IMPERSONATE=false`).

### `ss14-art/s-s-s` History
- Base (`1a00120`): Base layout, preserved `assets/*`, optional `docs` submodule, PR template, `scripts/check_repo.py`, `ci.yml` (CI `51812062356`).
- PR #1 (`LocalStack` -> `470bd15`): Digest-pinned `compose.yaml`, `.env.example`, `infra/`, `scripts/sss-dev.{sh,ps1}`, and live Linux CI Docker smoke test (CI `51816860702` **PASS** in 1m 14s).
- PR #2 (`DiagModule` -> `37e9cfb`): Minimal loadable `modules/sss-diagnostics/` (`sss-diag/health`, `IntegrityController` hook, RU/EN i18n) + `themes/.gitkeep` (CI `51817650595` **PASS** in 1m 13s).
- PR #3 (`SwkArtifacts` -> `112f872`): 10 verified headless screenshots in `artifacts/01/swk/` + `scripts/capture-swk-screenshots.mjs` (CI `51817992870` **PASS**).
- PR #4 (`ProjectSkills` -> `16b9eb9`): All 9 project skills in `.agents/skills/` + index + frontmatter validator (CI `51818475701` **PASS**).
- PR #5 (`AddDemoLab`): Pinned `google-gemini/demolab` workspace plugin submodule at `.agents/plugins/demolab`.

### Key Commands & Observed Results

| Check | Exact Command | Environment | Result |
| --- | --- | --- | --- |
| Repo hygiene, secrets, JSON/YAML/CSV & 9 skills frontmatter | `python scripts/check_repo.py` | Local Windows + Linux CI | `PASS` |
| Static Compose interpolation & schema check | `docker compose --env-file .env.example -f compose.yaml config --quiet` | Local Windows + Linux CI | `PASS` |
| Docs strict build & public-repo hygiene check | `mkdocs build --strict --site-dir site` | Local Windows + Linux CI | `PASS` |
| SWK isolated install, typecheck & Vite production build | `pnpm install --frozen-lockfile && npm run build` | Local Windows (isolated scratch copy) | `PASS` (82 modules, 7.14 s) |
| SWK silent headless screenshot capture (10 views) | `node scripts/capture-swk-screenshots.mjs ...` | Local Windows (`chrome-headless-shell`) | `PASS` (0 console errors) |
| Live HumHub `v1.19.6` stack health, headless install, HTTP 200, Caddy `/uploads/file/*` 403, MariaDB, migrations, Redis cache/queue, `cron/run`, Mailpit SMTP delivery, PHP 8.4 `php -l`, `module/enable sss-diagnostics`, `sss-diag/health --json=1`, RU i18n & `integrity/run` | `bash scripts/sss-dev.sh up && bash scripts/sss-dev.sh bootstrap-cli && bash scripts/sss-dev.sh smoke-test` | **Linux CI (`ubuntu-24.04`)** (`51817650595`) | **`PASS`** (1m 13s) |
| Live Docker container startup & smoke test on local Windows host | `scripts/sss-dev.ps1 -Action up` | Local Windows workstation | **`BLOCKED`** (Docker Engine unavailable due to virtualization restriction) |
| Live browser E2E smoke test against running HumHub UI | Playwright/CDP against `http://127.0.0.1:8080` | Local Windows | **`BLOCKED`** (requires live local HumHub or Stage 02 CI E2E job) |
| Live backup & restore drill | `scripts/sss-dev.sh backup` + restore | Deferred to Stage 04 RC | **`NOT_RUN`** (tagged `UNVERIFIED` in `sss-release-ops`) |

---

## 4. Key Architectural Decisions & Discoveries

1. **ADR-001 & ADR-002**: Single all-in-one `humhub/humhub:1.19.6` container (built-in FrankenPHP, cron, queue worker, local Mercure — no duplicate schedulers), Redis strictly for `cache` + `queue` (sessions stay in MariaDB `user_http_session`), loopback-only host ports (`127.0.0.1:8080`, `127.0.0.1:8025`), `HUMHUB_CONFIG__MODULES__USER__INCLUDE_EMAIL_IN_SEARCH=false`, `HUMHUB_CONFIG__MODULES__ADMIN__ALLOW_USER_IMPERSONATE=false`.
2. **Real upstream security/ACL issues caught before writing MVP code**:
   - `ACL-01`: Guest enumeration of `VISIBILITY_REGISTERED_ONLY` Spaces via `/space/spaces` and `/meta-search`.
   - `MOD-01..03`: Severe conflict-of-interest & over-permission bugs in `humhub/reportcontent` `v1.3.1` (do not deploy unmodified).
   - `AUTH-01`: Lazy session eviction on user disable and surviving sessions after password reset.
   - `PROFILE-01`: `InitialData::bootstrap()` forces `firstname`/`lastname` required at signup.
3. **SWK discoveries for Stage 03**:
   - 4 real semantic themes (2x2 `nanotrasen`/`ss14-system` x `dark`/`light`) + 2 geometry modes (`nano` Chamfer / `tgui` Sharp).
   - `material-symbols-sharp.woff2` is **3.56 MB** (must subset or inline SVG); `JetBrains Mono` needs weight `700` added; 3 `prefers-reduced-motion` defects and `50..100` z-index collision with Bootstrap `1020..1080` must be fixed.
   - Owner logo white `"SPACE"` letters disappear on light surfaces (`10-brand-logos-contrast.png`) and SS14 PR #44473 `attribution.yml` attributes copyright to `AftrLite` (submitted by `Errant-4`).

---

## 5. Action List for Stage 02 (`02-mvp`)

1. **Confirm Owner Decisions blocking Stage 02**: Resolve `OD-06` (guest visibility boundaries & DM email body redaction) in [OWNER_DECISIONS.md](../OWNER_DECISIONS.md).
2. **Configure pseudonymous registration & PII cleanup (`AUTH-01`, `PROFILE-01`, `PROFILE-02`)**: Override `firstname`/`lastname` requirement, set handle-based `displayNameFormat`, hide/disable default PII profile fields, add optional unverified SS13/SS14 community fields.
3. **Install pinned `humhub/mail` `v3.4.8` (`DM-01`)** and harden DM reply rate limits & email excerpt redaction (`DM-02`).
4. **Build core SSS security & moderation extensions (`AUTH-02`, `AUTH-03`, `REPORT-01`, `MOD-01`, `SEC-01`)**:
   - Immediate `user_http_session` deletion + `auth_key` rotation on deactivation and password reset.
   - Guest `Space::VISIBILITY_ALL` guard fixing `ACL-01` across `/space/spaces` and `/meta-search`.
   - Custom `sss-moderation` queue fixing `MOD-01..03` COI bugs, adding User/Space/DM reporting, immutable `sss_mod_audit_log`, and v1.19 `GateManager` `SanctionGate` appeal flow.
   - Redis-backed per-user/IP rate limits on registration, posts, comments, reports, uploads, and DM replies.
5. **Add automated positive + negative ACL & browser E2E suite in Linux CI (`sss-e2e-qa`)**: Run headless Chromium smoke + negative ACL tests directly inside GitHub Actions `ubuntu-24.04` right after `bootstrap-cli`.
6. **Do NOT redesign UI or start SWK theme implementation in Stage 02** (reserved for Stage 03).
