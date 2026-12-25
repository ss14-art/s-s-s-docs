# Space Station Social Engineering Documentation

Welcome to the engineering documentation for **Space Station Social (SSS)** - an independent public social network for Space Station 13 and Space Station 14 players, artists, developers, mappers, roleplayers, and community creators.

## Architecture Baseline

- **Core engine:** HumHub Community Edition `v1.19.6` (PHP 8.2+ / Yii2, SSR lifecycle, `AGPL-3.0-only`).
- **Design system source:** Space Web Kit (`cryals/space-web-kit`, `MIT`), adapted into a HumHub SSR theme without rewriting the frontend as an SPA.
- **Moderation model:** Human-led manual moderation (no AI moderation, no text-based auto-bans, no game-server ban imports, no covert DM surveillance).
- **Documentation hosting:** Standalone repository (`ss14-art/s-s-s-docs`) mounted as an optional Git submodule at `docs/` in `ss14-art/s-s-s`.

## Current Stage

- **Active stage:** `01-initialization` (reconnaissance, upstream analysis, SWK inventory, reproducible local stack, project skills, backlog, and threat model).
- See [Project Status](STATUS.md) for live stage tracking and gate verification results.
