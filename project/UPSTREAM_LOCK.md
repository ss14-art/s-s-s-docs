# Upstream Lock & Source Verification

> Stage 01 upstream audit on `2026-12-25`, Stage 02–05 runtime and lockfile verification on `2026-12-26` | Machine-readable manifest: [`upstream-lock.json`](upstream-lock.json)

All upstream research checkouts live outside the `ss14-art/s-s-s` repository and runtime tree in `../sss-reference/` (read-only). No floating `latest` image tags are used anywhere in reproducible environments.

## Pinned Git Sources

| Source | Repository URL | Pinned Tag / Branch | Verified Commit SHA | License | Security Review Status |
| --- | --- | --- | --- | --- | --- |
| **HumHub CE** | `https://github.com/humhub/humhub.git` | `v1.19.6` | `52e49dbab8b0bffd2c32f33b68967f446381e1ee` | `AGPL-3.0-only` (dual CE/commercial) | `REVIEWED_WITH_FINDINGS` |
| **HumHub Docker** | `https://github.com/humhub/docker.git` | `main` | `3ad732eda0d5bbc84e68a083ab26b552d34820a8` | `AGPL-3.0-only` | `REVIEWED_WITH_FINDINGS` |
| **HumHub Docs** | `https://github.com/humhub/documentation.git` | `master` | `63e13cac50ae999d5d562ad1af3f47d6c67398be` | Unspecified (All Rights Reserved) | `REFERENCE_ONLY` |
| **Messenger (`mail`)** | `https://github.com/humhub/mail.git` | `v3.4.8` | `8d38a0f5968852f48c4c562615e95b34fef5f04a` | `AGPL-3.0-only` (`docs/LICENCE.md`) | `REVIEWED_WITH_FINDINGS` |
| **Report Content (`reportcontent`)** | `https://github.com/humhub/reportcontent.git` | `v1.3.1` | `94a99345e21ae8ca2073cecfc5960a0284cf7428` | `AGPL-3.0-or-later` (`module.json`) | `REVIEWED_WITH_HIGH_FINDINGS` |
| **Space Web Kit (`SWK`)** | `https://github.com/cryals/space-web-kit.git` | `main` | `999c45910fb98381a19360d04666d2ecb1446fd3` | `MIT` | `REVIEWED_CLEAN` |

### Official Marketplace Mapping Verification

- **Messenger (`mail`)**: Verified directly from `https://marketplace.humhub.com/module/mail/developer` -> `https://github.com/humhub/mail`. `module.json` pins `"humhub": {"minVersion": "1.19", "maxVersion": "1.19"}` — confirmed compatible with `v1.19.6`.
- **Report Content (`reportcontent`)**: Verified directly from `https://marketplace.humhub.com/module/reportcontent/manual` and `/developer` -> `https://github.com/humhub/reportcontent`. `module.json` pins `"humhub": {"minVersion": "1.19"}` — technically compatible with `v1.19.6`, **but** code audit found high-severity conflict-of-interest defects (see [PERMISSIONS.md](PERMISSIONS.md)).

### Runtime vs Source Alignment Proof

The official Docker Hub tag `humhub/humhub:1.19.6` resolves to the identical digest as build tag `humhub/humhub:1.19.6-20261218064116-52e49db`, confirming that the PHP code running inside the container matches the exact audited `humhub/humhub` `v1.19.6` commit (`52e49dbab8b0bffd2c32f33b68967f446381e1ee`).

## Stage 02 module dependencies

The runtime mounts the pinned `modules/mail` Git submodule read-only at `/data/modules-custom/mail`. Initialize it with `git submodule update --init modules/mail` before starting the stack. Messenger provides private conversations. The owner disabled email delivery, SMTP and Mailpit under [OD-06](OWNER_DECISIONS.md). Report Content remains a reference checkout because of the recorded scope and recusal findings. SSS enables `sss-moderation` instead.

`modules/sss-access/composer.lock` pins the following packages for TOTP. Preserve their MIT notices when distributing these dependencies.

| Package | Version | Source commit | License |
| --- | --- | --- | --- |
| `paragonie/constant_time_encoding` | `v3.1.5` | `ceed38ba49d98b85808edfc4f04750ff61eb9739` | MIT |
| `pragmarx/google2fa` | `v9.1.0` | `f00bc788c555adfb6765c437ff3538e59cd88af1` | MIT |

`bash scripts/sss-dev.sh install-deps` uses host Composer or the fallback build image `composer:2.11.4@sha256:e9b7acaf51666397cca0df2e570b7e1bf01a3bb8154737244025b6e215baaa0e`. A pre-existing `vendor/autoload.php` skips installation. Run Composer install against the updated lockfile when upgrading an existing checkout.

## Pinned OCI Container Images

