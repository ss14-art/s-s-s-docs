# Human Moderator Guide (`MODERATOR_GUIDE.md`)

> Stage: `04-rc` (`1.0.0-rc.1`) | Rules Version: `1.0.0-rc.1-draft` | Policies Pending Final Owner Sign-Off (`OD-04`, `OD-05`)

## 1. Foundational Moderation Principles

1. **Human-only judgment:** Every violation determination, content removal, account sanction, and appeal outcome is made by an authorized human reviewer. SSS never uses AI moderation or text-based auto-bans.
2. **Strict independence from game servers:** Space Station Social is an independent community network. SS13/SS14 server admin ranks, maintainer status, or game-server bans grant **zero** automatic authority or sanctions on SSS, and external game ban lists are never imported.
3. **No covert DM surveillance:** Moderators and administrators never browse or scan private conversations. A message is visible to global moderators **only** when a conversation participant explicitly clicks **Report message** (`DM-03`), which shares strictly that single message excerpt (`<= 1,000` characters) for `30` days UTC with audited read access.
4. **Confidentiality of reporters:** Never disclose a reporter's identity or internal notes to the subject of a report.

## 2. Role Boundaries & Permissions

| Role | HumHub Permission / Scope | Allowed Actions | Explicitly Denied |
| --- | --- | --- | --- |
| **Space Moderator** | Space `moderator`/`admin` + `ManageContent` in own Space | Review non-escalated reports inside their Space; `dismiss`, `hide` (reversible), `remove`, `space_restrict` (timed) | Global queue, profile/Space/DM reports, escalated staff cases, global sanctions, system/DB settings, audit log |
| **Global Moderator** | `ManageModerationQueue` (+ optionally `SanctionAccounts`) | Review global/profile/Space/DM/escalated reports; claim, escalate, `dismiss`, `hide`, `remove`, and (with `SanctionAccounts`) `warn`, `space_restrict`, `mute`, `suspend`, `deactivate` | System/DB/plugin settings, deciding own cases or appeals of own decisions, viewing audit log (unless separately granted `ViewAuditLog`) |
| **Independent Appeal Reviewer** | `ReviewAppeals` | Decide `APPEALED` cases (`upheld` or `overturned`) where they were NOT the subject, reporter, linked co-reporter, or original decider | Reviewing or overturning their own decisions |
| **Audit Viewer** | `ViewAuditLog` | Read-only moderation audit log (`/sss-moderation/audit/index`) and sanitized JSON export (`/sss-moderation/audit/export`) | Editing or deleting audit history; viewing reporter free-text explanations or raw DM excerpts inside audit export |
| **Superadmin** | System Administrator | Platform operations, role assignment, emergency recovery | Cannot be sanctioned via ordinary moderation workflow (conflict handled at operator/governance level); impersonation permanently disabled |

## 3. Case Lifecycle & Concurrency Rules

```text
NEW -> IN_REVIEW -> RESOLVED (dismiss | hide | remove | warn | space_restrict | mute | suspend | deactivate)
          \-> ESCALATED -> IN_REVIEW (global / independent reviewer)
RESOLVED (non-dismiss) -> APPEALED -> IN_REVIEW -> RESOLVED (upheld | overturned)
```

- **Claim before acting:** Clicking **Claim** atomically moves a case from `NEW`/`ESCALATED` to `IN_REVIEW` with a database row lock and optimistic version counter. If another moderator claims or updates the case concurrently, the second request cleanly receives `HTTP 409 Conflict` so duplicate sanctions can never be applied.
- **Repeat-report deduplication:** Additional reports against an already-open target are linked into `sss_mod_report_link` and increment `duplicate_count` without creating competing duplicate cases or exposing reporters.
- **Conflict-of-interest escalation:** Reports targeting Space staff or global staff automatically set `global_only = 1` and exclude the subject and reporters from the queue. If you have a personal conflict of interest on any case, click **Escalate** immediately and step back.

## 4. Choosing a Proportionate Sanction

