# Project status

| Field | State |
| --- | --- |
| Current stage | `02-mvp` on stock HumHub. Development and isolated CI only. |
| Last updated | 2026-12-26 |
| Application baseline | [ss14-art/s-s-s at addc040](https://github.com/ss14-art/s-s-s/commit/addc040ccd451444ef4fefdc1da162ad9578ff8a) |
| Dependencies | [HumHub CE 1.19.6, Messenger 3.4.8, MariaDB 11.8 and Redis 7.4](UPSTREAM_LOCK.md) |
| Account and guest policy | [OD-06 confirmed](OWNER_DECISIONS.md). Public Spaces and explicitly public profiles, mandatory password and TOTP, recovery codes, native browser notifications only. |
| Windows Docker checks | `BLOCKED` by host virtualization. No local container startup or Docker-dependent browser runs. |
| Linux baseline | `PASS` on [Ubuntu 24.04 CI run 51900168854](https://github.com/ss14-art/s-s-s/actions/runs/51900168854). Double bootstrap, smoke checks, synthetic sessions and [E01–E15](handoffs/02-mvp.md), including a full stack restart. |
| Gate INIT | `PASS` on the [Stage 01 Linux baseline](handoffs/01-initialization.md). Mailpit evidence applies only to that historical stack. |
| Gate MVP | `BLOCKED` at this baseline. The [P0 acceptance matrix](REQUIREMENTS.md) remains open, including an intermittent membership error documented in the [handoff](handoffs/02-mvp.md). |

## Stage 02 implementation

- [#10](https://github.com/ss14-art/s-s-s/pull/10) mounts pinned Messenger and checks its schema. [#11](https://github.com/ss14-art/s-s-s/pull/11) removes Mailpit and SMTP from the stack.
- [#12](https://github.com/ss14-art/s-s-s/pull/12) configures pseudonyms, optional community fields, Space visibility, friendships, contact restrictions and session revocation.
- [#13](https://github.com/ss14-art/s-s-s/pull/13) adds manual reporting, review scopes, sanctions, UTC case history and draft rules. Report Content remains disabled because of the [recorded conflicts of interest](PERMISSIONS.md).
- [#14](https://github.com/ss14-art/s-s-s/pull/14) validates PNG and JPEG uploads and rechecks access to attachments. [#15](https://github.com/ss14-art/s-s-s/pull/15) adds mandatory TOTP, recovery and browser-only notifications.
- [#17](https://github.com/ss14-art/s-s-s/pull/17) corrects reaction and session checks. [#18](https://github.com/ss14-art/s-s-s/pull/18) preserves the site secret on repeat installation. [#19](https://github.com/ss14-art/s-s-s/pull/19) limits posting and image upload bursts.
- [#16](https://github.com/ss14-art/s-s-s/pull/16) runs the browser suite and saves eight masked stock UI captures and a sanitized report.
- [#21](https://github.com/ss14-art/s-s-s/pull/21) uses HumHub polling and checks the live unread badge in a browser.
- [#22](https://github.com/ss14-art/s-s-s/pull/22) checks simultaneous requests and comment ownership. [#23](https://github.com/ss14-art/s-s-s/pull/23) checks escalation, recusal and closed cases. [#24](https://github.com/ss14-art/s-s-s/pull/24) checks invitation, expulsion and owner transfer.
- [#25](https://github.com/ss14-art/s-s-s/pull/25) adds bilingual rules captures and Cyrillic search. [#26](https://github.com/ss14-art/s-s-s/pull/26) checks stable pagination and public discovery.
- [#27](https://github.com/ss14-art/s-s-s/pull/27) exercises upload limits and thumbnail revocation. [#28](https://github.com/ss14-art/s-s-s/pull/28) checks web preferences and notification retry handling.
- [#29](https://github.com/ss14-art/s-s-s/pull/29) checks reserved names and access from an older browser session after recovery. [#20](https://github.com/ss14-art/s-s-s/pull/20) aligns the local and QA guides with the stock interface.
- [#30](https://github.com/ss14-art/s-s-s/pull/30) checks warnings, removals and private notices. [#31](https://github.com/ss14-art/s-s-s/pull/31) checks Space notices and membership transitions.

## Gate risks

The [feature matrix](FEATURE_MATRIX.md) and [handoff](handoffs/02-mvp.md) distinguish tested paths from remaining P0 work. Keep Stage 03 and public access closed until the applicable gates pass.

Preserve the factor key separately from the database backup. Verify restoration, retention, emergency operator access and independent appeals before release. [Owner decisions](OWNER_DECISIONS.md) on licensing, branding, policies and hosting remain pending.
