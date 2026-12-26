# Threat Model & Security Plan (`THREAT_MODEL.md`)

> Baseline stage: `02-mvp` | Architecture: HumHub CE `v1.19.6` Modular Monolith (ADR-001, ADR-002)

## 1. Protected Assets

| Asset ID | Asset | Sensitivity | Primary Store |
| --- | --- | --- | --- |
| `A1` | User accounts, password hashes, session records (`user_http_session`), `auth_key`, encrypted TOTP seeds, last accepted step and hashed recovery codes | Critical | MariaDB (`user`, `user_password`, `user_http_session`, `sss_factor`) |
| `A2` | Private Direct Messages (Messenger) and DM attachments | High (Non-E2EE) | MariaDB (`message`, `message_entry`) + `/data/uploads/file/` |
| `A3` | Private Space & Friends-only posts, comments, and uploaded media | High | MariaDB (`content`, `post`, `comment`, `file`) + `/data/uploads/file/` |
| `A4` | Global & Space authorization roles (`owner`, `admin`, `moderator`, `System Admin`) | Critical | MariaDB (`group_user`, `space_membership`, `contentcontainer_permission`) |
| `A5` | Moderation queues, reporter identities, sanction history, and application-level append-only audit log | High | MariaDB (`sss_mod_case`, `sss_mod_audit_log`) |
| `A6` | Database dumps, `/data` backups, `.env` secrets, factor encryption key and signing keys | Critical | Off-webroot backup storage / host env |

## 2. Trust Boundaries

```mermaid
flowchart LR
    subgraph Untrusted["Untrusted Internet / Clients"]
        G["Unauthenticated Guest"]
        U["Authenticated Member"]
        A["Attacker / Raid Bot"]
    end

    subgraph Edge["Trust Boundary 1: Loopback / Reverse Proxy / Caddy"]
        C["Caddy / FrankenPHP (TLS, Rate Limit, 403 /uploads/file/*)"]
    end

    subgraph App["Trust Boundary 2: HumHub App Container (www-data)"]
        H["Yii2 SSR + AccessControl + GateManager"]
        M["Custom SSS Modules (/data/modules-custom)"]
        W["Built-in Scheduler, Queue Worker & Local Mercure"]
    end

    subgraph Internal["Trust Boundary 3: Internal-Only Data Network (No Host Ports)"]
        DB[("MariaDB 11.8 (utf8mb4)")]
        R[("Redis 7.4 (Cache, queue and request counters)")]
    end

    G --> C
    U --> C
    A --> C
    C --> H
    H --> M
    H --> W
    H --> DB
    H --> R
    W --> DB
    W --> R
```

## 3. Threat Actors

1. **T1 — Unauthenticated Scraper / Enumerator**: Probes public endpoints, search, directory APIs, and password reset/login flows to harvest emails, private Space names, or hidden profiles.
2. **T2 — Spammer / Coordinated Raid Group**: Exploits open registration, weak rate limits, or DM creation to flood public Spaces, profiles, comment threads, or user inboxes (common in SS13/SS14 cross-server drama).
3. **T3 — Retaliatory Game-Server Staff / Brigader**: Attempts to leverage game-server admin/ban status, false mass-reporting, or social engineering to silence rivals on SSS.
4. **T4 — Compromised or Abusive Space Moderator / Delegated Admin**: Exploits conflict-of-interest flaws in reporting queues or delegated settings permissions to inspect private reports, identify whistleblowers, or dismiss reports against themselves.
5. **T5 — Compromised User Session / Malicious Uploader**: Reuses stolen cookies, non-expiring file download links, or uploads polyglot/SVG/HTML files seeking stored XSS or private data exfiltration.
6. **T6 — Misconfigured Operator / Supply-Chain Leak**: Accidentally exposes DB/Redis ports, commits `.env`/dumps, sets `TRUSTED_HOSTS=0.0.0.0/0`, or breaks AGPL/CC-BY-SA-4.0 legal obligations.

## 4. Concrete Threat Scenarios & Mitigation Plan

