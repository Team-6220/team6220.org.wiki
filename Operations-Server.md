# Operations server (`/api/ops`)

The server for the three operations apps: **Icarus** (`/apps/icarus`), **Production** (`/apps/production`) and **BOM**
(`/apps/bom`). It runs on Wix hosting as part of the website (live since 2026-11-21; how it was built is in
[History: Phase 2](History-Phase-2)); it replaced the Apps Script "ops-api" one-to-one, so every action keeps its name, its
inputs and its answers. The design is in [Operations Architecture](Operations-Architecture).

It does the things the browser must not be trusted with: checking badges, handing out numbers (`t42`, `p10`), writing
the history log and changing subteam badges. Since the collections were **locked** (Admin read and write), it also does
**every read and every edit** the apps make; the browser never touches those collections directly. (Inventory is the
exception: its reads go straight to Wix, its changes go through `/api/inventory`.)

| Where | What it is |
| --- | --- |
| `packages/data/src/ops/server/handler.ts` | The three endpoints and the table of actions (who may call each) |
| `.../auth.ts` | Who is asking (the Wix session, or Apollo's key) and what their badges allow |
| `.../shared.ts` | Numbers, history, projects, people and subteam badges |
| `.../bom.ts` | BOM: orders, lines, signatures, ordering, receiving, import |
| `.../icarus.ts` | Icarus: Leads-only changes to milestones, events, seasons and templates; task file upload and download; tasks and comments for Apollo; the "needs attention" summary |
| `.../events.ts` | Looking events up on The Blue Alliance, and the daily `refreshEvents` job |
| `.../github.ts` | Two-way sync between tasks and GitHub issues |
| `.../env.ts`, `budget.ts` | What the server needs from Wix (small interfaces), and the counter that keeps each request inside Wix's 20 calls |
| `packages/data/src/ops/server/archive.ts` | Archiving finished seasons into `ops_archive`, restoring them, the daily `archiveOldSeasons` job, and the Wix item-limit check: see [Data limits](Data-limits) |
| `src/server/ops-*.ts`, `github-hook-route.ts` | The Astro routes, and `ops-env.ts`, the only file that calls the Wix SDK for this |
| `backend/apps-script/ops-timer/` | The clock: Apps Script time triggers that call `/api/ops-timer` |

Tests: `packages/data/test/ops-api.test.ts`, `ops-server.test.ts`, `bom-rules.test.ts`, `icarus.test.ts`,
`events.test.ts`, `github-sync.test.ts` and `apollo.test.ts` run the real server code against an in-memory fake of Wix,
GitHub and The Blue Alliance (`pnpm --filter @team6220/data test`).

## How it differs from the Apps Script version

- **Who is asking** comes from the Wix session cookie, not a token in the request. The same-site check (`Sec-Fetch-Site`)
  refuses requests that another website makes in a member's browser. Apollo has no cookie, so it sends `apiKey`.
- **20 calls per request.** Wix allows a request 20 calls to outside services (3 go to checking who is asking). The
  server reads and writes in bulk (a BOM paste, a signing, an import, a subteam change for 50 people each take a handful
  of calls) and `budget.ts` stops a request that would go over with the error `busy`. The history lines of a request
  are written together at the end.
- **No lock.** Apps Script's script lock is gone, and numbers come from an atomic counter instead, so two requests can
  never be given the same number. The only thing a lock used to protect that is not atomic now is two people signing the
  same BOM line in the same instant: one signature can be lost, and the line shows "1 of 2" until that person signs again.
- **Errors** come with a matching HTTP status (`forbidden` is 403 and so on); the body is the same
  `{ ok: false, error, message }`.
- **Secrets** are in Wix's Secrets Manager (see [Setup](#setup)), not Script Properties, and there is no Wix API key: the
  server uses elevated permissions.

## Requests

Every request is a `POST` to `/api/ops` with a JSON body. `@team6220/data` sends them; apps never call the URL. The
member's sign-in travels in the session cookie.

```json
{ "action": "saveProject", "project": { "name": "Summer Bot" } }
```

Answers are `{ "ok": true, ... }` or `{ "ok": false, "error": "<code>", "message": "..." }`, with `error` one of
`signed-out`, `pending`, `forbidden`, `not-configured`, `bad-request`, `busy`, `conflict`, `wix-unavailable`,
`server-error`.

## Who can do what

The session is checked with Wix on every request, so a removed badge stops working at once. Hiding buttons in the
browser is only for looks.

| Role | Badges that give it | Allows |
| --- | --- | --- |
| `viewer` | any below, or `Supervisor` or `Guest` | Opening the apps. A Supervisor or Guest can view and nothing else |
| `guest` | `Guest` alone (not with `Team Member`, `Supervisor` or anything above) | Opening only the guest apps (Icarus and Inventory, view-only; the apps marked `guests` in `packages/assets/data/apps.json`). Icarus hides People; BOM and Production show the "not open to you" screen. Every change is refused by the server, as for a Supervisor |
| `team` | `Team Member`, `Mentor`, `Booster`, `Lead` | Everyday work: tasks, parts, BOM lines |
| `lead` | `Lead` | Planning: projects, milestones, templates, BOMs |
| `approver` | `Mentor`, `Booster` | Signing BOM lines and buying |
| `peopleAdmin` | `Lead`, `Mentor`, `Web Admin` | Changing anyone's subteams; importing the student roster |
| `business` | `Subteam: Operations`, `Lead`, `Mentor`, `Booster` | The Business app (sponsors, grants, emails), once it is built |
| `scheduler` | `Lead`, `Mentor`, `Booster` | Changing the Calendar: events, breaks, Meeting schedule, one day's meeting |
| `signedIn` | anyone signed in, with or without badges (not Apollo) | Only their own account: profile, picture, settings, finishing their profile, deleting their account |
| `anyone` | everyone, signed in or not (no session needed) | The public calendar (`publicCalendar`) and the kiosk's sign-in actions, which check the kiosk's own token instead. The server doesn't look at who is asking |
| `attendance` | `Team Member`, `Mentor`, `Booster`, `Lead`, or `Attendance Admin` | Seeing Attendance: who is here, your hours, past meetings, stats |
| `attendanceAdmin` | `Attendance Admin` | Opening the kiosk, importing the old Sheet, copying a month's sign-ins with student IDs |

A person with several badges gets everything any of them allows. The rules are in one place, `rolesFor` in
`packages/data/src/ops/roles.ts`; the server uses it for the real check and the apps use it for showing and hiding.

## Actions so far

| Action | Who | Sends | Returns |
| --- | --- | --- | --- |
| `whoAmI` | viewer | | `me` (id, name, badges, subteams, roles) and the list of `subteams` |
| `nextNumber` | team, Apollo | `kind`: `task`, `project`, `part` or `order`; optional `count` (up to 200) to set aside several in a row | `number` (the first) |
| `logHistory` | team | `record` (`kind`, `id`), `change`, `summary` | |
| `saveProject` | lead | `project` (`_id` to change one) | `project` |
| `setMySubteams` | team | `subteams` (names) | `subteams` |
| `setSubteams` | peopleAdmin | `memberIds` (up to 50), `subteams` | `changed` |
| `syncPeople` | peopleAdmin | | `people`, `added`, `removed`: copies the site's approved members into `ops_people` (name and @username). The @username is the name with no spaces plus the last four digits of the member's student ID on the roster, or four made-up digits for someone with none, which they keep |
| `listRecords` | viewer (a Guest sees only Icarus, projects, people and task history) | `collection` | `items`: every item of that collection (refused when it has 1000 or more) |
| `saveRecord` | team | `collection` (`icarus_tasks` or `icarus_comments`), `item` (`_id` to change one) | `item` |
| `removeRecord` | team | `collection` (same two), `id` | |
| `requestParts` | team + Design badge (Apollo too) | `parts` (1 to 50 part requests) | `parts`. A part's project and due date come from its task. Shapeoko parts start Pending setup and Manufacturing is notified |
| `partStep` | team + badge | `partId`, `step` (`claim`, `pause`, `finish`, `release`, `verifyCancel`, `printStage`: Manufacturing; `requestCancel`: Design), `location`, `notes`, `stage`, `reason` | `part`. The rules are in `production/rules.ts`; claiming claims the part's Icarus task and finishing the last part marks it done |
| `savePart` | team + Design badge (Apollo too) | `partId`, `changes` (name, subassembly, material, size, quantity, accuracy, priority, due date, task) | `part`. Your own requests, or anyone's if you are a Lead |
| `listParts` | team (Apollo too) | `status` (one or a list), `method`, `unclaimed`, `dueWithinDays` | `parts` (up to 100, most urgent first: number, name, quantity, method, status, due date, who is working on it, where it is) and `counts` of every status |
| `savePrint` | team + Design or Manufacturing badge | `partId`, `print` (printer, filament, estimates) | `part` |
| `addPartComment` | team (Apollo too) | `partId`, `text` | |
| `reorderPrints` | team + Design or Manufacturing badge | `ids` (the print queue in order) | `changed` |
| `rememberCutPlan`, `clearCutPlan` | team + Manufacturing badge (clear: Design too) | `spots` (`partId`, `jobIds`, `stock`) / `partId` | |
| `uploadPartFile` | team + Design or Manufacturing badge | `name`, `mime`, `data` (base64, up to 25 MB; STL, STEP, DXF, PDF, toolpath or picture) | `file` (`name`, `url`: `drive:<id>`). Stored by the team Files helper, area `production` (Wix secrets `TEAM_FILES_URL`, `TEAM_FILES_SECRET`) |
| `getPartFile` | team | `partId`, `url` | `name`, `mime`, `data`: only for a file that is on that part |

### Your own account (`account.ts`)

| Action | Who | Sends | Returns |
| --- | --- | --- | --- |
| `getAccount` | signedIn | | `profile` (first and last name, GitHub and Discord usernames; grade and student ID from the roster for students) and `prefs` |
| `saveMyProfile` | signedIn | `profile` (any of `firstName`, `lastName`, `githubLogin`, `discordName`) | `profile`. A typed name replaces the Google name, here and on the roster |
| `savePrefs` | signedIn | `prefs`: the frame's settings (layout, pins, hidden apps, order, keybinds), up to 20 KB | |
| `linkStudentId` | signedIn | `studentId`, `lastName` | `profile`. Links your account to the unclaimed `ops_roster` row with that ID and last name (for someone already in the apps). No badge is given. A wrong ID and a wrong last name give the same answer |
| `finishProfile` | signedIn | `form`: `role`, `firstName`, `lastName`, and for students `studentId`, `discordName`, `subteams` | `approved`, `message`. A student whose ID and last name match an unclaimed `ops_roster` row is approved in Wix, gets `Team Member` and the chosen subteam badges, and the row is linked to them; anyone else waits for a person |
| `setMyPhoto` | signedIn | `photo`: a JPEG, PNG or WebP data URL, up to 400 KB (the apps send a 256px square) | `photoUrl`. Uploaded to the Media Manager (`/team6220/profile-photos`) and set as the Wix profile photo |
| `deleteMyAccount` | signedIn | | Deletes the Wix member and their badges, unlinks their roster row, and keeps only their name in `ops_people` (`deleted: true`) so old records still read right |
| `importRoster` | peopleAdmin | `rows` (up to 1000): `studentId`, `firstName`, `lastName`, `grade` | `added`, `updated`. Matched by student ID; links to members are kept |

The frame saves settings in the browser at once and sends `savePrefs` a moment later; Home loads them once per browser
session, so they follow the account to every device.

The last three of the first table (`records.ts`) are what the apps use for reads and simple writes: `lazyWixStore` in `ops/index.ts` sends
every `store().list`, `save` and `remove` through them whenever the team server is connected. That is what lets the
server say who may read or change what (see "Locking the collections" in Setup).

### Inbox, notification settings and Discord (`inbox.ts`)

| Action | Who | Sends | Returns |
| --- | --- | --- | --- |
| `myInbox` | signedIn | | `items` (your newest 50 notifications) and `unread` |
| `markRead` | signedIn | `ids`, or `all: true` | `marked`. Only your own |
| `getNotificationSettings` | signedIn | | `prefs` (or null for the defaults) and `discord` (`{ name }` when linked) |
| `saveNotificationPrefs` | signedIn | `prefs`: `ways` (`{ kind: { discord, push } }`) and `quietHours` (`on`, `from`, `to` as HH:MM) | |
| `startDiscordLink` | signedIn | | `code` (6 digits, good for 10 minutes) and `expiresAt` |
| `unlinkDiscord` | signedIn | | |
| `linkDiscordCode` | Apollo only | `code`, `discordId`, `discordName` (from `/link` in Discord) | `name` of the member it linked |

"Link with Discord" is not an action but two routes, `GET /api/discord-link` and `/api/discord-link/callback`
(`discord-link.ts`): Discord's own sign-in, asking only for the account's ID and name.

## Notifications

Every notification is one row in `ops_notifications` per person: it is the inbox item on Home, and it also tracks the
Discord copy. There is no email. Push comes later (step 7 of the apps overhaul).

- **Where the code is.** The kinds (labels, defaults, who gets them) are one list in
  `packages/data/src/notifications/catalog.ts`, which Account → Notifications also shows. Who hears about each change is
  in `ops/server/notify/rules.ts`, one function per kind of change. `notify/outbox.ts` writes the rows and sends to
  Discord; `notify/reminders.ts` has the timed ones. To add a kind: one entry in the catalog, one rule, and a call
  from the action that makes the change.
- **Who.** The person who made a change never hears about it. Nobody gets both a mention and a comment note for the
  same comment, and BOM news is one notification per person per action ("12 of your lines were ordered").
- **Discord.** The website sends DMs itself with the bot's token (one web request each). A few go out inside the request
  that made them; the timer sends the rest within 5 minutes and retries failures up to 5 times. Closed DMs are not
  retried. A message more than 10 minutes late says so. Someone without Discord linked gets the inbox only.
- **Quiet hours** (default 10 p.m. to 7 a.m., team time). Discord messages wait, then arrive as one message when quiet
  hours end. The inbox updates right away.
- **Linking Discord** proves which Discord account is the person's: "Link with Discord" (Discord's sign-in), or a
  6-digit code typed as `/link 482913` in Discord, which Apollo's listener on the Pi sends to `linkDiscordCode`. Codes
  are stored hashed in `ops_link_codes`, which only the server reads. Linking an account that was linked to someone else
  moves it.
