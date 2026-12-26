# Space Station Social Engineering Documentation

Engineering documentation for **Space Station Social (SSS)**, an independent public social network for Space Station 13 and Space Station 14 communities.

## Architecture Baseline

- **Core engine:** HumHub Community Edition `v1.19.6` (PHP 8.2+ / Yii2 SSR, `AGPL-3.0-only`), zero upstream core edits.
- **Design system:** Space Web Kit (`cryals/space-web-kit`, `MIT`) adapted into the HumHub SSR theme `themes/space-station-social/` + `modules/sss-theme/` (zero React runtime).
- **Moderation & legal governance:** Human-led manual moderation (`CR-01`–`CR-08`), scoped queues, transactional locking, timed sanctions, independent appeals, read-only audit separation, and 8 auto-discovered English Markdown legal docs aligned with Republic of Moldova Law No. 195/2024, Law No. 284/2004, and Law No. 230/2022.
- **Authentication & notifications (`OD-06`):** Username + password + mandatory TOTP + 8 single-use recovery codes; native browser notifications only (Email/SMTP disabled via `null://null`).
- **Deployment artifact:** Multi-stage immutable production `Dockerfile` + `compose.prod.yaml` (optional OSI `compose.valkey.override.yaml`).
- **Documentation hosting:** Standalone repository (`ss14-art/s-s-s-docs`) mounted as an optional Git submodule at `docs/` in `ss14-art/s-s-s`.

## Current Stage

- **Active stage:** [05 Release Packaging (`1.0.0-rc.2`)](handoffs/05-release.md).
- **Status:** **`READY_FOR_OWNER_DEPLOYMENT`** (`4d60e53`, CI `52000402172` & `52000402239`) / **`PUBLIC_LAUNCH_BLOCKED`** pending [OWNER_ACTIONS.md](OWNER_ACTIONS.md).
- Key files: [RELEASE_REPORT.md](RELEASE_REPORT.md), [GO_NO_GO.md](GO_NO_GO.md), [PRE_RELEASE_VERIFICATION.md](release/PRE_RELEASE_VERIFICATION.md), [STATUS.md](STATUS.md).