| Scenario ID | Threat & Real Upstream Vector (Stage 01 Verified) | Target Assets | Impact | Concrete Mitigation | Owning Stage |
| --- | --- | --- | --- | --- | --- |
| `TM-01` | **Guest enumeration of registered-only Spaces & user emails** (`ACL-01`, `PRIV-01`: `/space/spaces` & `/meta-search` list `VISIBILITY_REGISTERED_ONLY` Spaces to guests; `includeEmailInSearch=true` by default) | `A1`, `A3` | Medium-High | Pin `INCLUDE_EMAIL_IN_SEARCH=false` in Stage 01 Compose; add guest `Space::VISIBILITY_ALL` guard on directory & `SpaceSearchProvider` + negative tests in Stage 02. | `01` + `02-mvp` |
| `TM-02` | **Moderation COI abuse & whistleblower retaliation** (`MOD-01..03`: `reportcontent` v1.3.1 routes Space mod comments to accused mod, leaks `system_admin_only` reports + reporter identity in Space queue, grants global queue to `ManageSettings`) | `A4`, `A5` | High | Build `sss-moderation` checking actual reported entity author (post vs comment), filtering `system_admin_only=0` in Space queues, enforcing strict author self-recusal, separating moderator role from `ManageSettings`, and logging all actions immutably. | `02-mvp` / `04-rc` |
| `TM-03` | **Coordinated raid / spam flood across posts, comments, invites, DMs** (Core has no `RateLimiter`; `humhub-mail` `userMessageRestriction` is dead un-enforced code) | `A2`, `A3` | High | Limit registration and sign-in by IP and handle. Throttle reports and Messenger writes. Per account per minute, allow 12 posts, 30 comments and 24 image validations. Plan reverse-proxy burst limits; never use text auto-bans (human review + temporary rate-limit/quarantine only). | `02-mvp` / `04-rc` |
| `TM-04` | **Banned/compromised account continues acting after deactivation or password reset** (`AUTH-01`: `actionDisable` leaves `user_http_session` & `auth_key`; password change leaves other sessions live for 4h; Mercure SSE JWT lasts 6h) | `A1`, `A2`, `A3` | High | Attach `User::EVENT_AFTER_UPDATE` + `Password` listeners to delete `user_http_session` rows and rotate `auth_key` immediately; audit `getSessionUserJson` / `findIdentityByAccessToken`; document Mercure SSE TTL reduction. | `02-mvp` |
| `TM-05` | **DM confidentiality breach & covert surveillance risk** (`DM-01`: plaintext MariaDB storage, full DM HTML + non-expiring file JWTs in SMTP emails, `Impersonation::$allowPrivateContentAccess=true` default) | `A2` | High | Pin `HUMHUB_CONFIG__MODULES__ADMIN__ALLOW_USER_IMPERSONATE=false` (disables impersonation entirely; verified in Stage 01 CI); never advertise E2EE; disable email delivery and the Mail target; prohibit covert mass DM inspection by policy and audit logging. | `01` + `02-mvp` |
| `TM-06` | **Direct file access, proxy cache leak, or XSS via uploads / permissive CSP** (`FILE-01`, `SEC-01`: default `script-src *`; `File::canView` returns `true` for non-`ViewableInterface` models; non-expiring email JWTs) | `A1`, `A2`, `A3` | High | Keep Caddy `403 /uploads/file/*` + `X-Accel-Redirect` + v1.19.6 `Cache-Control: private`; enforce strict MIME/extension allowlist (block inline HTML/SVG execution); require `ViewableInterface` on all custom file-bearing models; tighten CSP via report-only then enforce. | `01` + `02-mvp` + `04-rc` |
| `TM-07` | **Cross-server game drama & external authority takeover** (Game-server admins demanding global moderation power or importing game ban lists into SSS) | `A4`, `A5` | High | Hard architectural & policy invariant: game-server roles, ckeys, and game bans NEVER grant SSS authority or trigger automatic SSS sanctions. RC appeals must follow an independent human review path outside any single Space's staff. | All stages |
| `TM-08` | **Host header poisoning / exposed internal services / secret leaks** (`CVE-2026-158239`, exposed DB/Redis ports, leaked `.env` or dumps in Git) | `A1`, `A6` | Critical | Pin HumHub `v1.19.6` (`SafeBaseUrl`) + accurate `baseUrl`; bind only `127.0.0.1` ports locally and never expose DB/Redis publicly; restrict `TRUSTED_HOSTS` strictly in `HUMHUB_WEB_CONFIG`; enforce `scripts/check_repo.py` secret/extension guard in CI on every PR. | `01` + `04-rc` |
| `TM-09` | **Lost device, replay or disclosure during enrollment** | `A1`, `A6` | Critical | Enforce a newer TOTP step with a conditional DB update. Use a single-use backup code with a separate proof for recovery. Keep setup screens, session storage and the factor encryption key out of artifacts. Rehearse key restoration before release. | `02-mvp` / `04-rc` |

## 5. Non-Negotiable Security & Product Invariants

1. **Data minimization**: Basic registration requires no real name, phone number, SS13 ckey, or SS14 account.
2. **Independence from game servers**: Game-server admins hold zero built-in authority on SSS; external game ban lists are never auto-imported.
3. **Human-only moderation decisions**: Technical controls (rate limits, file type validation) prevent abuse mechanics but never replace human judgment on violations, sanctions, or appeals. No AI moderation and no text-based auto-bans.
4. **Independent appeal path**: Every platform sanction shows a clear human-readable reason and routes appeals to reviewers independent of the originating Space or dispute.
5. **No covert DM surveillance**: DMs are never scanned in bulk or accessed covertly by staff; moderation inspects only explicitly reported messages.
