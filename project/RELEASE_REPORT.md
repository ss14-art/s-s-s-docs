# Release Report (`RELEASE_REPORT.md`)

```text
Product: Space Station Social
Product version: 1.0.0-rc.2
Status: READY_FOR_OWNER_DEPLOYMENT
Git SHA / artifact digest: ss14-art/s-s-s @ 4d60e53c2964adadc1a7f05a5b93eeb72acff959 (changelog eb42ce9f7dcb1d1d7c9ff9d5812689384a29466d) / OCI image sha256:3f46c7987d06715e5d9d5f7cef7a417b66bdd05e65ed9f800a02d475ec034fe6 / source archive sha256:df73d33b9a649cdb66d78d82df4d029af4475eebde313550343f3c7d0a044106
Public URL: NOT_DEPLOYED
Environment / deployment timestamp: Ubuntu 24.04 GitHub Actions CI only (runs 52000402172 & 52000402239, built 2026-12-26T19:58:53Z); production NOT_DEPLOYED (owner deferred server access)
Test report: PASS (CI): repo-hygiene, E01-E15, V01-V08, 21/21 axe-core WCAG 2.2 AA, R01-R12, L01-L15 legal/OG/favicon checks, immutable Dockerfile + compose.prod.yaml zero-mount boot, optional Valkey 8.0 override, npm audit (0), composer audit (0) | BLOCKED: local Windows Docker (host virtualization), staging-full 10k/100k soak (no staging VPS) | NOT_RUN: production L01-L10 (no production host) | UNVERIFIED: external owner refs vk.ru/privacy, vk.ru/terms, reddit.com/ru-ru/policies/privacy-policy
Backup / restore evidence: CI encrypted backup/restore drill (19s RTO, AES-256-CBC PBKDF2 200k, separate SSS_FACTOR_KEY) & canary rollback verified in run 52000402172; artifact bundle manifest sha256:16209ef4110f838df0ee5201c27e76811a04621f1ed5f6480eece180772a8692 (no secrets)
Known limitations / accepted P2: Email/SMTP permanently disabled per OD-06 (mandatory TOTP + 8 recovery codes, browser notifications only); Telegram forwarding deferred; reactions/stories/video hosting/ActivityPub/game-account OAuth/mobile app deferred (P2); MySQL 2-char acronym & Russian stemming deferred (SEARCH-03); local Windows Docker blocked
Owner actions still needed: Provision staging/production VPS, domain, DNS, TLS, offsite backups & alerts (OD-07); confirm legal operator identity, public contacts, final age/NSFW/retention rules & Moldova legal sign-off (OD-04, OD-05); publish AGPL-3.0-only Section 13 Corresponding Source URL (OD-01); confirm SWK/logo notices & Redis vs Valkey 8.0 choice (OD-02, OD-03, OD-08); assign human staff roster (OD-05); run staging-full soak and closed-access production L01-L10; issue written GO approval before tagging 1.0.0 and opening registration
Rollback / operations docs: docs/project/ops/INSTALL.md, docs/project/ops/UPGRADE.md, docs/project/ops/BACKUP_RESTORE.md, docs/project/ops/ROLLBACK.md, docs/project/ops/OPERATIONS.md, docs/project/ops/MODERATOR_GUIDE.md, docs/project/MAINTENANCE_PLAN.md, docs/project/GO_NO_GO.md, docs/project/OWNER_ACTIONS.md, docs/project/DEPLOYMENT_RECORD.md
```
