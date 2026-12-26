# Threat Model & Security Plan (`THREAT_MODEL.md`)

> Baseline stage: `04-rc` (`1.0.0-rc.1`, `0bb6db3`) | Architecture: HumHub CE `v1.19.6` Modular Monolith (ADR-001, ADR-002) | Live Review: [SECURITY_REVIEW.md](SECURITY_REVIEW.md)

## 1. Protected Assets

| Asset ID | Asset | Sensitivity | Primary Store |
| --- | --- | --- | --- |
| `A1` | User accounts, password hashes, session records (`user_http_session`), `auth_key`, encrypted TOTP seeds, last accepted step and hashed recovery codes | Critical | MariaDB (`user`, `user_password`, `user_http_session`, `sss_factor`) |
| `A2` | Private Direct Messages (Messenger) and DM attachments | High (Non-E2EE) | MariaDB (`message`, `message_entry`) + `/data/uploads/file/` |
| `A3` | Private Space & Friends-only posts, comments, and uploaded media | High | MariaDB (`content`, `post`, `comment`, `file`) + `/data/uploads/file/` |
| `A4` | Global & Space authorization roles (`owner`, `admin`, `moderator`, `System Admin`) | Critical | MariaDB (`group_user`, `space_membership`, `contentcontainer_permission`) |
| `A5` | Moderation queues, reporter identities, single-item DM evidence excerpts (30d UTC TTL), sanction history, and application-level append-only audit log | High | MariaDB (`sss_mod_case`, `sss_mod_report_link`, `sss_mod_sanction`, `sss_mod_audit_log`) |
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
| `TM-02` | **Moderation COI abuse, double sanctions & whistleblower retaliation** (`MOD-01..03`: `reportcontent` v1.3.1 routes Space mod comments to accused mod, leaks `system_admin_only` reports + reporter identity in Space queue, grants global queue to `ManageSettings`) | `A4`, `A5` | High | **Implemented & verified (`02-mvp` + `04-rc`, `R05`/`R06`):** `sss-moderation` checks actual reported entity author, filters `global_only=0` in Space queues, enforces strict self-recusal, transactional `FOR UPDATE` + optimistic version lock (`409` on race), separates `ManageModerationQueue`, `SanctionAccounts`, `ReviewAppeals` (blocks original decider), and `ViewAuditLog`, and persists denied audit entries outside rolled-back transactions. | `02-mvp` + `04-rc` (`VERIFIED`) |
| `TM-03` | **Coordinated raid / spam flood across posts, comments, invites, DMs, appeals & exports** (Core has no `RateLimiter`; `humhub-mail` `userMessageRestriction` is dead un-enforced code) | `A2`, `A3` | High | **Implemented & verified (`02-mvp` + `04-rc`):** Redis limits on auth/signup, posts (12/min), comments (30/min), images (24/min), DMs, reports (10/hr), appeals (5/day + 40/IP auth), and data exports (3/hr); `infra/proxy/Caddyfile.prod.example` edge hardening; strictly human-led moderation with zero text auto-bans. | `02-mvp` + `04-rc` (`VERIFIED`) |
| `TM-04` | **Banned/suspended/deleted account continues acting after deactivation, suspension, or password reset** (`AUTH-01`: `actionDisable` leaves `user_http_session` & `auth_key`; password change leaves other sessions live for 4h) | `A1`, `A2`, `A3` | High | **Implemented & verified (`02-mvp` + `04-rc`, `E13`/`R05`/`R07`):** Immediate `Session::deleteAll` + `auth_key` rotation on password write, deactivation, `temp_suspend`, `perm_ban`, and `STATUS_SOFT_DELETED`; soft-deletion also purges `sss_factor` and `evidence_excerpt`. Mercure disabled (`HUMHUB_DOCKER__MERCURE_ENABLE=false`). | `02-mvp` + `04-rc` (`VERIFIED`) |
| `TM-05` | **DM confidentiality breach & covert surveillance risk** (`DM-01`: plaintext MariaDB storage, full DM HTML + non-expiring file JWTs in SMTP emails, `Impersonation::$allowPrivateContentAccess=true` default) | `A2` | High | **Implemented & verified (`01` + `02-mvp` + `04-rc`, `E09`/`R05`/`R07`):** Impersonation disabled, outbound mail `null://null`, non-E2EE disclosed, `DM-03` restricts inspection strictly to 1 user-reported message (`<= 1000` chars, 30d TTL, `global_only=1`, audited `evidence_read`), and personal data export excludes other participants' DMs. | `01` + `02-mvp` + `04-rc` (`VERIFIED`) |
| `TM-06` | **Direct file access, SSRF link preview, proxy cache leak, or XSS via uploads / permissive CSP** (`FILE-01`, `SEC-01`: default `script-src *`; `UrlOembed` server-side fetch; `File::canView` fail-open default) | `A1`, `A2`, `A3` | High | **Implemented & verified (`01` + `02-mvp` + `04-rc`, `R04`/`R08`/`R11`):** Caddy `403 /uploads/file/*` + `X-Accel-Redirect`, GD PNG/JPEG re-encode & EXIF strip, `Cache-Control: private, no-store` on downloads and authenticated HTML, `UrlOembed` providers cleared (`0`), and wildcard-free nonce CSP in read-only `infra/humhub/web.php`. | `01` + `02-mvp` + `04-rc` (`VERIFIED`) |
| `TM-07` | **Cross-server game drama & external authority takeover** (Game-server admins demanding global moderation power or importing game ban lists into SSS) | `A4`, `A5` | High | **Architectural & policy invariant (`Independence Charter` published in `/sss-moderation/rules/independence`):** Game-server roles, ckeys, and game bans grant zero authority or sanctions; appeals route strictly to independent `ReviewAppeals` human reviewers. | All stages (`VERIFIED`) |
| `TM-08` | **Host header poisoning, web Marketplace tampering, exposed internal services, or secret leaks** (`CVE-2026-158239`, exposed DB/Redis ports, leaked `.env` or dumps, wildcard `TRUSTED_HOSTS`) | `A1`, `A6` | Critical | **Implemented & verified (`01` + `04-rc`, `R01`/`R08`/`R11`):** Pinned HumHub `v1.19.6` (`SafeBaseUrl`), trusted-`baseUrl` canonicals, `SSS_TRUSTED_HOSTS` rejects `*`/`0.0.0.0/0`/`::/0`, web Marketplace & API disabled, `compose.{staging,prod}.yaml` use `internal: true` DB/Redis network with zero host ports, and CI runs `check_repo.py`, `npm audit`, and `composer audit`. | `01` + `04-rc` (`VERIFIED`) |
| `TM-09` | **Lost TOTP device, replay, or backup key exposure** | `A1`, `A6` | Critical | **Implemented & verified (`02-mvp` + `04-rc`, `E01`/`E02`/`R03`):** Conditional DB step anti-replay, single-use recovery codes, `sss-ops.sh backup` encrypts archives (`AES-256-CBC` PBKDF2 `200k` iters) and excludes `SSS_FACTOR_KEY` (`factor_key_included: false`); clean separate-environment restore with separately supplied `SSS_FACTOR_KEY` verified in `19s` (`R03`). | `02-mvp` + `04-rc` (`VERIFIED`) |

## 5. Non-Negotiable Security & Product Invariants

1. **Data minimization**: Basic registration requires no real name, phone number, SS13 ckey, or SS14 account.
2. **Independence from game servers**: Game-server admins hold zero built-in authority on SSS; external game ban lists are never auto-imported.
3. **Human-only moderation decisions**: Technical controls (rate limits, file type validation) prevent abuse mechanics but never replace human judgment on violations, sanctions, or appeals. No AI moderation and no text-based auto-bans.
4. **Independent appeal path**: Every platform sanction shows a clear human-readable reason and routes appeals to reviewers independent of the originating Space or dispute.
5. **No covert DM surveillance**: DMs are never scanned in bulk or accessed covertly by staff; moderation inspects only explicitly reported messages.
