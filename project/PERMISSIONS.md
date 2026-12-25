# Access Control, Privacy & Security Boundaries (`PERMISSIONS.md`)

> Audited sources: HumHub CE `v1.19.6` (`52e49dba`), `humhub-docker` (`3ad732ed`), `humhub-mail` `v3.4.8` (`8d38a0f5`), `humhub-reportcontent` `v1.3.1` (`94a99345`).

Server-side access control is mandatory across every surface (streams, profiles, Spaces, search, files, previews, notifications, caches, and direct URLs). Never rely on UI visibility toggles alone.

## Role x Surface ACL Matrix (HumHub v1.19.6 Baseline + SSS Target)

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

## Verified Security & Privacy Findings Requiring SSS Mitigations

### High Severity Findings

1. **`ACL-01` — Guest Disclosure of `Space::VISIBILITY_REGISTERED_ONLY` Spaces**:
   - **Evidence**: `modules/space/controllers/SpacesController.php:14` imports `SpaceDirectoryAccess` without attaching it in `getAccessRules()`; `modules/space/components/ActiveQuerySpace.php:68-70` filters guests only by `space.visibility != Space::VISIBILITY_NONE`.
   - **Impact**: With `allowGuestAccess=1`, guests can list and search all `VISIBILITY_REGISTERED_ONLY` Spaces (names, descriptions, tags, member counts) via `/space/spaces` and `POST /meta-search`.
   - **SSS Mitigation (Stage 02)**: Enforce guest-only `Space::VISIBILITY_ALL` filtering on both the Space directory query and `SpaceSearchProvider` via custom SSS ACL module, plus negative E2E/functional tests.

2. **`MOD-01` — `reportcontent` Comment Conflict-of-Interest Bypass**:
   - **Evidence**: `humhub-reportcontent/models/ReportContent.php:105-111` checks `$contentContainer->getMembership($content->created_by)` (the parent post author) instead of `$comment->created_by`.
   - **Impact**: Reporting an abusive comment by a Space Admin/Moderator on a regular member's post does **not** set `system_admin_only = true` and routes it to the accused moderator's own Space queue.
   - **SSS Mitigation (Stage 02/04)**: Replace/wrap with custom `sss-moderation` escalation checking the reported entity's actual author.

3. **`MOD-02` — `reportcontent` Space Queue Leaks `system_admin_only` Reports & Reporter Identity**:
   - **Evidence**: `humhub-reportcontent/components/ActiveQueryReportContent.php:27-30` omits `system_admin_only = 0` and only filters `content.created_by != $user->id`. `ReportContent::canDelete()` (`models/ReportContent.php:185-208`) lacks self-recusal and lets any `ManageContent` holder dismiss reports via `/reportcontent/report/appropriate`.
   - **Impact**: Escalated staff reports and reporter identities leak into Space moderation views; accused staff can see/dismiss reports on their own comments.
   - **SSS Mitigation (Stage 02/04)**: Hard filter `system_admin_only = 0`, enforce author self-recusal on both posts and comments, and restrict resolution permissions strictly to authorized human moderators.

4. **`MOD-03` — Delegated `ManageSettings` Access to Global Report Queue**:
   - **Evidence**: `humhub-reportcontent/controllers/AdminController` extends `humhub\modules\admin\components\Controller`, which sets `$adminOnly = false` for non-core modules (`admin/components/Controller.php:50-73`) and checks only `ManageSettings`.
   - **Impact**: Any user granted `ManageSettings` can read 200-char excerpts and reporter identities from reports inside private (`VISIBILITY_NONE`) Spaces.
   - **SSS Mitigation (Stage 02/04)**: Enforce explicit dedicated human moderator permission (`ManageModerationQueue`) separated from general settings administration.

### Medium Severity Findings

5. **`PRIV-01` — Email Address Enumeration via User Search (Default ON)**:
   - **Evidence**: `modules/user/Module.php:170` sets `$includeEmailInSearch = true`; `ActiveQueryUser::getSearchableFields()` queries `user.email` even though `email_virtual` profile field has `visible = 0`.
   - **SSS Mitigation (Stage 01 — Applied in Compose)**: Pin `HUMHUB_CONFIG__MODULES__USER__INCLUDE_EMAIL_IN_SEARCH=false` immediately.

6. **`PRIV-02` — MetaSearch `UserSearchProvider` Bypasses `PeopleAccess` / Guest Lock**:
   - **Evidence**: `MetaSearchController` uses `StrictAccess` and `MetaSearchWidget` unconditionally registers `UserSearchProvider`, allowing guests (when `allowGuestAccess=1`) or users without `PeopleAccess` to search `VISIBILITY_ALL` users via `POST /meta-search`.
   - **SSS Mitigation (Stage 02)**: Explicitly document guest search policy and restrict `UserSearchProvider` registration when guest profile search is disabled.

