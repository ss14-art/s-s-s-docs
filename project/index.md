# Space Station Social Engineering Documentation

Welcome to the engineering documentation for **Space Station Social (SSS)** - an independent public social network for Space Station 13 and Space Station 14 players, artists, developers, mappers, roleplayers, and community creators.

## Architecture Baseline

- **Core engine:** HumHub Community Edition `v1.19.6` (PHP 8.2+ / Yii2, SSR lifecycle, `AGPL-3.0-only`), zero upstream core edits.
- **Design system:** Space Web Kit (`cryals/space-web-kit`, `MIT`) adapted into the deterministic HumHub SSR theme `themes/space-station-social/` + `modules/sss-theme/` (zero React runtime).
- **Moderation model:** Human-led manual moderation with scoped queues, transactional claim/decide locking, timed sanctions, independent appeals, and read-only audit separation (no AI moderation, no text-based auto-bans, no game-server ban imports, no covert DM surveillance).
- **Authentication & notifications (`OD-06`):** Username + password + mandatory TOTP + 8 single-use recovery codes; native browser notifications only (no Email/SMTP/Mailpit).
- **Documentation hosting:** Standalone repository (`ss14-art/s-s-s-docs`) mounted as an optional Git submodule at `docs/` in `ss14-art/s-s-s`.

## Current Stage

- **Active stage:** [04 Release Candidate (`1.0.0-rc.1`)](handoffs/04-release-candidate.md) — **Technical candidate verdict: `RC_READY`** on Ubuntu 24.04 CI (`0bb6db3`, run `51984187642`); **Public launch status: `PUBLIC_LAUNCH_BLOCKED`** pending [Owner Decisions](OWNER_DECISIONS.md).
- See [Project Status](STATUS.md), [Release Scope](RELEASE_SCOPE.md), [Security Review](SECURITY_REVIEW.md), and [Load Test Report](LOAD_TEST.md) for verified evidence and remaining launch prerequisites.
