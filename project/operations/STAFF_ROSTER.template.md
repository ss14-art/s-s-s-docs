# Moderation & Operations Staff Roster Template (`STAFF_ROSTER.template.md`)

> Copy this template into an **operator-private, non-Git** document before public launch (`OD-05`). Never commit real names, private contact handles, phone numbers, or live credentials to Git.

## 1. Mandatory Role Separation Rules

1. **No game-server authority bleed:** Being an admin, host, or maintainer of any SS13/SS14 game server grants **zero** automatic role or moderation privilege on Space Station Social.
2. **Independent appeals (`ReviewAppeals`):** The person deciding an appeal MUST NOT be the original decider, reporter, or subject of the case (enforced server-side in `modules/sss-moderation/Review.php`). Maintain at least **two** distinct human reviewers for appeal coverage.
3. **Audit separation (`ViewAuditLog`):** Assign `ViewAuditLog` to a dedicated oversight reviewer or operator separate from routine `Global Moderator` accounts where possible.
4. **Mandatory 2FA & offline recovery:** Every staff account MUST complete TOTP enrollment and store its 8 single-use recovery codes offline in a secure password manager or sealed vault.

## 2. Role Assignment Table (Populate Off-Repo Before Launch)

| Role | HumHub Permission / Group | Assigned Handle (Off-Repo) | Backup / Secondary | Escalation Channel | TOTP + Recovery Verified | Training Cases Completed |
| --- | --- | --- | --- | --- | --- | --- |
| **Platform Owner / Legal Contact** | Legal governance sign-off (`OD-01`–`OD-08`) | `[PENDING OWNER ASSIGNMENT]` | `[PENDING]` | `[PRIVATE CHANNEL]` | `[ ]` | N/A |
| **Superadmin / Incident Commander** | HumHub System Administrator + host SSH/backup vault | `[PENDING OWNER ASSIGNMENT]` | `[PENDING]` | `[PRIVATE CHANNEL]` | `[ ]` | `[ ]` |
| **Global Moderator #1** | `ManageModerationQueue`, `SanctionAccounts` | `[PENDING OWNER ASSIGNMENT]` | Global Mod #2 | `[PRIVATE CHANNEL]` | `[ ]` | `[ ]` |
| **Global Moderator #2** | `ManageModerationQueue`, `SanctionAccounts` | `[PENDING OWNER ASSIGNMENT]` | Global Mod #1 | `[PRIVATE CHANNEL]` | `[ ]` | `[ ]` |
| **Independent Appeal Reviewer** | `ReviewAppeals` (separate from routine `SanctionAccounts` where staffed) | `[PENDING OWNER ASSIGNMENT]` | Secondary Reviewer | `[PRIVATE CHANNEL]` | `[ ]` | `[ ]` |
| **Audit Viewer** | `ViewAuditLog` (read-only `/sss-moderation/audit/*`) | `[PENDING OWNER ASSIGNMENT]` | Platform Owner | `[PRIVATE CHANNEL]` | `[ ]` | `[ ]` |
| **Privacy & Takedown Handler** | Law No. 195/2024 DSR (`1`-month SLA) & Law No. 230/2022 notices (`/sss-moderation/rules/notices`) | `[PENDING OWNER ASSIGNMENT]` | Platform Owner | `[PRIVATE CHANNEL]` | `[ ]` | `[ ]` |

## 3. Pre-Launch Staff Readiness Drill Checklist

Before opening public registration, every assigned moderator completes the following drills on an isolated staging instance using synthetic accounts only:

- [ ] Claim a `NEW` post report, apply reversible `hide`, verify optimistic lock (`409` on concurrent claim).
- [ ] Review a single-message `DM-03` report, verify audited `evidence_read`, confirm surrounding DM history is unreachable.
- [ ] Handle a `CR-03` (`child_safety`) escalation and verify `global_only = 1` + `legal_hold` preservation.
- [ ] Practice conflict-of-interest recusal (`Escalate` when involved with a Space/user).
- [ ] Process an appeal submitted via `/sss-moderation/appeal/index` by an independent `ReviewAppeals` reviewer and verify restoration on overturn.
- [ ] Practice emergency maintenance mode (`scripts/sss-ops.sh maintenance on` / `off`) with the Incident Commander.