7. **`AUTH-01` — Lazy Session Eviction on User Disable & Surviving Sessions on Password Reset**:
   - **Evidence**: `admin/controllers/UserController::actionDisable()` updates `user.status = 0` without deleting `user_http_session` or rotating `auth_key`. `Password::afterSave()` (`modules/user/models/Password.php:245-252`) rotates `auth_key` but leaves other active `user_http_session` rows live until `defaultUserIdleTimeoutSec` (`14400`s = 4 hours). Open Mercure SSE subscriber JWTs carry a 6-hour `exp` (`MercurePushDriver.php:132`). `AuthController::actionGetSessionUserJson()` and `User::findIdentityByAccessToken()` do not check `STATUS_ENABLED`.
   - **SSS Mitigation (Stage 02)**: Custom `User::EVENT_AFTER_UPDATE` + `Password::EVENT_AFTER_INSERT/UPDATE` listener purging `Session::deleteAll(['user_id' => $id])` (keeping only current session on voluntary password change) and rotating `auth_key` immediately.

8. **`DM-01` — Messenger Non-E2EE Plaintext Storage, Email Excerpts & Impersonation Gap**:
   - **Evidence**: `humhub-mail` stores messages plaintext in MariaDB and sends full HTML body + non-expiring file JWTs in email notifications (`MessageNotification::sendMail()`). `DownloadAction` lacks `RULE_DENY_IMPERSONATED`, while core `Impersonation::$allowPrivateContentAccess` defaults to `true`.
   - **SSS Mitigation (Stage 01/02)**: Never advertise E2EE; pin `HUMHUB_CONFIG__MODULES__ADMIN__ALLOW_USER_IMPERSONATE=false` (disables impersonation entirely; verified in live CI — note `Impersonation::$allowPrivateContentAccess` sits on web-only `components.user.impersonation`); review/suppress DM body excerpts in email notifications in Stage 02.

9. **`FILE-01` — Non-Expiring Email Download JWTs & `File::canView()` Fail-Open Default**:
   - **Evidence**: `DownloadAction::generateDownloadToken()` issues HS256 JWTs (`iss: 'dld-token-v1'`) without an `exp` claim (though 1.19.6 verifies `STATUS_ENABLED`). `File::canView()` (`modules/file/models/File.php:316`) returns `true` for attached models that do not implement `ViewableInterface` or inherit `ContentActiveRecord`.
   - **SSS Mitigation**: Every custom SSS model that accepts file attachments **MUST** implement `ViewableInterface`; avoid emitting tokenized download links in notification emails for sensitive content.

10. **`SEC-01` — Permissive Default CSP & Session-Scoped Nonce**:
    - **Evidence**: `protected/humhub/config/web.php:121` defaults `script-src {{ nonce }} 'self' https://* http://* * 'unsafe-inline'`, `object-src 'self'`, omits `base-uri`/`frame-ancestors`, and reuses a session-scoped nonce (`web/Events.php:52`).
    - **SSS Mitigation (Stage 02/04)**: Roll out tightened CSP via `web.enableCspReportOnly`, remove wildcards from `script-src`, set `object-src 'none'`, `base-uri 'self'`, `frame-ancestors 'none'`.

### Low / Informational Findings

11. **`PRIV-03` — Default PII Profile Fields & `FollowedUsersList` Hidden-User Leak**:
    - `InitialData.php` creates `street`, `zip`, `city`, `country`, `state`, `birthday`, `phone_*` with `visible=1` and `searchable=1`; `ProfileController::actionFollowedUsersList()` omits `->visible()` (can reveal `VISIBILITY_HIDDEN` followed accounts). Disable unnecessary PII profile fields in Stage 02 bootstrap.
12. **`NOTIF-01` — Unread Counter Side-Channel & `Notification::findUnseen()` OR Precedence**:
    - `Notification::findUnseen()` (`Notification.php:281-283`) chains top-level `->orWhere(['IS', 'notification.seen', NULL])`; unread badge counts omit `isSourceViewableBy()` re-checks. Add regression test ensuring `seen` is never `NULL` and revoked Space items clear cleanly.
13. **`AUTH-02` — Verified 1.19.6 `SafeBaseUrl` & Cookie Posture**:
    - `CVE-2026-158239` (`GHSA-c8w5-f2xj-p92c`) is patched in `v1.19.6` via `SafeBaseUrl::to()` across password reset, invites, email change, and admin approval — **provided DB `baseUrl` is configured accurately** and `TRUSTED_HOSTS` (web config only) never uses `0.0.0.0/0`.
    - Cookies (`PHPSESSID`, `_identity`, `_csrf`) enforce `HttpOnly=true`, `SameSite=Lax`, and automatic `Secure=true` under HTTPS.
