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

Static checks (`scripts/check_repo.py`, `scripts/check_naming.py`, `bash -n`, `node --check`, static Compose validation) pass locally and in CI. Local live Docker, PHP CLI and container-backed browser tests remain **BLOCKED** on the Windows workstation due to unavailable host virtualization.

Two consecutive Ubuntu 24.04 Linux CI runs passed all fifteen scenarios (`E01–E15`), unit test suites (`limits.php`, `review.php`, `raster.php`, `factor.php`), double headless bootstrap, double fixture seeding, all seven smoke checks, and full stack stop/start persistence verification:

- **PR #35 head run:** [51937750765](https://github.com/ss14-art/s-s-s/actions/runs/51937750765) (`PASS`, `0` browser console errors).
- **Merged `main` baseline (`4fe027e`):** [51938340172](https://github.com/ss14-art/s-s-s/actions/runs/51938340172) (`PASS`, `0` browser console errors).

The harness combines stock browser forms, direct HTTP requests in separate browser contexts and server-side assertions. E01 and E02 follow OD-06. E07 uses an application-based Space with private content (`QA Station C`), a hidden invitation-only Space (`QA Station A`), and web-form Space creation checks.

| Scenario | Result | Observed behavior |
| --- | --- | --- |
| E01 | PASS | Single guest sign-in button rendered; legacy email password recovery returned `404`. Signup rejected an 11-character password, a reserved name and a duplicate handle. Enrollment issued eight unique codes. Logout, missing TOTP and replay checks passed. |
| E02 | PASS | Password recovery consumed a backup code; reuse failed. Redirect from protected `/user/account/edit` preserved safe same-origin `returnUrl` after login (`Guard::safeReturnUrl`). Login worked after reset and again after authenticator replacement; each change revoked a separate browser session and rotated secret + recovery codes. |
| E03 | PASS | Owner edits persisted; a foreign write left the profile unchanged. Disabled PII fields (`street`, `phone_private`, `birthday`, `email_virtual`) were absent from forms and directory filters. Saving `sss_games=ss14` and `sss_roles=dev` filtered `/user/people/index` cards to `qa_alice` while excluding non-matching users. Invalid role submissions returned translated EN (`Choose values from the list.`) and RU (`Выберите значения из списка.`) errors, and Russian profile labels (`Игры`, `Специализации`) rendered for the Russian locale account. |
| E04 | PASS | Follow and unfollow, simultaneous requests, refusal, cancellation, acceptance and removal checked on both accounts. Self-request denied. Blocking prevented a request. Unblocking kept accounts separate. |
| E05 | PASS | Empty and oversized (`> 16,000` chars) posts and empty/oversized (`> 4,000` chars) comments were rejected. Created a post with one PNG, verified permalink resolution, commented, verified parallel `Promise.all` like clicks, unliked, edited and deleted the post. Foreign post edit failed, only the comment author could edit/delete their comment, and liking/commenting on deleted or private content was denied. |
| E06 | PASS | Guest saw public content, a public profile (excluding hidden/registered-only Spaces) and the public Space. Private post and file URLs denied guests and outsiders without `Location` leaks or private markers in previews. Single-entry pagination matched the stable dashboard in newest-first order with zero duplicates or omissions. |
| E07 | PASS | Non-creators were denied Space creation; authorized creator created Spaces via `/space/create/create`, hit duplicate name and slug conflict rejection and the 10-Space cap (`You can create up to ten communities.`), then cleaned up temp Spaces. Applicant read private Space C posts only between approval and departure. Hidden Space A file, thumbnail, and `/notification/entry` link (`404` without `Location` slug leak) were revoked immediately after expulsion. Five consecutive rapid invite -> accept -> expel stress cycles passed with zero HTTP 500s. Only the owner could transfer ownership to an administrator. |
| E08 | PASS | Only a member found the private Cyrillic marker; empty queries returned zero items; 2-page search pagination (`pageSize=3` over 4 posts) returned all items across pages with zero duplicates. Changing visibility removed the public search marker and denied the permalink before index rebuild. |
| E09 | PASS | 2-party DM participant read replies and downloaded attachments while outsiders and global moderators were denied. 3-party group DM enforced mutual friendship, immediately revoked read/reply/update access upon leaving, enforced bilateral block on replies and comments, and triggered live HTTP `429` on the 30/min reply limit. |
| E10 | PASS | Only Web was selectable. Disabling and re-enabling a category persisted. Repeated friend requests produced one notification and one visible polling badge without a reload. Marking it seen cleared the count. The queue skipped a simulated second attempt. |
| E11 | PASS | Local post dismissal and independent global decisions on a moderator comment and Space were audited. Reporter and subject recusal, local sanction denial and closed-case conflict passed. Warning and comment removal produced audit entries and private notices without the submitted explanation. The removed comment disappeared. |
| E12 | PASS | EN and RU invalid report reasons, oversized (`> 500` chars) explanations, self-reports, and invisible targets were rejected. An out-of-scope Space moderator could not dismiss the case; its history remained unchanged. |
| E13 | PASS | A global moderator deactivated a reported account. The profile case recorded both actions. A write from the existing session failed. |
| E14 | PASS | Checked profile escaping, rejected invalid raster data, an oversized image, a five-image request, missing CSRF, foreign deletion and private file access. |
| E15 | PASS | After full `docker compose stop` and `up -d --wait`, verified roles, friendship, private post permissions, stored PNGs and conversation history persisted cleanly. |

Download the masked captures and sanitized report from `main` run `51938340172` within 14 days with `gh run download 51938340172 -R ss14-art/s-s-s -n stock-humhub -D artifacts/02` (requires repository permissions). See the [UI inventory](../UI_INVENTORY.md) for routes, states and extension points. Timings below are single navigation samples in milliseconds to `DOMContentLoaded` from run `51938340172`:

| Guest | Feed | Profile | People | Space | Search | Messenger | Review | Rules EN | Rules RU |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 461 | 432 | 622 | 617 | 498 | 406 | 419 | 556 | 342 | 409 |

After switching to native HumHub polling (`MERCURE_ENABLE=false`), the social harness recorded zero console or page errors (`consoleErrors: []`). The badge updates on a poll while the page is open (no background delivery to closed browsers). The CLI fixture dispatches a second-attempt event to the actual queue handlers; HumHub skips repeat execution of non-retryable jobs such as `SendNotification`, so a failed first attempt can leave a notification undelivered.

**Gate MVP verdict: `PASS` on the Linux CI baseline (`4fe027e`, run `51938340172`).** Local Windows Docker execution remains explicitly `BLOCKED` by host virtualization. All Stage 02 P0 acceptance criteria in [REQUIREMENTS.md](../REQUIREMENTS.md) are verified in CI. **Stop here — do not begin Stage 03 (`03-swk`) automatically.**

## Historical intermittent failure note & Stage 03/04 next steps

- **Historical intermittent HTTP 500 (`51898200622/attempts/1`):** In an earlier run before PR #34, E07 hit a single HTTP 500 during expulsion while failure-log grep patterns missed bare exceptions. PR #34 broadened failure-only `app.log` diagnostics (`[error][...]`, `Exception|Error`, file:line) and PR #35 added 5 consecutive rapid invite -> accept -> expel cycles without intervening waits. Across subsequent runs (`51936115312`, `51937750765`, `51938340172`), all rapid membership cycles passed with zero HTTP 500s.
- **Stage 03 (`03-swk`) entry inputs:** Use the [UI inventory](../UI_INVENTORY.md), [SWK inventory](../SWK_INVENTORY.md), and [asset register](../ASSET_REGISTER.md) to build the SSR HumHub theme under `themes/` without modifying upstream HumHub core, preserving every Stage 02 server-side ACL boundary and re-verifying bilingual copy and visual regression captures.
- **Stage 04 (`04-rc`) backlog:** Selected-message abuse reporting (`DM-03`), appeals, timed restrictions, and expanded audit/retention (`MOD-02`), user self-deletion and AGPL §13 / CC-BY-SA-4.0 legal footer (`PRIV-01` RC), strict CSP without `*` and `TRUSTED_HOSTS` hardening (`SEC-01` RC), and backup/restore + rollback drills (`OPS-03`). Neither the UI nor the access policy promises protection against the database operator.
