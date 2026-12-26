# Space Station Social Engineering Documentation

Welcome to the engineering documentation for **Space Station Social (SSS)** - an independent public social network for Space Station 13 and Space Station 14 players, artists, developers, mappers, roleplayers, and community creators.

## Architecture Baseline

- **Core engine:** HumHub Community Edition `v1.19.6` (PHP 8.2+ / Yii2, SSR lifecycle, `AGPL-3.0-only`).
- **Design system source:** Space Web Kit (`cryals/space-web-kit`, `MIT`), reserved for Stage 03. Stage 02 uses the stock HumHub theme.
- **Moderation model:** Human-led manual moderation (no AI moderation, no text-based auto-bans, no game-server ban imports, no covert DM surveillance).
- **Documentation hosting:** Standalone repository (`ss14-art/s-s-s-docs`) mounted as an optional Git submodule at `docs/` in `ss14-art/s-s-s`.

## Current Stage

- **Active stage:** [02 MVP](handoffs/02-mvp.md) with the [standard HumHub UI](UI_INVENTORY.md), mandatory authenticator codes and in-browser notifications.
- See [Project Status](STATUS.md) for gate results and remaining work.
