# Stage 02 UI inventory

HumHub CE 1.19.6 serves the standard SSR interface. Messenger 3.4.8 supplies conversations. SSS adds account access and manual review forms. The upstream Report Content routes are excluded because they do not enforce the required separation of duties. See [Permissions](PERMISSIONS.md) and the [HumHub code map](HUMHUB_MAP.md) for the upstream baseline.

## Reading the inventory

Routes are Yii route IDs. Generate links with Yii URL helpers or the container's `createUrl()` so deployments using `index.php?r=…` and pretty URLs both work. `/u/<name>` and `/s/<space>` stand for profile and Space contexts. Braces list alternative actions. Core views below are relative to `protected/humhub/modules/`. Messenger paths are relative to `modules/mail/`, and SSS paths to the named module under `modules/`.

**Evidence status** - The states below describe what to inspect. The [Stage 02 runs](handoffs/02-mvp.md) produced all ten named PNGs. Each shows one state. Local container-backed captures are **BLOCKED** on the Windows workstation because virtualization is unavailable. Use the matching CI run and `artifacts/02/results.json` to establish which captures exist, timing to DOM readiness and browser errors. A dash means no dedicated capture. Never publish credentials, TOTP enrollment material, recovery factors, private conversations or reporter details.

## Entry and accounts

| Screen and route | View or widget | Access and states to inspect | Capture in `artifacts/02/` | Extension point |
| --- | --- | --- | --- | --- |
| Guest feed `/`, `/dashboard/dashboard/{index,stream}` | `dashboard/views/dashboard/index_guest.php`, `DashboardContent` | Guest access enabled. Public items, empty results, sign-in prompt and denied writes | `guest.png` | Dashboard `Sidebar`, `AccountTopMenu` |
| Sign in `/sss-access/auth/index`, sign out `POST /user/auth/logout` | `sss-access/views/auth/form.php`, account menu | Password and TOTP flow, invalid credentials, disabled account, signed-out state | - | Module form and stock page layout |
| Create account `/sss-access/auth/signup` | `sss-access/views/auth/form.php` | Pseudonym, password and authenticator enrollment. Duplicate or reserved name, invalid code, success | - | Module form and translated validation messages |
| Recover access `/sss-access/auth/recover` | `sss-access/views/auth/form.php` | TOTP plus an unused recovery code, rejected proof, changed password and revoked sessions | - | Module form |
| Replace authenticator `/sss-access/auth/replace` | `sss-access/views/auth/{form,codes}.php` | Password and recovery code plus new device TOTP. Rotate the key and all backup codes | - | Module form |
| Profile `/u/<name>`, `/user/profile/{home,about,stream}` | `user/views/profile/{home,about}.php`, `ProfileHeader` | Own and other profiles, public vs registered visibility, hidden directory entry, blocked visitor, About permission | `profile.png` | `ProfileMenu`, `ProfileSidebar`, `HeaderControlsMenu` |
| Account `/user/account/{edit,edit-settings,change-password}` | `user/views/account/{edit,editSettings,changePassword}.php` | Current account only. Optional game and interest fields, validation errors, saved changes, profile visibility | - | `AccountMenu`, `AccountProfileMenu`, profile field configuration |
| People `/user/people/{index,load-more}` | `user/views/people/index.php`, `PeopleFilters` | Signed in with `PeopleAccess`. Filtered cards, no results, next page, guest denial | `people.png` | `PeopleFilters`, directory card view |
| Contacts `/friendship/manage/{list,requests,sent-requests}`, `/friendship/request/{add,delete}`, `/user/profile/{follow,unfollow,block,unblock}` | `FriendshipButton`, `user/widgets/HeaderControlsMenu.php` | Signed in. Incoming and outgoing requests, accepted, removed, following, blocked and unblocked | - | Profile menu entries and friendship events |

## Publishing, discovery and Spaces