- **Channel posts** (team-wide news) go to the channels in `DISCORD_CHANNELS` (`packages/data/src/config.ts`). None of
  the kinds so far post in a channel; Calendar's meeting changes will be the first.

Tests: `packages/data/test/notifications.test.ts`.

### BOM actions (`bom.ts`)

Members can read the `bom_*` collections but not write them, so every BOM change is one of these.

| Action | Who | Sends | Returns |
| --- | --- | --- | --- |
| `saveBom` | lead | `bom` (`name`, `season`, `status`) | `bom` |
| `createOrder` | lead | `order` (`bomId`, `projectId`, `customName`) | `order` (it starts with no vendor boxes) |
| `importOrder` | lead | `bomId`, `customName`, `sections` read from an old sheet | `order` |
| `addSection` | team | `orderId`, `vendor` (leave out for an *Untitled vendor* box) | `section` |
| `renameSection`, `removeSection` | team | `sectionId`, `vendor` (not once something is ordered) / an empty box | `section` |
| `finalizeOrder`, `reopenOrder` | team | `orderId` (reopen: who finalized it, or a lead, and nothing ordered yet) | `order`; finalizing tells mentors and boosters |
| `reorderLine` | team | `lineId`, `afterLineId` (a row of the same box, `^` for the top, empty for the bottom) | `line` |
| `moveLines` | team | `lineIds`, `orderId` (lines not ordered; into the target's box for the same vendor) | `lines` |
| `addPlaceholder` | team, Apollo | `name`, `quantity`, `link`, `unitCost`, `note`, `itemType`, `source`, `sourceNote`, `bomId` (default: the newest open BOM) | `placeholder`, `merged` (asking again adds to the quantity) |
| `savePlaceholder`, `removePlaceholder` | team | `placeholder` / `placeholderId` | |
| `approvePlaceholder` | team | `placeholderId`, `orderId`, `vendor` | `line`, `section` |
| `saveVendor`, `removeVendor` | lead | `vendor` (`name`, optional small picture as a data address) / `vendorId` | `vendor` |
| `savePreference`, `removePreference` | lead | `preference` (`kind` type or item, `key`, `vendor` from the list) / `preferenceId` | `preference` |
| `bomArriving`, `bomWaiting` | team, Apollo / approver, Apollo | | `items` (ordered lines not all here / lines this person can still sign) |
| `saveLine` | team, Apollo | `line` (`sectionId`, `name`, `link`, `unitCost`, `quantity`, ..., `afterLineId` to put a new line after another) | `line`, `signaturesCleared` |
| `addLines` | team, Apollo | `sectionId`, `lines` (up to 100, pasted rows), `afterLineId` | `lines`; all or none are saved |
| `removeLine` | team | `lineId` (only a line nobody has signed) | |
| `reopenLine` | lead | `lineId` | `line` |
| `signLines` | approver | `lineIds` (up to 200) | `signed`, `skipped` (with reasons), `total` |
| `approveSection` | approver | `sectionId` | `section` |
| `setTotal` | approver | `sectionId`, `finalTotal` (with tax and shipping), `orderDate`, `expectedArrival` | `section` |
| `setOrdered` | approver | `lineIds`, `ordered` (true needs Approval to Order, the total and two signatures; false only before anything arrived) | `lines` |
| `receiveLines` | team, Apollo | `items` (`lineId`, `quantity`, optional `inventoryItemId`) | `lines` |
| `linkLineToInventory` | team, Apollo | `lineId`, `inventoryItemId` | `line` |

The rules: signing starts once the order is finalized (orders from before that existed count as finalized); two signatures from two different people, each a Mentor or Booster; changing the item, link, cost or
quantity of a signed line removes its signatures; only fully signed lines in a section with Approval to Order can be
ordered; an ordered line cannot be edited; a Supervisor can call none of these. `packages/data/test/bom-rules.test.ts`
runs the same checks against this code and against the demo backend. `signLines` and `receiveLines` take up to 200
lines, `addLines` 100 rows and `importOrder` 500 lines per request.

### Calendar actions (`calendar.ts`)

What each change does is worked out in `packages/data/src/calendar/plan.ts`, which the demo backend uses too. See
[Operations Calendar](Operations-Calendar).

| Action | Who | Sends | Returns |
| --- | --- | --- | --- |
| `saveCalEvent` | scheduler | `event` (`_id` to change one: a meeting, event, competition or break); `shifts` (a meeting's `{ start, end }` list; left out = keep the ones it has) | `event`, `shifts`. Supervisors keep a shift whose times didn't change. Changing a meeting from a season part marks it `edited` |
| `removeCalEvent` | scheduler | `id` | Cancels the event and its shifts |
| `saveSchedule` | scheduler | `parts`, `breaks`: every season part and Meeting schedule break as they should be now (ones left out are removed) | `added`, `moved`, `removed`: the meetings made, changed or removed from tomorrow on |
| `assignMeetings` | lead | `changes`: `{ id, subteams, mandatory }` (up to 200) | `saved` |
| `publicCalendar` | **anyone**, signed in or not | | `events`: the public ones only, without notes or subteams |
| `signUpShift` | viewer (an approved supervisor; with `memberId` for someone else: scheduler) | `shiftId`, `memberId`? | `shift` |
| `withdrawShift` | viewer (your own shift; anyone's: scheduler) | `shiftId` | `shift`. Leads, mentors, boosters and approved supervisors are told the shift is open |
| `saveSupervisor` | scheduler | `memberId`, `supervisor`: `{ status, steps, approvedMonth }` | `supervisor`. Approving gives the Supervisor badge, approves a pending account, and moves the old sheet's shifts with their name onto it |
| `mySupervisorRow` | signedIn | | `supervisor` (or null) |
| `askToSupervise` | signedIn | | `supervisor`. Starts the paperwork and tells the leads, mentors and boosters |

### Attendance actions (`attendance.ts`)

The maths is in `packages/data/src/attendance/stats.ts`, which the demo backend uses too. See [Operations Attendance](Operations-Attendance).

| Action | Who | Sends | Returns |
| --- | --- | --- | --- |
| `attDay` | attendance | `date`? (default today) | `day`: who is here and who is absent (names, times, hours, absences; never student IDs), `kioskOpen` |
| `attMine` | attendance | | `mine`: your sign-ins, hours and attendance (from your account's roster row) |
| `attPast` | attendance | | `meetings`: past meetings, newest first, with who missed each |
| `attStats` | attendance | | `stats`: the season's numbers and chart |
| `attCopyMonth` | attendanceAdmin | `month` (`2026-11`) | `rows`: `{ date, firstName, lastName, studentId }` |
| `attImport` | attendanceAdmin | `rows`: `{ studentId, date, time }` (up to 500) | `added`, `skipped`, `unknown` |
| `attOpenKiosk` | attendanceAdmin | | `kioskToken`, `expiresAt`. Only a hash is kept |
| `attCloseKiosk` | anyone with the token | `kioskToken` | |
| `attKioskSignIn` | anyone with the token | `kioskToken`, `studentId`, `mode` (`in` or `out`) | `result`: `status`, `name`, `message` |
| `attKioskRegister` | anyone with the token | `kioskToken`, `studentId`, `firstName`, `lastName` | `result`. Adds the ID to the roster (if allowed), then signs them in |
| `attKioskToday` | anyone with the token | `kioskToken` | `rows`: who signed in today (names and times) |
| `attKioskQuick` | anyone with the token | `kioskToken` | `ids`: five random student IDs (no names) for Random quick sign in, leaving out people who already signed in today |

A closed, expired or made-up kiosk token answers `kiosk-closed`.

### RSVP actions (`rsvp.ts`)

The rules are in `packages/data/src/rsvp/plan.ts`, which the demo backend uses too. See [Operations RSVP](Operations-RSVP).

| Action | Who | Sends | Returns |
| --- | --- | --- | --- |
| `rsvpOpen` | team (Team Member, Mentor, Booster, Lead) | | `forms`: published forms for events not over, each with the event, your state (`none`, `maybe`, `done`) and your answer |
| `rsvpAnswer` | team | `formId`, `days`, `pit`?, `misses`, `extra` | `answer`. Recounts `finished` and `asked` onto the form |
| `rsvpResults` | team | `formId` | `results`: who is coming. The private details only for leads, mentors and boosters. Drafts are lead-only |
| `rsvpManage` | lead | | `rows`: every form by season with counts and state, plus events without a form |
| `rsvpSaveForm` | lead | `eventId`, `status`, `answerBy`, `questions`, `remind`, `remindAfter` (and `_id` to change one) | `form`. One form per event; a question with answers can't be removed |
| `rsvpRemind` | lead | `formId` | `sent`: reminds the team members who haven't finished |
| `rsvpGetSettings` / `rsvpSaveSettings` | lead | `before`, `afterEvery`, `leadSummary`, `includeLink` | `settings` |

### Business actions (`business.ts`, `fundraising.ts`, `resources.ts`, `benefits.ts`)

The rules are in `packages/data/src/business/` (`plan.ts`, `fundraising.ts`, `benefits.ts`, `emailHtml.ts`), which the demo
backend uses too. See [Operations Business](Operations-Business). `Who` is the role the server checks; **business** is Operations,
leads, mentors and boosters, and **bizApprover** is Operations or a lead.

| Action | Who | Does |
| --- | --- | --- |
| `bizSponsors`, `bizGrants` | team | The tracker rows of a season. Contacts, amounts and notes only for **business** |
| `bizAddSponsor`, `bizAddGrant` | team | Add a company or grant |
| `bizSaveSponsor`, `bizSaveGrant`, `bizImportSponsors`, `bizImportGrants`, `bizGrantToSponsor` | business | Change a row, import an earlier season, turn a received grant into a sponsor row |
| `bizImportSponsorsCsv`, `bizImportGrantsCsv` | business | Add rows read from a CSV file (the browser reads the file; duplicates and unusable rows are skipped and listed) |
| `bizDeleteSponsor`, `bizDeleteGrant` | business | Take a company or grant off its tracker |
| `bizStats` | team | The season's numbers |
| `bizMy`, `bizPick`, `bizItemSave`, `bizItemSend`, `bizAttach`, `bizFile`, `bizPitchSent`, `bizPitchReply`, `bizFollowUpSent`, `bizMerchAdd`, `bizMerchRemove`, `bizMerchDone`, `bizDistance` | team | A student's own 1-2-3-100 (files go to Drive through the Business helper; `bizDistance` uses Nominatim) |
| `bizApprovals`, `bizReview`, `bizStatus` | business | What is waiting, one student's records, everyone's standing |
| `bizDecide`, `bizRemind` | bizApprover | Approve or send back; remind students |
| `bizGetSettings` | team | 1-2-3-100 settings |
| `bizSaveSettings` | lead | Change them |
| `bizTemplates` | team | The email templates and the pitch copy address |
| `bizTemplateSave`, `bizSendEmail`, `bizTestEmails` | bizApprover | Change a template; send invitations, thank-yous or the update (one email each, in one batch call); send one test of every template to an address |
| `bizEmails`, `bizBenefits`, `bizBenefitSet`, `bizLogoSet`, `bizPostMark`, `bizSocial`, `bizSocialImage` | business | Sponsor emails queue and log; benefits, logos and posts; the social template and its background |
| `bizSocialSave`, `bizSocialBackground` | bizApprover | Change the captions, upload the background (PNG, 4 MB) |
| `bizPacketUpload` | packetUploader (Operations, leads, web admins) | Upload a packet (PDF, 8 MB) |
| `bizPacket`, `bizPacketFile` | team | The packet and its history; open one |
| `bizBank` | team | The Answer bank |
| `bizPitchSend` | team | Send a pitch email or follow-up with the newest packet attached (via the helper), copy the settings' addresses, mark it sent |
| `bizBankAdd` | team | Add a question and answer (a long answer) |
| `bizRoster` | business | The team members shown in the roster, for the exempt list |
| `bizHelperCheck` | bizApprover | Asks the Drive and mail helper what works |
| `bizBankSave`, `bizBankRemove` | lead | Change it |

### Icarus actions (`icarus.ts`)

Tasks and comments are read and written with the generic `listRecords`, `saveRecord` and `removeRecord` actions above. These actions are for the planning records only a Lead may change.

| Action | Who | Sends | Returns |
| --- | --- | --- | --- |
| `saveIcarusRecord` | lead | `kind`: `milestone`, `event`, `season` or `template`; `record` (`_id` to change one). A season's `current` flag is exclusive: setting it clears it on every other season. A season may name a `githubRepo` | `record` |
| `removeIcarusRecord` | lead | `kind`, `id`. Removing a season also removes its tasks, comments, milestones and the events only it used | |
| `uploadTaskFile` | team | `name`, `mime`, `data` (base64, up to 25 MB; STL, STEP, DXF, PDF, picture, document, archive) | `file` (`name`, `url`: `drive:<id>`). Stored by the team Files helper, area `icarus` (Wix secrets `TEAM_FILES_URL`, `TEAM_FILES_SECRET`) |
| `getTaskFile` | viewer | `taskId`, `url` | `name`, `mime`, `data`: only for a file that is on that task or on one of its comments |

Only the fields listed for each kind in `ICARUS_KINDS` (`icarus.ts`) are saved; anything else in the request is dropped.

| Action | Who | Sends | Returns |
| --- | --- | --- | --- |
| `listTasks` | viewer, Apollo | optional `status` (`open`, `closed` or a status), `assigneeId`, `seasonId`, `search`, `overdue` | `tasks` (up to 200, in number order) |
| `saveTask` | team, Apollo | `task` (`_id` to change one; fields left out are kept) | `task`, numbered like the website (`t43`, `t42.3`) |
| `addTaskComment` | team, Apollo | `taskId`, `body` | `comment` |
| `needsAttention` | viewer, Apollo | | `overdueTasks`, `blockedTasks`, `linesWaitingForSignatures`, `orderedNotReceived`, `partsPendingSetup` |
| `lookupEvent` | team, Apollo | `code` (like `2027casd`) | `event` from The Blue Alliance (nothing saved) |
| `listTeamEvents` | team, Apollo | `year` | `events`: every event Team 6220 is registered for that year |

`refreshEvents` is not an action: it is a [timer job](#timer-and-webhook) that runs once a day and updates the dates of
saved events that came from The Blue Alliance (the team's display name is kept). A change of dates is written to the
history as "dates changed" by "The Blue Alliance"; tasks are never moved automatically. Events that ended more than a
week ago are left alone.

### Archiving and the item limit (`archive.ts`)

Wix allows only 4,000 items across all collections on this site's plan, and a full database refuses every save. See [Data limits](Data-limits) for the why and the runbook. A finished season's rows are packed into one `ops_archive` item; the screens still list them (`listRecords` and attendance read them back in). Every archive is stored, read back and compared **before** the live rows are removed.

| Action | Who | Sends | Returns |
| --- | --- | --- | --- |
| `archiveAttendance` | peopleAdmin | `season` (a school year that is over, like `2025`) | `archived`: sign-ins packed into `att_signins:<season>` |
| `archiveBom` | peopleAdmin | `bomId` (every order finalized) | `archived`: orders, sections and lines packed into `bom:<bomId>`; the BOM stays listed |
| `archiveIcarus` | peopleAdmin | `seasonId` (ended, not the current season) | `archived`: tasks and comments packed into `icarus:<seasonId>`; archived tasks are read-only |
| `restoreArchive` | peopleAdmin | `id` (like `att_signins:2025`) | `restored`: rows put back, then the archive item removed. Needs free items |
| `listArchives` | peopleAdmin | | `archives` (`id`, `kind`, `key`, `name`, `count`) |
| `dataUsage` | peopleAdmin | | `items`, `limit`, `percent`, `level` (`ok`, `warn` from 80%, `high` from 90%, `full`). Home shows web admins a warning from `warn` |

The timer job `archiveOldSeasons` archives the oldest attendance season that is more than a year over, one per run. A full database answers every save with the error `database-full`.

### GitHub actions (`github.ts`)

| Action | Who | Sends | Returns |
| --- | --- | --- | --- |
| `createGithubIssue` | team | `taskId` (the task's project must be connected to a `Team-6220/...` repository) | `task`, now linked |
| `linkGithubIssue` | team | `taskId`, `number` (an issue that already exists in the task's project's repository; not a pull request, not one another task has) | `task`, now linked. Both sides are marked as just synced, so linking changes nothing on either until one is edited |
| `listGithubIssues` | team | `repo` (a `Team-6220/...` repository) | `issues` (`number`, `title`): the open issues, for the `#` list in the task editor |
| `syncGithubNow` | team | | `repos`, `pulled`, `pushed` |
| `setGithubLogin` | team (own); Lead, Mentor, Web Admin (anyone's, with `memberId`) | `login`, optional `memberId` | `person` |

GitHub sync is not an action either; see [Timer and webhook](#timer-and-webhook). For each project whose `githubRepo`
is in the Team-6220 organization it reads the issues changed since the last run, creates tasks for new issues, and
sends tasks changed in Icarus back to GitHub (title, description, open/closed, assignees). If both sides changed, the
newer edit wins and the other version is written to the task's history. Closing or reopening from Icarus also posts a
comment on the issue naming who did it. Pull requests are skipped, and nothing is ever deleted on either side. Setting
the Wix secret `GITHUB_SYNC_PAUSED` to `yes` stops it at once. Tests: `packages/data/test/github-sync.test.ts`.

Each app adds its own actions as it is built. To add one: write the function in the right file, then add one line to
`ACTIONS` in `handler.ts` saying who may call it.

**Subteams.** A subteam is a Wix badge called `Subteam: <name>`. The server reads the list of subteams from those
badges, and `changeSubteams` (`shared.ts`) is the only code that assigns or removes a badge. It only looks at badges
whose title starts with `Subteam: `, so nobody can use this API to get `Lead`, `Mentor` or `Team Member`.

**History.** The actor on every history line is the verified member (or Apollo). A name sent in the request is
ignored.

## Apollo

Apollo is the team's Hermes agent. It posts to `https://www.team6220.org/api/ops` and sends `apiKey` (no cookie):

```json
{ "action": "nextNumber", "apiKey": "<Apollo's key>", "kind": "task" }
```

- Only actions marked `agent: true` in `ACTIONS` answer to Apollo. Anything else is `forbidden`.
- Everything Apollo does is recorded under the **Apollo user** (`actorId: "apollo"`, `actorName: "Apollo"`,
  `actorIsAgent: true`).
- The server stores only the SHA-256 of the key (the Wix secret `APOLLO_KEY_SHA256`). To replace the key, change that
  secret; no new deployment is needed.

Actions open to Apollo today:

| Action | Sends | Returns | Example |
| --- | --- | --- | --- |
| `nextNumber` | `kind` | `number` | `{ "action": "nextNumber", "apiKey": "...", "kind": "task" }` → `{ "ok": true, "number": 43 }` |
| `saveLine` | `line`: `sectionId`, `name`, `link`, `vendorPartNumber`, `unitCost`, `quantity`, `comments` (`_id` to change one) | `line`, `signaturesCleared` | `{ "action": "saveLine", "apiKey": "...", "line": { "sectionId": "...", "name": "NEO Vortex", "unitCost": 90, "quantity": 4, "link": "https://..." } }` |
| `receiveLines` | `items`: list of `lineId`, `quantity`, optional `inventoryItemId`, and `addToInventory: true` to add the quantity to the linked Inventory part | `lines` | `{ "action": "receiveLines", "apiKey": "...", "items": [{ "lineId": "...", "quantity": 4, "addToInventory": true }] }` |
| `linkLineToInventory` | `lineId`, `inventoryItemId` | `line` | `{ "action": "linkLineToInventory", "apiKey": "...", "lineId": "...", "inventoryItemId": "PT-..." }` |

Also open to Apollo: `addPlaceholder` (`name`, `quantity`, `link`, `note`, `itemType`, `sourceNote`), `bomArriving` and `bomWaiting`.

Apollo reads BOMs, orders, sections and lines from the Wix collections (`bom_boms`, `bom_orders`, `bom_sections`,
`bom_lines`, `bom_placeholders`, `bom_vendors`, `bom_preferences`). It cannot sign, approve or mark ordered.

**Receiving into Inventory.** With `addToInventory: true`, the server adds the quantity to the line's linked
Inventory part (its `inventoryItemId`, sent now or remembered from before). If the line isn't linked to a part, the
whole request is refused and nothing is received: Apollo must ask a person which part it is (team decision), or
receive without `addToInventory`. Every item is checked before any is saved. Apollo can't create Inventory parts yet.

| Action | Sends | Returns | Example |
| --- | --- | --- | --- |
| `listTasks` | see the Icarus table | `tasks` | `{ "action": "listTasks", "apiKey": "...", "status": "open", "overdue": true }` |
| `saveTask` | `task` | `task` | `{ "action": "saveTask", "apiKey": "...", "task": { "title": "Order bearings", "subteams": ["Manufacturing"], "dueDate": "2027-01-20" } }` |
| `addTaskComment` | `taskId`, `body` | `comment` | `{ "action": "addTaskComment", "apiKey": "...", "taskId": "...", "body": "Reminder: due Friday" }` |
| `needsAttention` | | the summary | `{ "action": "needsAttention", "apiKey": "..." }` |
| `lookupEvent`, `listTeamEvents` | `code` / `year` | `event` / `events` | `{ "action": "listTeamEvents", "apiKey": "...", "year": 2027 }` |

`packages/data/test/apollo.test.ts` runs these against this code, including the things Apollo is refused.

This table is the contract Apollo's tools are written against. When an action is opened to Apollo, add its row here
in the same pull request.

## Timer and webhook

Wix hosting has no scheduler, and a request may only make 20 calls, so long jobs are small and something outside calls them.

| Endpoint | Called by | Does |
| --- | --- | --- |
| `POST /api/ops-timer` `{ "job": "syncGithub" }` | The Apps Script clock every 5 minutes (its `setupTriggers` makes all seven triggers) ([ops-timer](https://github.com/Team-6220/team6220.org/blob/main/backend/apps-script/ops-timer/README.md)) | Sends Icarus changes to GitHub, and brings in anything the webhook missed. Reads at most 3 pages of issues per repository and pushes as many tasks as fit; the next run carries on |
| `POST /api/ops-timer` `{ "job": "archiveOldSeasons" }` | The same clock, daily at 3 am | Packs the oldest attendance season that is more than a year over into the archive, to stay under Wix's item limit ([Data limits](Data-limits)). Needs its trigger: run `setupTriggers` again after adding it |
| `POST /api/ops-timer` `{ "job": "refreshEvents" }` | The same clock, once a day | Refreshes saved events' dates from The Blue Alliance |
| `POST /api/ops-timer` `{ "job": "sendDeliveries" }` | The same clock, every 5 minutes | Sends Discord notifications that are waiting, retries failed ones, and sends each person's quiet-hours messages as one when their quiet hours end |
| `POST /api/ops-timer` `{ "job": "runRsvpReminders" }` | The same clock, daily at 8 am | RSVP reminders to team members who haven't finished a form, the lead summary the morning it is due. Its own job because of the Wix call budget. See [Operations RSVP](Operations-RSVP#reminders) |
| `POST /api/ops-timer` `{ "job": "runBizReminders" }` | The same clock, daily at 8 am | Business: 1-2-3-100 deadline reminders to students who are behind, and pitch follow-ups that are due. Its own job because of the Wix call budget. See [Operations Business](Operations-Business#notifications) |
| `POST /api/ops-timer` `{ "job": "runReminders" }` | The same clock, every 15 minutes | Tasks due tomorrow or overdue, BOM lines waiting for a signature (one summary a day per mentor or booster), orders past their expected arrival. Each has a dedupe key, so nothing is sent twice |
| `GET /api/sponsorship-packet.pdf` | The main site's Sponsors page, and anyone with the address | The newest sponsorship packet uploaded in Business (no sign-in; cached 10 minutes). Redirects to `public/sponsorship-packet.pdf` until one is uploaded |
| `GET /api/calendar.ics` | Google Calendar and Apple Calendar (and anyone with the address) | The public calendar as an .ics feed: public meetings, competitions, events and breaks, with no notes, shifts or supervisors. No sign-in; cached for 15 minutes. Month → Export calendar links to it |
| `POST /api/github-hook` | GitHub, when an issue changes | Brings that repository's change into Icarus at once |

The timer sends the header `x-timer-secret` (the Wix secret `OPS_TIMER_SECRET`); the webhook is checked with GitHub's
HMAC signature (the Wix secret `GITHUB_WEBHOOK_SECRET`). Without the secrets set, both answer 401 and do nothing.

## Setup

Once, by someone with Wix admin and the team Google account.

1. **Wix badges.** In Wix → Site Members → Badges, create (exact titles): `Mentor`, `Booster`, `Supervisor`, `Lead`, `Guest`,
   `Alumni`, and one per subteam: `Subteam: Design`, `Subteam: Manufacturing`, `Subteam: Programming`, `Subteam: Electrical`,
   `Subteam: Operations`. `Team Member` and `Web Admin` already exist.
2. **Wix collections.** In Wix → CMS, create these with the listed permissions. The server writes with elevated
   permissions, so "Admin" write is enough for it (this is also what makes the badge checks real rules):

   | Collection | Read | Insert / update / remove | Fields |
   | --- | --- | --- | --- |
   | `ops_counters` | Site members | Admin | `key` (text), `next` (number), `since` (text: where GitHub sync stopped, one row per repository) |
   | `ops_history` | Site members | Admin | `recordKind`, `recordId`, `actorId`, `actorName`, `action`, `summary`, `at`, `type` (text: what happened, for notifications, for example `person.approved`); `data` (object); `actorIsAgent` (boolean) |
   | `ops_projects` | Site members | Admin | `number` (number); `name`, `description`, `status`, `githubRepo`, `startDate`, `endDate`, `color` (text, like `#2fb8a6`, or empty); `subteams` (tags) |
   | `ops_people` | Site members | Admin | `memberId`, `name`, `customName`, `firstName`, `lastName`, `username`, `githubLogin`, `discordName`, `signupRole`, `photoUrl`, `discordId`, `discordDmChannelId` (text); `subteams` (tags); `active`, `deleted` (boolean); `prefs`, `notificationPrefs`, `supervisor` (object: the Calendar's supervisor paperwork) |
   | `ops_roster` | **Admin** | Admin | `studentId`, `firstName`, `lastName`, `grade`, `subteam`, `memberId` (text); `active` (boolean). Student IDs are private: never readable by members |
   | `ops_notifications` | **Admin** | Admin | `recipientId`, `kind`, `title`, `text`, `url`, `recordKind`, `recordId`, `createdAt`, `readAt`, `dedupeKey`, `expiresAt`, `discord`, `discordError`, `sentAt`, `push` (text); `discordTries` (number) |
   | `ops_archive` | **Admin** | Admin | `kind` (`attendance`, `bom` or `icarus`), `key`, `name` (text); `count` (number); `rows` (object or array: the archived rows). One item per archived season or BOM; see [Data limits](Data-limits) |
   | `ops_link_codes` | **Admin** | Admin | `memberId`, `kind`, `hash`, `expiresAt` (text) |
   | `cal_events`, `cal_shifts` | **Admin** | Admin | See [Operations Calendar](Operations-Calendar#data). Members read them through `listRecords` |
   | `att_signins`, `att_kiosks`, `att_settings` | **Admin** | Admin | See [Operations Attendance](Operations-Attendance#data). Only the server reads or writes them |
   | `rsvp_forms`, `rsvp_answers`, `rsvp_settings` | **Admin** | Admin | See [Operations RSVP](Operations-RSVP#data). Only the server reads or writes them |
   | `biz_sponsors`, `biz_grants`, `biz_settings`, `biz_choices`, `biz_restaurant`, `biz_student_grants`, `biz_pitches`, `biz_merch_sales`, `biz_templates`, `biz_answers`, `biz_emails`, `biz_benefits`, `biz_posts`, `biz_social`, `biz_packets` | **Admin** | Admin | See [Operations Business](Operations-Business#data). Only the server reads or writes them |

   BOM (same permissions for all four: read Site members, write Admin):

   | Collection | Fields |
   | --- | --- |
   | `bom_boms` | `name`, `season`, `status` (text) |
   | `bom_orders` | `bomId`, `projectId`, `customName`, `createdAt` (text); `sequence` (number) |
   | `bom_sections` | `orderId`, `vendor`, `orderDate`, `expectedArrival` (text); `sortOrder`, `finalTotal` (number); `approval`, `orderedBy` (object) |
   | `bom_lines` | `sectionId`, `name`, `link`, `vendorPartNumber`, `comments`, `orderedAt`, `receivedAt` (text); `unitCost`, `quantity`, `receivedQty` (number); `requestedBy`, `receivedBy` (object); `signatures` (array); `inventoryItemId` (text) |

   Icarus:

   | Collection | Read | Write | Fields |
   | --- | --- | --- | --- |
   | `icarus_tasks` | Site members | **Site members** | `number`, `parentId`, `title`, `description`, `projectId`, `status`, `startDate`, `dueDate`, `notes`, `seasonId`, `createdBy`, `updatedAt` (text); `subteams`, `ownerIds`, `blockedBy`, `related` (tags); `needs` (array; each `{ itemId, name, quantity, received }`); `githubIssue` (object); `labels` (tags); `files` (array of `{ name, url }`) |
   | `icarus_comments` | Site members | **Site members** | `taskId`, `authorId`, `authorName`, `body`, `at` (text); `files` (array of `{ name, url }`) |
   | `icarus_milestones` | Site members | Admin | `name`, `date`, `seasonId`, `eventId` (text); `subteams` (tags) |
   | `icarus_events` | Site members | Admin | `code`, `displayName`, `officialName`, `startDate`, `endDate`, `location`, `source` (text) |
   | `icarus_seasons` | Site members | Admin | `name`, `startDate`, `endDate`, `githubRepo` (text); `eventIds` (tags); `current` (boolean: the season everyone sees; only one) |
   | `icarus_templates` | Site members | Admin | `name` (text); `tasks`, `milestones` (array) |

3. **Wix secrets.** Wix dashboard → Developer Tools → Secrets Manager. Each is read only when an action needs it, so
   all are optional until you use the feature. Never put a value in the repo:

   | Secret | For |
   | --- | --- |
   | `APOLLO_KEY_SHA256` | Apollo. Make a long random key (32 or more characters), store its SHA-256 (hex) here, and give the key itself only to Apollo |
   | `TBA_KEY` | A read key from your account page on The Blue Alliance, for looking events up |
   | `TEAM_NUMBER` | Optional; defaults to 6220 |
   | `GITHUB_TOKEN` | GitHub sync, see below |
   | `GITHUB_SYNC_PAUSED` | `yes` stops GitHub sync at once |
   | `GITHUB_WEBHOOK_SECRET` | A long random text; the same value goes into the GitHub webhook |
   | `OPS_TIMER_SECRET` | 20 or more random characters; the same value goes into the timer script |
   | `BIZ_FILES_URL`, `BIZ_FILES_SECRET` | The Business Drive and mail helper's `/exec` address and its secret, for 1-2-3-100 uploads and sponsor emails. See [Operations Business](Operations-Business#the-drive-and-mail-helper-backendapps-scriptbiz-files) |
   | `DISCORD_BOT_TOKEN` | The Discord bot's token, the same one Apollo has on the Pi, for sending notifications. When it's replaced, change it in both places |
   | `DISCORD_CLIENT_ID` | The bot application's ID (Discord Developer Portal → the application → General Information), for "Link with Discord" |
   | `DISCORD_CLIENT_SECRET` | Developer Portal → OAuth2 → Client secret, for "Link with Discord" |

   **Discord.** In the Developer Portal, under the bot's application → OAuth2 → Redirects, add
   `https://www.team6220.org/api/discord-link/callback`. Preview links can't use "Link with Discord" (their address
   changes); the `/link` code works everywhere. Channel posts go to the channel IDs in `DISCORD_CHANNELS` in
   `packages/data/src/config.ts` (#team-announcements and #apollo-updates; they aren't secret).

   **GitHub token.** Make a fine-grained personal access token on a team bot account that is a member of Team-6220
   (not a student's own account: every synced change on GitHub shows as that account). Resource owner: Team-6220;
   repository access: all repositories; permissions: **Issues: read and write** (Metadata: read is added for you).
   Set an expiry and put a reminder in the team calendar to replace it. An organization owner may have to approve
   the token.
4. **The clock.** Set up [backend/apps-script/ops-timer](https://github.com/Team-6220/team6220.org/blob/main/backend/apps-script/ops-timer/README.md): it calls
   `syncGithub` every 5 minutes and `refreshEvents` once a day.
5. **GitHub webhook.** GitHub → Team-6220 → Settings → Webhooks → Add webhook: payload URL
   `https://www.team6220.org/api/github-hook`, content type `application/json`, the secret from step 3, and only the
   **Issues** event. GitHub's "Recent deliveries" tab shows each answer (200 is good, 401 means the secrets differ).

6. **Locking the collections (done 2026-11-21).** The server does every read and write the apps make, with a role check,
   so Wix's own permissions are tightened so nobody can go around it. It was done only **after** the old static apps (the
   Pages site) were retired, because they read and wrote these collections straight from the browser and would have stopped
   working. If you add a collection, set it like this from the start (Wix → CMS → the collection → Permissions, or the Data
   Permissions API; "Admin" is `PRIVILEGED` in the API):

   | Collections | Read | Insert / update / remove |
   | --- | --- | --- |
   | `icarus_tasks`, `icarus_comments`, `production_parts`, `production_events` | Admin | Admin |
   | `bom_*`, `ops_history` | Admin | Admin |
   | `ops_projects`, `ops_people`, `ops_counters`, `icarus_milestones`, `icarus_events`, `icarus_seasons`, `icarus_templates`, `ops_archive` | Admin | Admin |
   | `inventory_*` (Inventory reads straight from Wix) | Site members | Admin |

   Test it after a change: a member who calls the Wix Data API directly must be refused for every collection that is not
   an inventory one, and the apps must still work for each role. (Tested 2026-11-21 as Guest only, Team Member, and no
   badges: all refused directly; the server answered each role as the table above says; a member with no badges is refused
   everything by the server.) To undo it, put the old permissions back: read **Site members** everywhere, and write
   **Site members** on `icarus_tasks`, `icarus_comments` and the `inventory_*` collections (Production's two collections are written only by the server).

There is nothing to deploy: the server is part of the website; it goes live with each release ([Deploy and CI](Deploy-and-CI#releasing-to-the-live-site)).
On the static build (`pnpm dev`, tests) there is no `/api`, so the apps only work in demo mode (`?demo=lead`).

---
_Moved from `docs/operations/SERVER.md` in the repo on 2026-11-21. This wiki page is now the source of truth._
