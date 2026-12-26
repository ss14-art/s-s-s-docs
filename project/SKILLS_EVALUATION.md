# Agent Skills Discovery & Evaluation

> Verified date: `2026-12-26` | Canonical project skill root: `.agents/skills/<skill-name>/SKILL.md`

## Canonical Discovery Path Verification

Per the built-in Antigravity customization specification (`agy-customizations/SKILL.md` and `docs/skills.md`), workspace project skills are discovered hierarchically from `.agents/skills/*/SKILL.md` at the repository root with highest priority over global machine skills (`~/.gemini/config/skills/`).

- **Decision**: Place all Space Station Social project skills exclusively under `.agents/skills/<skill-name>/SKILL.md` inside `ss14-art/s-s-s`. Do not duplicate skills across `.claude/skills/`, `.agent/`, or global user directories.
- **Format**: YAML frontmatter (`name` matching folder name, `description` stating exact trigger conditions) followed by concise operational runbooks verified against pinned checkouts.

## Discovery Audit: Marketplace & Pre-Installed Skills

### Agent Marketplace Search (`search_marketplace`)

Searched across domain keywords: `humhub`, `php`, `yii2`, `docker`, `playwright`, `security`, `scss`, `accessibility`, `design system`.

| Candidate | Source / ID | License / Access | Capability | Decision & Rationale |
| --- | --- | --- | --- | --- |
| PHP / Yii2 / HumHub plugins | Marketplace (`humhub`, `php`, `yii2`) | N/A | **0 results returned** | **None available** — build verified local SSS skills from pinned `v1.19.6` sources. |
| SonarQube | `antigravity-plugins-partners/plugin/sonarqube` | SaaS/Server token required | SAST & code quality MCP | **Rejected** — requires external SonarQube server/account; unnecessary external service for Stage 01. |
| Orca Security / CrowdStrike / Endor Labs / SentinelOne | Partner security plugins | Commercial enterprise SaaS | Cloud/SIEM security MCP | **Rejected** — commercial external services outside SSS monolith scope. |
| Leapwork / Mozark / TestMu AI | Partner QA plugins | Commercial cloud QA | Cloud/mobile test automation | **Rejected** — SSS uses self-hosted Playwright/headless Chromium + GitHub Actions CI. |
| Stitch Design / Subframe / Mobbin | Official/partner design plugins | External SaaS | External design canvases | **Rejected** — SSS uses local MIT-licensed `cryals/space-web-kit` as single design source of truth. |

### Pre-Installed Local / Global Skills Evaluated

| Installed Skill | Location | Relevant Scope | Decision & Rationale |
| --- | --- | --- | --- |
| `playwright` | Global (`~/.gemini/config/skills/playwright`) | Terminal Playwright automation | **Reuse as supplement** alongside SSS-specific `sss-e2e-qa` (no HumHub fixtures or ACL matrices). |
| `security-best-practices` | Global (`~/.agents/skills/security-best-practices`) | Generic language/framework security review | **Reuse as supplement**; does not cover HumHub `Content::canView`, `reportcontent` COI bugs, or AGPL compliance -> authored `sss-social-acl` and `sss-moderation-security`. |
| `web-design-guidelines` / `audit` / `harden` | Global (`~/.agents/skills/`) | Generic web a11y/UX audits | **Reuse as supplement** for Stage 03 QA; does not encode SWK tokens or M3E physics -> authored `sss-swk-design` and `sss-swk-motion`. |
| `migration` / `diagnose-efficiently` / `verify-and-stop` | Global (`~/.gemini/config/skills/`) | Generic process workflows | **Reuse as supplement**; orthogonal to SSS stack-specific operations. |
| `design-taste-frontend` / `gpt-taste` / `high-end-visual-design` | Global (`~/.agents/skills/`) | Opinionated agency aesthetics / GSAP | **Explicitly NOT used for SSS UI** — conflicts with SWK's SS14/TGUI visual grammar and HumHub SSR architecture. |
| `open-bot-*` / `minecraft-*` / `rust-*` / `avalonia-*` | Global | Unrelated projects/ecosystems | **Ignored** — out of scope for PHP/Yii2 HumHub. |