| Screen and route | View or widget | Access and states to inspect | Capture in `artifacts/02/` | Extension point |
| --- | --- | --- | --- | --- |
| Member feed `/dashboard/dashboard/{index,stream}` | `dashboard/views/dashboard/index.php`, `StreamViewer` | Signed in. Personal feed, stream filters, empty page, pagination and removed access | `feed.png` | `WallStreamFilterNavigation` and ACL-aware `StreamQuery` filters |
| Post `/post/post/{post,view,edit}`, `/content/content/{toggle-visibility,delete}` | Post `Form`, `WallEntry` | Container write permission, owner or moderator controls, public/private selection, edit, deletion | - | `WallCreateContentMenu`, `WallEntryControls` |
| Permalink `/content/perma/index?id=<content-id>`, `/comment/perma/index?id=<comment-id>` | Redirect to the referenced wall entry or comment | Check view permission again after visibility changes, deletion or membership loss | - | Wall entry menu and container view |
| Discussion `/comment/comment/{show,post,edit,delete}`, `/like/like/{like,unlike,user-list}` | `Comments`, `CommentControls`, `LikeLink` | Readable target plus action permission. Locked comments, edited replies, repeated clicks, unavailable item | - | `CommentControls` and wall entry widgets |
| Attachments `/file/file/{upload,download,delete}` | `UploadButton`, `FilePreview`, `ShowFiles` | Authenticated upload, rejected type or size, authorized preview, denied download. Avatars and covers are public assets | - | Upload and preview widgets, server-side file checks |
| Space directory `/space/spaces/{index,load-more}` | `space/views/spaces/index.php`, `SpaceDirectoryCard` | Public cards for guests, registered-only cards for members of the network, hidden Spaces restricted by membership | - | `SpaceDirectoryFilters`, visibility query |
| Create Space `/space/create/{create,modules,invite}` | `space/views/create/{create,modules,invite}.php` | `CreatePublicSpace` or `CreatePrivateSpace`. Naming errors, visibility, admission policy, completion | - | Creation form and model validation |
| Space `/s/<space>`, `/space/space/{home,about,stream}` | `space/views/space/{home,about}.php`, `Header` | Guest, outsider, member and staff. Distinguish discoverability from post visibility and membership policy | `space.png` | Space `Menu`, `Sidebar`, `HeaderControlsMenu` |
| Membership `/space/membership/{request-membership,request-membership-form,invite,invite-accept,revoke-membership,members-list}` | `MembershipButton`, `HeaderControlsMenu` | Open join, pending application, invitation, leave and loss of private access. Owner must transfer ownership before leaving | - | Space header controls |
| Space administration `/space/manage/member/{index,pending-approvals,approve-applicant,reject-applicant,remove,change-owner}` | `space/modules/manage/views/member/{index,pending-approvals,change-owner}.php` | Space administrator. Applications, role changes and removal. Ownership transfer requires owner | - | `MemberMenu`, `MemberHeaderControlsMenu` |
| Search `POST /meta-search`, `/content/search/{index,results}` | `MetaSearchWidget`, `content/views/search/{index,results}.php` | Only permitted providers and readable results. Latin and Cyrillic queries, no match, pagination, stale index after privacy change | `search.png` | Meta-search provider registration, search results view |

## Messages, notices and review

| Screen and route | View or widget | Access and states to inspect | Capture in `artifacts/02/` | Extension point |
| --- | --- | --- | --- | --- |
| Inbox `/mail/mail/{index,create,search-user}` | `views/mail/{index,create}.php`, `ConversationInbox` | Authenticated, no impersonation. Empty inbox, unread badge, eligible friend, blocked recipient | `messenger.png` with private regions masked | `NewMessageButton`, `InboxFilter` |
| Conversation `/mail/mail/{show,reply,seen,mark-unread,leave,edit-entry,delete-entry}` | `ConversationView`, `ConversationEntry`, `MailRichtextEditor` | Participants only. Read/unread, reply, attachment, removed participant, unrelated user and moderator denied | - | `ConversationSettingsMenu`, `ConversationEntryMenu` |
| Notifications `/notification/list/{index,mark-as-seen}`, `/notification/entry`, `/notification/user/index` | `NotificationArea`, `Overview`, `NotificationSettingsForm` | Current user only. Unread count, seen status, unavailable source, category preferences | - | Notification categories and `NotificationArea` |
| Rules `/sss-moderation/rules/index` | `sss-moderation/views/rules/index.php` | Guests when guest access is enabled, members. Draft community rules and independence charter | `rules-ru.png`, `rules-en.png` | `FooterMenu` |
| Report `/sss-moderation/case/report?type=<type>&id=<id>` | `sss-moderation/views/case/report.php` | Authenticated, no impersonation. Accessible post, comment, profile or Space. Fixed reason, optional details, duplicate or throttled submission | - | Wall, comment and profile/Space header menus |
| My reports and notices `/sss-moderation/case/mine` | `sss-moderation/views/case/mine.php` | Own pending and reviewed reports, account warnings and removal notices. No reporter identity in notices | - | `AccountMenu`, `DecisionCategory` |
| Moderation queue `/sss-moderation/case/index`, `?closed=1`, `POST /sss-moderation/case/decide?id=<id>` | `sss-moderation/views/case/index.php` | Local staff with `ManageContent` in scope or global `ManageModerationQueue`. No self-review or review of own submissions. Escalated items, dismissal, removal, history. Account sanctions also require `SanctionAccounts` | `report.png` | `AccountMenu`, scoped case view |
| Network administration `/admin/user/{list,edit,disable,enable}` | `admin/views/user/{list,edit}.php`, `UserActionColumn` | Core user administration checks and protected administrator accounts. Moderator permissions alone do not grant this access | - | `AdminMenu`, action column |

Preserve server-side authorization on every direct route and after PJAX updates. For a future theme, use HumHub view mappings and widget events. Do not copy upstream core files into the application tree or treat the Stage 01 SWK reference images as evidence of these screens.