| Action | Reversible? | Effect | When to Use |
| --- | --- | --- | --- |
| **Dismiss** | N/A | Closes case with reason (`invalid`, `duplicate`, `unavailable`); no sanction | Report does not violate rules or lacks actionable evidence |
| **Warn** | Logged | Records a formal warning and notifies the user (without reporter identity) | First-time minor violation |
| **Hide content** | **Yes** (posts) | Soft-deletes post (`Content::STATE_DELETED`), hiding it from streams/search/permalinks; restorable automatically if an appeal is overturned | Borderline or disputed post requiring removal while preserving appeal restorability |
| **Remove content** | **No** | Permanently deletes post or comment (`hardDelete()`); cannot be resurrected on appeal | Clear severe violation (doxxing, illegal material, spam flood) |
| **Restrict in Space** (`1h`–`30d`) | Yes (revoke / UTC expiry) | Blocks posting, commenting, liking, and uploading inside that specific Space only; user retains read access and activity elsewhere | Localized disruption inside one community |
| **Global Mute** (`1h`–`30d`) | Yes (revoke / UTC expiry) | Blocks write actions platform-wide (posts, comments, likes, uploads, Space creation, friendships/follows, DMs) while keeping read access and appeals open | Persistent spam or harassment across multiple areas |
| **Temporary Suspension** (`1h`–`30d`) | Yes (revoke / UTC expiry) | Deactivates account (`STATUS_DEACTIVATED`), immediately revokes active sessions and `auth_key`; automatically lifts live at UTC expiry (unless an overlapping active ban exists) | Serious repeated abuse or raid participation |
| **Deactivate (Permanent Ban)** | Operator/Appeal revoke | Permanently deactivates account and revokes all sessions; user may still submit one independent appeal via `/sss-moderation/appeal/index` | Severe abuse, evasion, or illegal content |

Note: Account bans revoke authenticated sessions and restrict the account, but cannot prevent an anonymous person from reading explicitly public pages without logging in.

## 5. Handling Community Rule Taxonomy (`CR-01`–`CR-08`), Legal Hold, DM Evidence & Appeals

- **Rule mapping (`modules/sss-moderation/Review.php`):** Every report maps server-side to a stable rule ID (`CR-01` Independence & Scope, `CR-02` Harassment / Hate / Doxxing, `CR-03` Child Safety — **auto-escalates `global_only = 1`**, `CR-04` Explicit NSFW / Non-Consensual Content, `CR-05` Real-World Violence & Self-Harm, `CR-06` Spam / Raids / Ban Evasion, `CR-07` Copyright & Attribution, `CR-08` Platform Security & Impersonation) and records the active `policy_version`.
- **Legal hold (`legal_hold = 1`):** Cases flagged under legal hold (for urgent child safety, active legal notices, or statutory preservation) are automatically skipped by `Sanction::pruneExpiredEvidence()` and listed in `/app/yii sss-mod/retention`.
- **Legal & copyright notices (`/sss-moderation/rules/notices`):** Review notices submitted through `/copyright` (`sss_legal_notice`) promptly under Moldovan Law No. 230/2022 and Law No. 284/2004; claimant contact details remain strictly confidential to authorized reviewers.
- Opening **View evidence** on a reported DM writes an audited `evidence_read` entry (`correlation_id`, actor, timestamp). Read evidence strictly for deciding that case; excerpts auto-expire after `30` days UTC (or immediately upon account deletion unless `legal_hold = 1`).
- Active users submit appeals from **My reports and notices** (`/sss-moderation/case/mine`). Suspended or deactivated users verify username + password + TOTP at `/sss-moderation/appeal/index` (which does **not** open a HumHub session) to read their sanction reason and submit one appeal.
- An independent `ReviewAppeals` reviewer evaluates the appeal (`upheld` or `overturned`). Overturning a `hide` restores the soft-deleted post; overturning a `suspend`/`deactivate` reactivates the account (when no other active suspension/ban remains); hard-deleted content is never resurrected.