## Custom Project Skills Authored (`.agents/skills/`)

All 9 project skills are derived directly from pinned Stage 01 source code (`humhub v1.19.6`, `humhub-docker`, `mail v3.4.8`, `reportcontent v1.3.1`, `space-web-kit`) and verified via static/CI checks or explicitly tagged where local Windows Docker execution is `BLOCKED`:

| Skill | Responsibility | Verification Basis |
| --- | --- | --- |
| `sss-humhub-core` | Bootstrap, config layering, Content/User/Space model, routing, permissions, extension points | Verified against `humhub` `52e49dba` + `sss-diagnostics` module in CI |
| `sss-humhub-module` | Module skeleton, `config.php`, `Events`, migrations, assets, i18n, PHP lint & CI test | Verified with real loadable `modules/sss-diagnostics/` in Linux CI |
| `sss-social-acl` | Guest mode, visibility boundaries, files, search, notifications, DM & report COI traps | Verified against `humhub` `52e49dba`, `mail` `8d38a0f5`, `reportcontent` `94a99345` |
| `sss-local-dev` | Pinned Compose stack, CLI bootstrap, Mailpit SMTP, Redis cache/queue, backup, safe reset | Static Compose validation locally + live Docker smoke test in GitHub Actions CI (local Windows Docker `BLOCKED`) |
| `sss-swk-design` | 4-theme token matrix, 2 geometry modes, 89-component portability, HumHub CSS isolation | Verified against `space-web-kit` `999c4591` + 10 real headless screenshots |
| `sss-swk-motion` | M3E spatial/effects split, 4 motion profiles, reduced-motion defect fixes, GPU perf budget | Verified against `space-web-kit` `999c4591` SCSS/TS + live Expressive screenshot |
| `sss-e2e-qa` | Headless background browser capture, test accounts, positive/negative ACL smoke tests | Headless background Chromium capture verified on SWK (0 errors); live HumHub E2E marked `UNVERIFIED/BLOCKED` locally until Stage 02 CI/Linux runner |
| `sss-moderation-security` | Human-led moderation, `reportcontent` COI defects, audit log, immediate session revocation | Verified against `humhub` `52e49dba` & `reportcontent` `94a99345` sources |
| `sss-release-ops` | Pinned digest upgrades, immutable Docker image, Valkey override, backup/restore, rollback, secrets hygiene, AGPL §13 compliance | Verified against `humhub-docker` `3ad732ed` and CI `52000402239` |
| `unslop` | Remove AI-slop UI tells (glows, gradients, eyebrows, badge clutter, emoji noise) and AI prose filler across SSS SSR views, OG cards, and docs | Audited upstream `heydamir/unslop` (`86c7e48a`, `CC-BY-4.0`) + `felipebasurto/unslop-ui` (`073666a5`, `MIT`); zero external scripts or network calls; installed at `.agents/skills/unslop/SKILL.md` |

## Installed External Workspace Plugins (Submodules)

| Plugin | Source | Pinned SHA | License | Security Review & Usage Scope |
| --- | --- | --- | --- | --- |
| **Gemini DemoLab** | `https://github.com/google-gemini/demolab` (`.agents/plugins/demolab`) | `19edd061dae1c4d792928177b7b8a16f0de8e7b6` | `Apache-2.0` | **Approved & installed via submodule** (owner requested for future work). Audited full tree: zero `hooks.json`, zero `mcp_config.json`, zero install lifecycle scripts. Bundles `deep-research`, `research-visuals`, `gemini-frontend-design`, `nano-banana-parallax`. Does **not** override the Stage 03 SWK / HumHub SSR visual contract unless explicitly requested. |

## Update Policy

Whenever any commit SHA or image digest in [`upstream-lock.json`](upstream-lock.json) changes:
1. Re-verify affected file paths and symbols in `../sss-reference/`.
2. Update the affected `.agents/skills/<name>/SKILL.md` source SHA header and procedures in the same PR (or immediate follow-up PR).
3. Run `python scripts/check_repo.py` to validate skill frontmatter and paths.
