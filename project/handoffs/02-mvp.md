# Stage 02 handoff - stock HumHub MVP

## Scope and dependencies

Development and isolated CI only. No public deployment or Stage 03 work. The [owner decision](../OWNER_DECISIONS.md) replaces the original email verification and reset requirements with mandatory TOTP. HumHub web notifications are delivered in the browser. No Telegram bot, SMTP service, email verification or desktop push service is configured.

The [upstream lock](../UPSTREAM_LOCK.md) records HumHub CE 1.19.6, Messenger 3.4.8, the database, Redis and Composer pins. [Feature coverage](../FEATURE_MATRIX.md), [permissions](../PERMISSIONS.md) and the [UI inventory](../UI_INVENTORY.md) map requirements to the running components. All module paths below are relative to the application repository.

| Area | Configuration and implementation |
| --- | --- |
| AUTH-01–03 | `modules/sss-access` uses HumHub users and password records. Enroll a time-based authenticator on signup. Existing accounts enroll after password validation. Save the eight recovery codes offline. Reset a password with TOTP and one code. Replace a device with the password, a recovery code and a fresh TOTP. Replacement invalidates the previous codes. Preserve the 32-byte factor key separately from DB backups. |
| PROFILE, GRAPH, FEED, SPACE, SEARCH | `modules/sss-social` sets handle display, optional community fields, no automatic Space membership, registered-only default profiles and chronological streams. Guests may see public posts, public Spaces and explicitly public profiles. Hidden Spaces are invitation-only. Application-based membership uses a discoverable Space with private posts. Core owns the graph, index and feeds. With `defaultSort=c`, `StreamQuery` uses descending creation time and descending content ID for ties. Writes use separate per-account, fixed-minute limits for posts (12), comments (30) and image validations (24). |
| DM, NOTIF | `modules/mail` supplies Messenger. Social guards require mutual friendship between all participants for new messages. No end-to-end encryption. The HumHub Web target remains active. Compose disables Mercure and uses native polling. Mail delivery is disabled. |
| MEDIA | `modules/sss-media` accepts bounded PNG and JPEG multipart uploads and re-encodes them with GD. Four images per request, 8 MiB each, 4096 pixels per side, 12 million pixels total per image. EXIF orientation is discarded. To lower limits use the file module setting `maxFileSize` and the SSS media settings `maxSide`, `maxPixels` and `maxFilesPerRequest`. |
| REPORT, MOD | `modules/sss-moderation` implements report submission, independent escalation, scoped queues, human decisions, case notices, append-only action records and draft rules. Report Content 1.3.1 remains disabled due to the documented conflicts of interest. Staff receive no extra access to Messenger. |

## Reproduce the checks

On a disposable Linux runner with Docker, use a clean checkout. Copy `.env.example` to an untracked `.env` and replace all placeholders with unique random values. Generate `SSS_FACTOR_KEY` with `openssl rand -hex 32`. Never publish the file. The Windows workstation cannot run Docker because virtualization is unavailable.

```bash
git submodule update --init modules/mail
python scripts/check_repo.py
bash scripts/sss-dev.sh validate
bash scripts/sss-dev.sh up
bash scripts/sss-dev.sh bootstrap-cli
bash scripts/sss-dev.sh bootstrap-cli
bash scripts/sss-dev.sh smoke-test
npm install --prefix scripts/e2e --no-save --ignore-scripts playwright@1.58.2
scripts/e2e/node_modules/.bin/playwright install chromium --only-shell
bash scripts/e2e/social.sh
docker compose stop
docker compose up -d --wait --wait-timeout 120
docker compose exec -T -e SSS_ENV_MARKER=sss-dev-local humhub /app/yii sss-qa/verify
```

The runner invokes `modules/sss-fixtures` twice with one generated password before testing. The synthetic identities include two friends, an outsider, two local moderators, a global moderator, a system administrator, a disabled account and an active session subject to revocation. Guest checks use a separate browser context. A full browser run changes credentials, cases and memberships. Use a fresh isolated database for another full run. Use the verification command alone to check retained data.

## Evidence and gate

