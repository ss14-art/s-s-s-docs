# Access Control, Privacy & Security Boundaries (`PERMISSIONS.md`)

> Audited sources: HumHub CE `v1.19.6` (`52e49dba`), `humhub-docker` (`3ad732ed`), `humhub-mail` `v3.4.8` (`8d38a0f5`), `humhub-reportcontent` `v1.3.1` (`94a99345`).

Server-side access control is mandatory across every surface (streams, profiles, Spaces, search, files, previews, notifications, caches, and direct URLs). Never rely on UI visibility toggles alone.

## Stage 04 RC Access Control, Sanction & Hardening Extensions

In Stage 04 (`1.0.0-rc.1`, CI run [`51984187642`](https://github.com/ss14-art/s-s-s/actions/runs/51984187642)), the Stage 02 access model is extended with full moderation roles, live UTC sanctions, self-scoped privacy tools, and strict HTTP security boundaries:

| Operation / Surface | Guest | Registered User | Muted User (`global_mute`) | Space-Restricted User (`space_restrict`) | Suspended / Deactivated User (`temp_suspend` / `perm_ban`) | Space Moderator | Global Moderator | Appeal Reviewer (`ReviewAppeals`) | Audit Viewer (`ViewAuditLog`) | Superadmin |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Read explicitly public pages | Yes | Yes | Yes | Yes | Anonymous only (sessions revoked) | Yes | Yes | Yes | Yes | Yes |
| Publish / comment / like / upload / DM | No | Per ACL | **Denied (`403`)** | **Denied (`403`)** in restricted Space only | **Denied** (cannot hold session) | Per ACL | Per ACL | Per ACL | Per ACL | Per ACL |
| Submit `DM-03` single-message report | No | Participants only (other sender's message) | Allowed | Allowed | No | Participants only | Participants only | Participants only | Participants only | Participants only |
| Inspect `DM-03` single-message excerpt (`/sss-moderation/case/evidence`) | No (`401`) | No (`403`) | No (`403`) | No (`403`) | No | **Denied (`403`)** | **Yes** (global scope, audited `evidence_read`, 30d UTC TTL) | Yes if assigned appeal | No (`403`) | Yes (audited) |
| Claim / decide local Space case (`dismiss`, `hide`, `remove`, `space_restrict`) | No | No | No | No | No | Own Space non-escalated cases | Global cases | No | No | Yes |
| Apply global sanctions (`warn`, `mute`, `suspend`, `deactivate`) | No | No | No | No | No | No | Requires `SanctionAccounts` | No | No | Yes (cannot target sysadmins) |
| Submit appeal | No | Own resolved non-dismiss case (`/case/mine`) | Own case (`/case/mine`) | Own case (`/case/mine`) | **Yes** via TOTP-verified `/sss-moderation/appeal/index` (no session opened) | Own case | Own case | Own case | Own case | N/A |
| Decide appeal (`upheld` / `overturned`) | No | No | No | No | No | No | **Denied (`403`)** on own decisions or without `ReviewAppeals` | **Yes** (must NOT be subject, reporter, linked reporter, or original decider) | No | Yes (unless involved/original decider) |
| View / export sanitized audit log (`/sss-moderation/audit/*`) | No | No | No | No | No | No (`403`) | No (`403` without `ViewAuditLog`) | No (`403`) | **Yes** (read-only; omits reporter details & DM excerpts) | Yes |
| Export own personal data (`/sss-social/privacy/export`) | No | Password + fresh TOTP (3/h, `no-store`, self-only) | Allowed | Allowed | No | Self only | Self only | Self only | Self only | Self only |
| Delete own account (`/user/account/delete`) | No | Password; blocked while owning any Space until transferred | Allowed | Allowed | No | Self only | Self only | Self only | Self only | Self only |
| Access web Marketplace (`/marketplace/browse/index`) | No | No | No | No | No | No | No | No | No | **Disabled in `infra/humhub/web.php`** (CLI-only module management) |

### Distinction Between Mute and Ban (`MOD-RC`)
- **Mute (`global_mute` / `space_restrict`):** User keeps their authenticated session and may read any surface their ACL permits, submit appeals, and export/delete their account, but server-side `Sanction::enforceWrite()` rejects write actions (`Post`, `Comment`, `Like`, `FileUpload`, `Space`, `Friendship`, `Follow`, `MessageEntry`, `CreateMessage`, `ReplyForm`, `InviteParticipantForm`) with HTTP `403`.
- **Ban / Suspension (`temp_suspend` / `perm_ban`):** Sets `user.status = User::STATUS_DEACTIVATED`, immediately deletes all `user_http_session` rows and rotates `auth_key`, preventing authenticated sessions. Suspended/banned users can still read explicitly public anonymous pages (which require no login) and verify credentials + TOTP at `/sss-moderation/appeal/index` without opening a session.
- **Live UTC Request-Time Expiry:** Both `Sanction::enforceWrite()` and `AuthController` invoke `Sanction::syncUserState()` against UTC `time()` before checking restrictions, so scheduler lag never extends an expired timed mute or temporary suspension, and overlapping active bans prevent premature reactivation.

### Stage 04 Transport, CSP & Maintenance Boundaries
- **Strict Nonce CSP (`infra/humhub/web.php`):** Enforces `default-src 'self'; base-uri 'self'; object-src 'none'; frame-ancestors 'none'; frame-src 'none'; form-action 'self'; connect-src 'self'; font-src 'self' data:; img-src 'self' data: blob:; script-src {{ nonce }} 'self'; style-src 'self' 'unsafe-inline'; worker-src 'self';` alongside `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy`.
- **Authenticated HTML Cache Isolation (`Seo::apply`):** All authenticated HTML responses send `Cache-Control: private, no-store` and `X-Robots-Tag: noindex, nofollow`. Staging (`SSS_NOINDEX=true`) forces `Disallow: /` on `/robots.txt`, empty `/sitemap.xml`, and `X-Robots-Tag: noindex, nofollow` globally. Note: `noindex` is never relied upon as an access control mechanism.
- **Maintenance Gate (`SssMaintenanceGate`):** Registered at `sortOrder = 49` ahead of core `MaintenanceModeGate`; redirects HTML non-admins cleanly to `/sss-access/auth/index` (`HTTP 503` + `Retry-After: 300`), returns `403` JSON for non-HTML clients, exempts `/sss-diagnostics/probe/health`, `web/pwa-service-worker`, and `web/pwa-offline`, and permits `SuperAdmin` TOTP login.

---

## Stage 02 access policy

These rules describe the Stage 02 access policy. The [requirements](REQUIREMENTS.md) track outstanding tests. The findings below retain their Stage 01 identifiers.

| Operation | Guest | Registered user | Private Space member | Space moderator | Global moderator | System administrator |
| --- | --- | --- | --- | --- | --- | --- |
| Read explicitly public content in a public container | Yes | Yes | Yes | Yes | Yes | Yes |
| Read private Space posts and attachments | No | No outside membership | Own Space | Own Space | Membership for files and browsing, reported text only in the review queue | Subject to core private-content settings |
| Publish, comment or like | No | Per object and container ACL | Per ACL | Per ACL | Per ACL | Per ACL |
| Read another person's conversation as a non-participant | No | No | No | No | No | No through ordinary UI |
| Submit a report on a visible target | No | Yes | Yes | Yes | Yes | Yes |
| Decide a local case | No | No | No | Authorized Space only | Review permission | Per permissions |
| Warn or deactivate an account | No | No | No | No | Separate sanction and review permissions | Per permissions |
| Manage system roles | No | No | No | No | No by virtue of review duty | Yes |

**Sign-in and recovery.** [OD-06](OWNER_DECISIONS.md) requires username, password and app-generated TOTP. An existing account first presents the correct password to begin enrollment. A six-digit code must be verified before an authenticated session starts. Pending enrollment lasts ten minutes. The verifier allows one adjacent time step and records the last accepted step. The server stores an encrypted enrolled secret and eight recovery-code digests. Preserve the separate `SSS_FACTOR_KEY` across restarts and restores. Never put it in a report or commit.

- Password reset requires a current authenticator code and an unused recovery code.
- Device replacement requires the password, an unused recovery code and a code from the new authenticator. It rotates recovery codes and revokes existing sessions.
- No email fallback exists. Loss of both proof methods has no self-service path.
- Across access forms, Redis tracks at most 80 POST attempts per IP and 12 per normalized name per fixed five-minute window. Signup has an additional eight-attempt IP limit.

**Visibility and contact.** The directory, container, item and file each have a separate permission boundary. Guests can browse public Spaces and profiles set explicitly to public. Members-only Spaces may support membership requests, while hidden Spaces use invitations. Public discovery does not expose a private post. A block stops new contact. Public content remains accessible to anonymous readers. Removing a block does not restore friendship. Existing Messenger history depends on conversation membership. Sending, editing and inviting require active participants and pairwise friendship.

**Media.** Default request limits allow four images, counting uploads and references. Per-image ceilings are 8 MiB, 4,096 pixels on either side and 12 million pixels. GD re-encodes JPEG and PNG without preserving metadata or automatically correcting EXIF orientation. The request limit does not cap accumulated attachments across multiple edits. Avatars and banners use core public asset routes. Keep private media in permission-checked attachments.

**Review scope.** The `sss-moderation` module accepts a visible post, comment, profile or Space. A reporter may submit up to ten cases per hour with a listed reason and at most 500 characters of explanation. A matching open case or one filed by that reporter in the past 24 hours prevents another submission. No private message is a supported target.

- The queue excludes the subject and reporter from review. Space staff need membership, a privileged role and `ManageContent`. Staff cases, profile targets, Space targets and items outside a Space go to global reviewers. The local queue also excludes newly promoted staff cases.
- `ManageModerationQueue` permits reviewing the reported item. The open case can show its text even if the reviewer cannot browse the surrounding Space. The ordinary object link still depends on visibility. `SanctionAccounts` is additionally required for account warnings and deactivation. System administrators cannot be sanctioned through this workflow.
- Decisions require a reason and a locked, unresolved case. The application appends successful submissions and decisions to `sss_mod_audit_log` with UTC time, actor, scope, target, reason and result. The reporter sees status. The subject sees the action and reason without the reporter's identity. Free-text explanations are visible to eligible reviewers.
- Administrators with host or database access can read stored data, including plaintext conversations, and can alter audit storage. Ordinary moderator permissions do not convey that operator access. Emergency access controls, retention and fuller audit coverage remain RC work.

## Upstream access matrix before SSS extensions

| Surface / Resource | Guest (`allowGuestAccess=1`) | Registered Member | Mutual Friend | Space Member | Space Mod / Admin | System Admin | Verified Enforcement Symbol |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Public Space (`VISIBILITY_ALL`) + Public Post** | Read | Read | Read | Read / Write | Manage Space | Admin | `SpaceController::beforeAction`, `Content::canView` |
| **Registered Space (`VISIBILITY_REGISTERED_ONLY`)** | **401 on page** *(BUG: listed in `/space/spaces` & MetaSearch!)* | Read public posts | Read public posts | Read/Write private & public | Manage Space | Admin | `SpaceController`, `ActiveQuerySpace::visible` (gap!) |
| **Private Space (`VISIBILITY_NONE`)** | 401 / 404 | 404 (hidden) | 404 (hidden) | Read/Write private posts only | Manage Space | Shell visible; private posts hidden unless `globalAdminCanAccessPrivateContent=1` | `SpaceController::beforeAction:71-81`, `Content::canAccessPrivateContent` |
| **User Profile (`VISIBILITY_ALL`) + Public Post** | Read | Read | Read | N/A | N/A | Admin | `ProfileController::beforeAction`, `Content::canView` |
| **User Profile Private Post (`Content::VISIBILITY_PRIVATE`)** | Denied | Denied | **Read** (when `friendship` ON) | N/A | N/A | Denied unless `canManageAllContent` | `User::canAccessPrivateContent` (`Friendship::STATE_FRIENDS`) |
| **User Profile (`VISIBILITY_HIDDEN`)** | 401 | Hidden in People/Search *(direct `/u/<name>` still reachable!)* | Direct URL reachable | N/A | N/A | Reachable | `ActiveQueryUser::visible`, `ProfileController` |
| **People Directory (`/people`)** | 401 (`RULE_LOGGED_IN_ONLY`) | Allowed (`PeopleAccess`) | Allowed | Allowed | Allowed | Allowed | `PeopleController::getAccessRules` |
| **File Attachment (`/file/file/download`)** | Only if `File::canView(null)` | Only if `File::canView($user)` | Same + private profile files | Space private files | Space files | Per `canView` | `DownloadAction::loadFile` + `File::canView` (`Cache-Control: private`) |
| **Direct `/uploads/file/*` HTTP URL** | **403 Blocked by Caddy** | **403 Blocked by Caddy** | **403** | **403** | **403** | **403** | `humhub-docker/docker-entrypoint.sh:69` (`X-Accel-Redirect`) |
| **Avatars / Banners (`/asset-image`)** | **Public (unauthenticated)** | Public | Public | Public | Public | Public | `AssetImageController` (never store private media here) |
| **Messenger DMs & Attachments (`humhub-mail`)** | 401 | Participants only (`RULE_DENY_IMPERSONATED`) | Participants only (`SendMail` allows friends-only) | N/A | N/A | Cannot read non-participant DMs via UI (DB plaintext; disable impersonation) | `MailController::getAccessRules`, `MessageEntry::canView` |
| **Report Queue (`humhub-reportcontent` v1.3.1)** | 401 | Submit only | Submit only | Submit only | Space queue *(BUG: sees `system_admin_only`!)* | Global queue *(BUG: delegated `ManageSettings` too!)* | `ReportController`, `SpaceAdminController`, `AdminController` |

---

## Stage 01 findings and Stage 02 responses

### High Severity Findings

1. **`ACL-01` — Guest Disclosure of `Space::VISIBILITY_REGISTERED_ONLY` Spaces**:
   - **Evidence**: `modules/space/controllers/SpacesController.php:14` imports `SpaceDirectoryAccess` without attaching it in `getAccessRules()`; `modules/space/components/ActiveQuerySpace.php:68-70` filters guests only by `space.visibility != Space::VISIBILITY_NONE`.
   - **Impact**: With `allowGuestAccess=1`, guests can list and search all `VISIBILITY_REGISTERED_ONLY` Spaces (names, descriptions, tags, member counts) via `/space/spaces` and `POST /meta-search`.
   - **SSS Mitigation (Stage 02)**: `sss-social` filters visibility queries and rejects nonpublic guest containers. Verify both directory and MetaSearch result paths.

2. **`MOD-01` — `reportcontent` Comment Conflict-of-Interest Bypass**:
   - **Evidence**: `humhub-reportcontent/models/ReportContent.php:105-111` checks `$contentContainer->getMembership($content->created_by)` (the parent post author) instead of `$comment->created_by`.
   - **Impact**: Reporting an abusive comment by a Space Admin/Moderator on a regular member's post does **not** set `system_admin_only = true` and routes it to the accused moderator's own Space queue.
   - **SSS Mitigation (Stage 02/04)**: The local `sss-moderation` module checks the reported author in `Target::escalate`. Report Content remains disabled.

3. **`MOD-02` — `reportcontent` Space Queue Leaks `system_admin_only` Reports & Reporter Identity**:
   - **Evidence**: `humhub-reportcontent/components/ActiveQueryReportContent.php:27-30` omits `system_admin_only = 0` and only filters `content.created_by != $user->id`. `ReportContent::canDelete()` (`models/ReportContent.php:185-208`) lacks self-recusal and lets any `ManageContent` holder dismiss reports via `/reportcontent/report/appropriate`.
   - **Impact**: Escalated staff reports and reporter identities leak into Space moderation views; accused staff can see/dismiss reports on their own comments.
   - **SSS Mitigation (Stage 02/04)**: `Scope::queue` excludes global-only cases from local queues and enforces recusal on reads and decisions.

4. **`MOD-03` — Delegated `ManageSettings` Access to Global Report Queue**:
   - **Evidence**: `humhub-reportcontent/controllers/AdminController` extends `humhub\modules\admin\components\Controller`, which sets `$adminOnly = false` for non-core modules (`admin/components/Controller.php:50-73`) and checks only `ManageSettings`.
   - **Impact**: Any user granted `ManageSettings` can read 200-char excerpts and reporter identities from reports inside private (`VISIBILITY_NONE`) Spaces.
   - **SSS Mitigation (Stage 02/04)**: `Scope::global` checks `ManageModerationQueue` independently of general settings.

### Medium Severity Findings

5. **`PRIV-01` — Email Address Enumeration via User Search (Default ON)**:
   - **Evidence**: `modules/user/Module.php:170` sets `$includeEmailInSearch = true`; `ActiveQueryUser::getSearchableFields()` queries `user.email` even though `email_virtual` profile field has `visible = 0`.
   - **SSS Mitigation (Stage 01 — Applied in Compose)**: Compose sets `HUMHUB_CONFIG__MODULES__USER__INCLUDE_EMAIL_IN_SEARCH=false`.

6. **`PRIV-02` — MetaSearch `UserSearchProvider` Bypasses `PeopleAccess` / Guest Lock**:
   - **Evidence**: `MetaSearchController` uses `StrictAccess` and `MetaSearchWidget` unconditionally registers `UserSearchProvider`, allowing guests (when `allowGuestAccess=1`) or users without `PeopleAccess` to search `VISIBILITY_ALL` users via `POST /meta-search`.
   - **SSS Mitigation (Stage 02)**: The owner permits guests to discover explicitly public profiles. Check registered-only and hidden profiles across direct and search routes.

7. **`AUTH-01` — Lazy Session Eviction on User Disable & Surviving Sessions on Password Reset**:
   - **Evidence**: `admin/controllers/UserController::actionDisable()` updates `user.status = 0` without deleting `user_http_session` or rotating `auth_key`. `Password::afterSave()` (`modules/user/models/Password.php:245-252`) rotates `auth_key` but leaves other active `user_http_session` rows live until `defaultUserIdleTimeoutSec` (`14400`s = 4 hours). Open Mercure SSE subscriber JWTs carry a 6-hour `exp` (`MercurePushDriver.php:132`). `AuthController::actionGetSessionUserJson()` and `User::findIdentityByAccessToken()` do not check `STATUS_ENABLED`.
   - **SSS Mitigation (Stage 02)**: `sss-social` deletes sessions after password writes or deactivation. Core rotates the password auth key. The status listener rotates it on deactivation. Open Mercure subscriptions require separate verification.

8. **`DM-01` — Messenger Non-E2EE Plaintext Storage, Email Excerpts & Impersonation Gap**:
   - **Evidence**: `humhub-mail` stores messages plaintext in MariaDB and sends full HTML body + non-expiring file JWTs in email notifications (`MessageNotification::sendMail()`). `DownloadAction` lacks `RULE_DENY_IMPERSONATED`, while core `Impersonation::$allowPrivateContentAccess` defaults to `true`.
   - **SSS Mitigation (Stage 01/02)**: Compose disables impersonation, activity email summaries and outbound transport. The access module disables MailTarget. These settings do not provide end-to-end encryption.

9. **`FILE-01` — Non-Expiring Email Download JWTs & `File::canView()` Fail-Open Default**:
   - **Evidence**: `DownloadAction::generateDownloadToken()` issues HS256 JWTs (`iss: 'dld-token-v1'`) without an `exp` claim (though 1.19.6 verifies `STATUS_ENABLED`). `File::canView()` (`modules/file/models/File.php:316`) returns `true` for attached models that do not implement `ViewableInterface` or inherit `ContentActiveRecord`.
   - **SSS Mitigation**: `sss-media` rechecks file visibility in download and preview controllers and rejects unrecognized private owner types. Models accepting attachments must implement the appropriate permission interface.

10. **`SEC-01` — Permissive Default CSP & Session-Scoped Nonce**:
    - **Evidence**: `protected/humhub/config/web.php:121` defaults `script-src {{ nonce }} 'self' https://* http://* * 'unsafe-inline'`, `object-src 'self'`, omits `base-uri`/`frame-ancestors`, and reuses a session-scoped nonce (`web/Events.php:52`).
    - **SSS Mitigation (Stage 04 — Applied in PR #43, Verified in `R08`/`R11`):** `infra/humhub/web.php` (mounted read-only at `/data/config/web.php`) enforces wildcard-free nonce CSP (`script-src {{ nonce }} 'self'`, `object-src 'none'`, `base-uri 'self'`, `frame-ancestors 'none'`) with zero CSP console errors across all `E01–E15`, `V01–V08`, and `R01–R12` flows (`51984187642`).

### Low / Informational Findings

11. **`PRIV-03` — Default PII Profile Fields & `FollowedUsersList` Hidden-User Leak**:
    - `InitialData.php` creates `street`, `zip`, `city`, `country`, `state`, `birthday`, `phone_*` with `visible=1` and `searchable=1`; `ProfileController::actionFollowedUsersList()` omits `->visible()` (can reveal `VISIBILITY_HIDDEN` followed accounts). `sss-social` disables the unused fields at setup and applies visibility filtering in user list widgets.
12. **`NOTIF-01` — Unread Counter Side-Channel, Entry Redirect Disclosure & `Notification::findUnseen()` OR Precedence**:
    - `Notification::findUnseen()` (`Notification.php:281-283`) chains top-level `->orWhere(['IS', 'notification.seen', NULL])`; unread badge counts omit `isSourceViewableBy()` re-checks; and `EntryController::actionIndex()` redirected to the target Space URL even after membership loss, exposing hidden Space slugs in the `302 Location` header.
    - **SSS Mitigation (Stage 02 — Applied in PR #34/#35)**: `sss-social` registers `Access::notificationEntry()` on `EntryController::EVENT_BEFORE_ACTION`, returning `404` without a `Location` header whenever the notification source is no longer viewable, belongs to a hidden Space without current membership, or belongs to a blocked/inactive user (verified in E07). Keep checking `seen` non-null invariants in RC.
13. **`AUTH-02` — Verified 1.19.6 `SafeBaseUrl` & Cookie Posture**:
    - `CVE-2026-158239` (`GHSA-c8w5-f2xj-p92c`) is patched in `v1.19.6` via `SafeBaseUrl::to()` across password reset, invites, email change, and admin approval — **provided DB `baseUrl` is configured accurately** and `TRUSTED_HOSTS` (web config only) never uses `0.0.0.0/0`.
    - Cookies (`PHPSESSID`, `_identity`, `_csrf`) enforce `HttpOnly=true`, `SameSite=Lax`, and automatic `Secure=true` under HTTPS.