| Service | Image Reference | Pinned Immutable Digest | Published (UTC) | License | Role |
| --- | --- | --- | --- | --- | --- |
| `humhub` | `humhub/humhub:1.19.6` | `sha256:c73f024bfa5841d018a29fb50caf3ee60c1da74fbaf32e21159ea8165e3af8a4` | `2026-12-18` | `AGPL-3.0-only` | App + FrankenPHP (PHP 8.4) + Caddy + cron + queue worker + optional Mercure (disabled) |
| `db` | `mariadb:11.8` | `sha256:2b25eed044d8a905fc485627cd479a424b44561ae5f5a39b63cc3e89edbb20d8` | `2026-12-16` | `GPL-2.0-only` | Primary relational database (`utf8mb4_unicode_ci`, InnoDB) |
| `redis` | `redis:7.4-alpine` | `sha256:7f7d30b7fdd09467bac58198a1f166dd69789d348d4fe859cccb20e0cf287fbe` | `2026-11-12` | `RSALv2 / SSPLv1` | Default cache, queue, and rate counters. Sessions use MariaDB. |
| `redis` (optional override) | `valkey/valkey:8.0-alpine` | `sha256:7b26010f29512ef45b2b99dffe25714d79a9db2e47337b87e2243faef6b5f286` | `2026-12-26` verified | `BSD-3-Clause` | Optional OSI-licensed drop-in (`compose.valkey.override.yaml`, [ADR-003](adr/ADR-003-valkey-evaluation.md)), tested in CI `52000402239`. |

## Bundled Typography Assets (Stage 05 OG Cards)

- `modules/sss-social/assets/fonts/Inter-Regular.ttf`, `Inter-Bold.ttf`, and `OFL-1.1.txt` (`rsms/inter` v4.1 official static TTFs, `SIL-OFL-1.1`, Latin + Cyrillic; see [ASSET_REGISTER.csv](ASSET_REGISTER.csv)).

!!! note "Redis vs Valkey Licensing Note"
    Redis 7.4 uses RSALv2/SSPLv1 (source-available, not OSI open source). Because HumHub connects via pure-PHP `predis/predis v3.8.1` using standard RESP protocol, switching to OSI-licensed `valkey/valkey:8-alpine` for production requires zero PHP changes and is tracked in [OWNER_DECISIONS.md](OWNER_DECISIONS.md).

## Security Advisories Verified (HumHub v1.19.6 & Modules)

### HumHub Core (`v1.19.6`, released `2026-12-17`)
- `GHSA-83xm-rjcp-mm99` (High): Insufficient validation of class names and paths in request parameters — **patched in 1.19.6**.
- `GHSA-hmv7-gw44-5xpw` (Medium): Insufficient permission checks for delegated administration rights — **patched in 1.19.6**.
- `GHSA-c4x7-982j-7625` (Medium): XSS in rich text content and admin views — **patched in 1.19.6**.
- `GHSA-c8w5-f2xj-p92c` / `CVE-2026-158239` (Medium): Host header poisoning in invite/password/email links — **patched in 1.19.6** via `SafeBaseUrl::to()` (requires valid DB `baseUrl`).
- `GHSA-gx8v-44mv-593c` (Low): Information disclosure & resource consumption — **patched in 1.19.6**; file downloads now send `Cache-Control: private, max-age=3600` by default.
- Earlier 1.19 fixes included in 1.19.6: `GHSA-wp2f-p7f6-j3rw` (JS translation path traversal), `GHSA-8fxv-7qxv-3x3r` (menu label XSS), `CVE-2026-115541` (friendship modal XSS), `GHSA-c79c-frv9-3jpr` (delegated admin escalation), `CVE-2026-93769` (profile category XSS).

### Messenger (`humhub/mail` `v3.4.8`)
- `GHSA-hx69-px7q-rf37` (High, `2026-03-05`): Stored XSS in Messenger — **patched prior to v3.4.8**.

### Report Content (`humhub/reportcontent` `v1.3.1`)
- The Stage 01 audit recorded four high-severity conflict-of-interest and authorization defects documented in [PERMISSIONS.md](PERMISSIONS.md).

## License Hygiene & Missing Upstream Notices

1. **`humhub-docs`** has no root `LICENSE` file; treat as All Rights Reserved reference documentation only.
2. **`humhub-mail` v3.4.8** omits a root `LICENSE` file and `license` fields in `module.json`/`composer.json` (AGPL-3.0 text is in `docs/LICENCE.md`). Preserve the AGPL-3.0 text explicitly when bundling.
3. **`humhub-reportcontent` v1.3.1** omits any `LICENSE` file in the repository while `module.json` declares `AGPL-3.0-or-later`. Compatible with `AGPL-3.0-only` when combined; supply AGPL-3.0 text alongside any deployment.
4. **Reproducing reference checkouts**:
   ```bash
   mkdir -p ../sss-reference
   git clone https://github.com/humhub/humhub.git ../sss-reference/humhub && git -C ../sss-reference/humhub checkout 52e49dbab8b0bffd2c32f33b68967f446381e1ee
   git clone https://github.com/humhub/docker.git ../sss-reference/humhub-docker && git -C ../sss-reference/humhub-docker checkout 3ad732eda0d5bbc84e68a083ab26b552d34820a8
   git clone https://github.com/humhub/documentation.git ../sss-reference/humhub-docs && git -C ../sss-reference/humhub-docs checkout 63e13cac50ae999d5d562ad1af3f47d6c67398be
   git clone https://github.com/humhub/mail.git ../sss-reference/humhub-mail && git -C ../sss-reference/humhub-mail checkout 8d38a0f5968852f48c4c562615e95b34fef5f04a
   git clone https://github.com/humhub/reportcontent.git ../sss-reference/humhub-reportcontent && git -C ../sss-reference/humhub-reportcontent checkout 94a99345e21ae8ca2073cecfc5960a0284cf7428
   git clone https://github.com/cryals/space-web-kit.git ../sss-reference/space-web-kit && git -C ../sss-reference/space-web-kit checkout 999c45910fb98381a19360d04666d2ecb1446fd3
   ```
