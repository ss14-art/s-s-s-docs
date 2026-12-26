# Pre-Release Verification (`1.0.0-rc.2`)

Updated `2026-12-26`. All container, browser, accessibility, restore, load, and immutable-image checks ran on Ubuntu 24.04 GitHub Actions CI. Local Windows Docker checks remain `BLOCKED` by host virtualization.

## 1. Verified CI Runs (`ss14-art/s-s-s`)

| PR | Merge SHA | Workflow & Run | Verdict | Covered Scope |
| --- | --- | --- | --- | --- |
| [#49](https://github.com/ss14-art/s-s-s/pull/49) | `1d3c489` | Repository CI [`51994785895`](https://github.com/ss14-art/s-s-s/actions/runs/51994785895) | `PASS` | `modules/sss-moderation/legal/*.md` auto-discovery, `m261226_000400_legal_governance`, `CR-01`–`CR-08`, `child_safety` auto-escalation, unbundled signup checkboxes + `SSS_MIN_AGE`, DSR + copyright intake, global footer `made in 🇲🇩 for 💕!`, `E01–E15`, `V01–V08`, 21/21 `axe-core` WCAG 2.2 AA, `R01–R12`, `L01–L15` |
| [#50](https://github.com/ss14-art/s-s-s/pull/50) | `c463ed2` | Repository CI [`51997842645`](https://github.com/ss14-art/s-s-s/actions/runs/51997842645) | `PASS` | Dynamic `1200×630` PNG OG cards (`/og/<type>/<id>.png`) using SWK `nanotrasen` tokens + bundled `rsms/inter` v4.1 TTFs, deduplicated `og:*` and `twitter:card="summary_large_image"` meta tags, `modules/sss-social/tests/og.php` (6 positive PNG + 16 negative `404` ACL checks) |
| [#51](https://github.com/ss14-art/s-s-s/pull/51) | `95787e8` | Repository CI [`51999058153`](https://github.com/ss14-art/s-s-s/actions/runs/51999058153) | `PASS` | SWK chamfered favicons (`favicon.svg`, `favicon-512.png`, `/favicon.ico`), HumHub `img->icon` override, footer `logo-long.svg` nameplate, sentence-case SWK navigation and guest hero cleanup, 21/21 `axe-core` WCAG 2.2 AA |
| [#52](https://github.com/ss14-art/s-s-s/pull/52) | `4d60e53` | Repository CI [`52000402172`](https://github.com/ss14-art/s-s-s/actions/runs/52000402172) | `PASS` | `repo-hygiene` (`13s`), `rc-verification` (`4m30s`), `docker-smoke-test` (`6m34s`) |
| [#52](https://github.com/ss14-art/s-s-s/pull/52) | `4d60e53` | Docker Release Image [`52000402239`](https://github.com/ss14-art/s-s-s/actions/runs/52000402239) | `PASS` | Multi-stage immutable `Dockerfile` build (`composer:2.11.4` + `humhub/humhub:1.19.6`), `compose.prod.yaml` boot with zero host code mounts, zero `sss-fixtures`, health/integrity, Caddy `403`, gallery `404`, strict nonce CSP, all 9 legal paths + footer + favicons + OG PNGs, restart persistence, optional `compose.valkey.override.yaml` (`valkey/valkey:8.0-alpine`) boot and health |

## 2. Immutable Image & Artifact Checksums (`52000402239`)

| Artifact / Field | Verified Digest / SHA-256 |
| --- | --- |
| Product Version | `1.0.0-rc.2` |
| Built Commit (`52000402239`) | `f1c0081b76e2eedc900b0001d977009e11eee4fd` (merged on `main` as `4d60e53`) |
| Immutable Container Image Digest | `sha256:3f46c7987d06715e5d9d5f7cef7a417b66bdd05e65ed9f800a02d475ec034fe6` |
| `manifest.json` | `16209ef4110f838df0ee5201c27e76811a04621f1ed5f6480eece180772a8692` |
| `sbom.cdx.json` | `340b39f4dd3efac8f3edfb91aaef7817ca0eca5104a70a624220fe4c974119c1` |
| `THIRD_PARTY_NOTICES.txt` | `994e75dc68bf80db278b22207402b7cc6aa1a42ce91b8b07e0d58ad9604ab60c` |
| `sss-1.0.0-rc.2-source.tar.gz` | `df73d33b9a649cdb66d78d82df4d029af4475eebde313550343f3c7d0a044106` |
| `themes/space-station-social/css/sss-swk.min.css` | `6131244f7d64b827afc8e9089920300b343883e7b4ea43a8c4c2b4d33303f518` |
| `themes/space-station-social/js/sss-ui.js` | `949198667a1da07b50a592646c3cd9b60cbf5e44cc08f9f0dfed51945002ffff` |
| `themes/space-station-social/img/favicon.svg` | `253b41aefa5ff52b5899ae4b5fcc6d89700fd2db1d9b5fc76f79d8354abe5fac` |
| `Dockerfile` | `469087fe76e41eb62cefc04091e9dc3f277f12e9f7d3793daa65413517eee89f` |
| `infra/docker/sss-entrypoint.sh` | `4cfb8ab324891742cdcf4da46942318b6e2e732bdbe976789295cbc54868e53c` |
| Legal Markdown Tree (`modules/sss-moderation/legal/*.md`) | `d2333b32aab104072f933186ddf01c3b58ef5a2163a29d61feb904f948611ff4` |

## 3. Dependency & Visual Verification

- `npm audit --prefix themes/swk-build --audit-level=high`: `0` vulnerabilities (CI `52000402172`).
- `composer audit --working-dir=modules/sss-access --locked`: `0` advisories (CI `52000402172`).
- Headless Playwright visual artifacts inspected from CI:
  - OG preview PNGs (`51997842645`): `og-post.png`, `og-home.png`, `og-doc.png` (`1200×630`, SWK `nanotrasen` tokens, Latin + Cyrillic `Inter` v4.1).
  - UI screenshots (`51999058153`): `01-guest-ru-desktop.png`, `03-auth-login-dark.png`, `04-feed-en-desktop.png`, `11-feed-navy-light.png` (21/21 `axe-core` WCAG 2.2 AA, `0` violations).

## 4. Blocked Checks (Not Simulated)

| Check | Status | Reason |
| --- | --- | --- |
| Local Windows Docker builds/runs | `BLOCKED` | Host virtualization unavailable on local Windows workstation. |
| Production `L01–L10` launch smoke | `NOT_RUN` | No production server provisioned yet (`OD-07`). |
| Staging `10k`-user / `100k`-post soak (`--profile staging-full`) | `BLOCKED` | Dedicated staging VPS not yet provisioned (`OD-07`). |
| Owner reference URLs `vk.ru/privacy`, `vk.ru/terms`, `reddit.com/ru-ru/policies/privacy-policy` | `UNVERIFIED` | Unreachable / HTTP `403` during `2026-12-26` audit; recorded in [SOURCES.md](../legal/SOURCES.md). |