Local PHP 8.4 syntax, TOTP and return URL checks, 15 moderation checks, GD image checks, Node syntax and static Compose validation passed. Local live Docker and browser tests are **BLOCKED** by virtualization. [Integrated Linux run 51900168854](https://github.com/ss14-art/s-s-s/actions/runs/51900168854) passed all fifteen scenarios at `addc040`. The run installed the stack twice, seeded twice, ran browser checks and verified persistence after a full stop and start.

The harness combines stock browser forms, direct HTTP requests in separate browser contexts and server-side assertions. E01 and E02 follow OD-06. E07 uses an application-based Space with private content. Hidden Spaces require invitations.

| Scenario | Result | Observed behavior |
| --- | --- | --- |
| E01 | PASS | Signup rejected a short password, a reserved name and a duplicate handle. Enrollment issued eight unique codes. Logout, missing TOTP and replay checks passed. |
| E02 | PASS | Password recovery consumed a backup code. Reuse failed. Login worked after reset and again after authenticator replacement. Each change revoked a separate browser session. |
| E03 | PASS | Owner edits persisted. A foreign write left the profile unchanged. |
| E04 | PASS | Follow and unfollow, simultaneous requests, refusal, cancellation, acceptance and removal checked on both accounts. Self-request denied. Blocking prevented a request. Unblocking kept accounts separate. |
| E05 | PASS | Created a post with one PNG, commented, repeated a like, removed it, edited and deleted the post. Foreign post edit failed. Only the comment author succeeded in the tested edit and delete requests. |
| E06 | PASS | Guest saw public content, a public profile and the public Space. Private post and file URLs denied guests and outsiders. A denied preview excluded the private marker. Single-entry pages matched the stable dashboard in newest-first order. |
| E07 | PASS | The applicant read a private post only between approval and departure. Verified both invitation notices and persisted membership at each transition. A hidden Space file and its thumbnail were accessible after invitation acceptance and denied after expulsion. Only the owner could transfer ownership to an administrator. The previous owner lost transfer rights. |
| E08 | PASS | Only a member found the private Cyrillic marker. Changing visibility removed the public search marker and denied the permalink before index rebuild. |
| E09 | PASS | A participant read a reply and downloaded a file. An outsider and a global moderator could neither read nor reply nor download. |
| E10 | PASS | Only Web was selectable. Disabling and re-enabling a category persisted. Repeated friend requests produced one notification and one visible badge without a reload. Marking it seen cleared the count. The queue skipped a simulated second attempt. |
| E11 | PASS | Local post dismissal and independent global decisions on a moderator comment and Space were audited. Reporter and subject recusal, local sanction denial and closed-case conflict passed. Warning and comment removal produced audit entries and private notices without the submitted explanation. The removed comment disappeared. |
| E12 | PASS | An out-of-scope Space moderator could not dismiss the case. Its history remained unchanged. |
| E13 | PASS | A global moderator deactivated a reported account. The profile case recorded both actions. A write from the existing session failed. |
| E14 | PASS | Checked profile escaping, rejected invalid raster data, an oversized image, a five-image request, missing CSRF, foreign deletion and private file access. |
| E15 | PASS | After stop and start, verified roles, friendship, private post permissions, stored PNGs and conversation history. |

Download the masked captures and sanitized report within 14 days with `gh run download 51900168854 -R ss14-art/s-s-s -n stock-humhub -D artifacts/02`. Access requires repository permissions. See the [UI inventory](../UI_INVENTORY.md) for routes, states and extension points. The timings are single navigation samples in milliseconds to DOMContentLoaded, not latency percentiles.

| Guest | Feed | Profile | People | Space | Search | Messenger | Review |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 439 | 447 | 636 | 604 | 475 | 394 | 515 | 468 |

The English rules page took 731 ms and the Russian page took 406 ms.

The [earlier run](https://github.com/ss14-art/s-s-s/actions/runs/51859559941) recorded 18 Mercure errors. After switching to native HumHub polling, the social harness recorded zero console or page errors. The badge updates on a poll while the page is open. No background delivery to closed browsers. The CLI fixture dispatches a second-attempt event to the actual queue handlers. HumHub skips repeat execution of non-retryable jobs such as `SendNotification`. A failed first attempt can therefore leave a notification undelivered. This check does not simulate a worker crash.

**Gate MVP remains BLOCKED** pending the outstanding P0 checks. The scenario results apply only to the assertions above.

## Remaining work

Keep the [requirements matrix](../REQUIREMENTS.md) open for unverified acceptance criteria. The remaining P0 checks include:

- Translated validation errors and directory filters across account and profile forms.
- Empty and oversized post handling, parallel likes and a wider search and pagination sample.
- Community creation limits and slug conflicts through the web form.
- Revocation across group conversations, notification links after membership changes and message limits.
- Investigate an intermittent HTTP 500 during rapid membership changes. [Attempt 1](https://github.com/ss14-art/s-s-s/actions/runs/51898200622/attempts/1) stopped E07 before expulsion was confirmed. E08 and E14 then saw private data in the same session. Membership was not measured on that attempt. [The unchanged rerun](https://github.com/ss14-art/s-s-s/actions/runs/51898200622/attempts/2) passed. [E07 with explicit membership checks](https://github.com/ss14-art/s-s-s/actions/runs/51898846261) also passed. It waits for the two notices and checks membership separately from content access. The original cause remains unknown.

The RC backlog includes explicit selected-message evidence, appeals, timed restrictions, extended audit and recovery drills. Neither the UI nor the access policy promises protection against the database operator.
