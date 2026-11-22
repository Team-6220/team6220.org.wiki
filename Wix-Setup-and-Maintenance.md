# Wix setup and upkeep

Everything in Wix that the code depends on, why it matters, and what to do each season. Wix chores are done in the
**Wix dashboard** (log in at <https://manage.wix.com> with a web admin account and open the site
"Los Al Robotics | FRC Team 6220"). Nothing here can be changed from this repo.

> **A warning about menu names.** The exact menu paths below are the ones recorded in [History: Phase 0](History-Phase-0) on
> Nov 9, 2026. Wix renames and moves menus fairly often. If a path no longer matches, use the dashboard's search box
> and the keywords in **bold**, or the Wix help center. Anything we could not confirm from the repo is marked *(check)*.

Contents: [Who can administer Wix](#who-can-administer-wix) · [Site members](#site-members-and-approving-people) ·
[Badges](#badges) · [Headless client and redirect URIs](#headless-client-and-redirect-uris) ·
[CMS collections](#cms-collections) · [API keys](#api-keys) · [Domain and DNS](#domain-and-dns) ·
[Forms](#forms-and-emails) · [Each season](#what-to-do-each-season) · [If something breaks](#if-something-breaks)

## Who can administer Wix

Three shared web admin accounts are admins on the Wix site, and the same three are owners of the GitHub organization,
all with 2FA on and the recovery codes stored where two leads or a mentor can reach them, so graduating seniors never
lock the team out: `losalfrc@gmail.com`, `operations@team6220.org`, `programming@team6220.org`
([History: Phase 0](History-Phase-0), items 2 and 8). Wix **admins** (people who edit the Wix site) are a different list from
**site members** (people who log in to the website).

## Site members and approving people

**What it is.** A *site member* is a person with a login on team6220.org. They sign in with **Google** (any Gmail; no
`team6220.org` address needed); Wix runs the Google sign-in itself, so there are no Google keys to manage.

**The one setting that matters:** Dashboard → **Settings → Site member settings → Signup & login security → "Who can be a
site member?"**. Since 2026-11-21 it is **"Everyone who signs up"**: anyone with a Google account can create a member
record, with no approval step. This is safe because a new member has **no badges**, and the server refuses a member with no
badges everything, and the Wix collections are locked ([Architecture](Architecture#where-security-really-lives)). To
require approval again, pick **"Only people I manually approve"** on that page; new signups then wait in the **Pending**
tab of the Member List until you approve them.

**Giving a new person access:**

1. They go to `/apps` on the site, press **Sign in**, and choose Google. This creates their member record, and `/apps`
   asks them to **finish their profile**. A student whose student ID and last name match the team roster is approved,
   given `Team Member` and their subteam badges straight away, and nothing below is needed. (A Lead, Mentor or Web Admin
   imports the roster once a year with the `importRoster` action; see [Operations Server](Operations-Server#your-own-account-accountts).)
   Everyone else (supervisors, mentors, boosters, alumni, students not on the roster) continues below.
2. In the Wix dashboard open **Customers & Leads → Contacts → Site Members**. Find them (by name or Google email).
3. Open the person, find **Badges → Assign Badge**, and give them the badge(s) for their role, usually **`Team Member`**
   ([Badges](#badges)). A badge takes effect immediately.
4. Ask them to reload `/apps`. The Attendance API caches a member's check for up to 5 minutes, so an Attendance change
   may take that long.

**When someone leaves: make them alumni, don't remove them.** Replace their `Team Member` (and `Lead`, subteam and admin)
badges with **`Alumni`**. Their name stays on old tasks, orders and history, and they can be reached later. Their access
to the apps ends at once; the Attendance API notices within about 5 minutes. Block or remove a member only for someone
who should never have had an account (a stranger, spam).

## Badges

Badges are the roles. Create them under Dashboard → **Settings → Site member settings → Member badges → Manage Badges**.
The titles must match **exactly**, because code compares text:

| Badge title | Constant in `packages/data/src/config.ts` | Who has it | What it unlocks |
| --- | --- | --- | --- |
| `Team Member` | `BADGES.teamMember` | Every student/mentor on the team | Everyday work in the apps: tasks, parts, BOM lines, inventory edits |
| `Attendance Admin` | `BADGES.attendanceAdmin` | Leads who run meeting sign-in | Opening and closing the attendance kiosk |
| `Web Admin` | `BADGES.webAdmin` | The webmasters | The Site Manager app; changing anyone's subteams |
| `Guest` | `BADGES.guest` | Invited guests | View only, and only the apps marked for guests (Icarus and Inventory). Ignored if the person also has `Team Member` or a higher badge |
| `Mentor` | `BADGES.mentor` | Mentors | Operations apps: signing BOM lines and buying; changing anyone's subteams |
| `Booster` | `BADGES.booster` | Booster club members who order for the team | Operations apps: the same BOM rights as Mentor |
| `Supervisor` | `BADGES.supervisor` | Adults who only need to look | Operations apps: view only |
| `Lead` | `BADGES.lead` | Subteam leads and captains | Operations apps: planning (projects, milestones, templates, BOMs) |
| `Alumni` | `BADGES.alumni` | Graduated members (they are never removed) | The Calendar (once it is built, step 2 of the apps overhaul), nothing else; keeps their name on old records |
| `Subteam: Design`, `Subteam: Manufacturing`, `Subteam: Programming`, `Subteam: Electrical`, `Subteam: Operations` | (found by the `Subteam: ` prefix) | Members of that subteam | `Subteam: Operations` also opens the Business app (with Leads, Mentors and Boosters). Members pick their own in Account; the ops API is the only code that assigns them |

(An `Inventory Manager` badge was created and later dropped: every Team Member can edit inventory, a team decision from
Nov 2026. You can delete it from Wix if it is still there.)

**Giving or removing a badge:** open the person in the Member List and add or remove the badge *(check where Wix
puts it)*.

**Adding a new role:** create the badge here with its exact title, add the title to `BADGES` in
`packages/data/src/config.ts`, and use the constant in code ([Add an App](Add-an-App#4-decide-who-can-use-it-login-and-badges)).
If an Apps Script backend checks the badge by name, update it too (the attendance API has the titles near the top of
`backend/apps-script/attendance-api/Code.gs`).

**Remember:** the check that truly blocks people runs on the server (`/api/*` and the attendance API), on every request, from
the person's current badges. The checks in the browser only hide buttons. Which badge allows which action is the table in
[Operations Server](Operations-Server#who-can-do-what).

## Headless client and redirect URIs

**What it is.** Our website's JavaScript is allowed to log people in and read Wix data because the site has a
**headless (OAuth) client**. Its **client ID** is committed in `packages/data/src/config.ts` as `WIX_CLIENT_ID`. It is
public and not a secret. The live client is **CompanionApp…** (client ID `74e98aee-3daa-4452-bf00-f13523cae9c5`, created by
the migration; `wix env pull` writes it into `.env.local`). The earlier prototype client (`WebsiteFromGitHub`,
`38a0b75d-6959-4630-ac13-73004c094181`) is retired and can be deleted.

**Where:** Dashboard → **Settings → Development & integrations → Headless Settings** → our client → **Settings → URLs**.

**Allowed redirect domains and redirect URIs.** After a member logs in, Wix sends the browser back to an address. It will
only use addresses on these lists, and they must match **exactly** (scheme, host, port, path). The lists today:

| Value | Kind | Used for |
| --- | --- | --- |
| `https://www.team6220.org` | domain | The live site |
| `https://www.team6220.org/api/auth/callback` and `.../api/auth/logout-callback` | redirect URIs | Login and logout on the live site (added 2026-11-21) |
| `https://headless-aamlobxqvgt-losalteam6220-140d.wix-site-host.com` (plus a `*-headless-...` wildcard) and its `/api/auth/callback` and `/api/auth/logout-callback` | domain and URIs | Wix preview links |
| `http://localhost:4321` and its `/api/auth/callback` and `/api/auth/logout-callback` | domain and URIs | Running `pnpm dev` on your computer |

On the Wix build, login and logout go through `/api/auth/*`, which Wix's Astro integration provides. (`/apps/login/callback`
and `LOGIN_CALLBACK_PATH` in `packages/data/src/config.ts` are left over from the browser-side login of the old
prototype; check that nothing uses them before deleting.)

**When to add one:** any time the site is served from a new address and people must log in there: a different local port
(`pnpm dev` picks another port if 4321 is busy), a new preview host, or a new domain. Add the origin as an allowed
domain **and** `<origin>/api/auth/callback` and `<origin>/api/auth/logout-callback` as authorization redirect URIs. If you
skip this, login fails with a redirect URI error ([Troubleshooting](Troubleshooting#redirect-uri-rejected)). Changes take
a few minutes to apply.

**If the client is ever re-created,** the client ID changes in three places: `WIX_CLIENT_ID` in
`packages/data/src/config.ts`, the `WIX_CLIENT_ID` GitHub environment secret, and the `WIX_CLIENT_ID` Script Property (or the
default in `Code.gs`) of the attendance API. If the attendance Script Property still holds an old client ID, the kiosk says
"Your sign-in has expired" however often you sign in.

## CMS collections

A **collection** is a table in the Wix **CMS** (Dashboard → **CMS**). Rules:

- **Name them with an app prefix**: `inventory_parts`, `scouting_matches`.
- **Permissions (locked 2026-11-21):** the Icarus, BOM, Ops (`ops_*`) and `production_parts` collections are **Admin** for
  read, insert, update and remove; the `inventory_*` collections are read **Site members**, write **Admin**. Never
  "Anyone". The server writes with elevated rights, so Admin-only is enough for it, and nobody can go around its badge
  checks by calling Wix's Data API directly. A signed-in member *can* read `inventory_*` directly; that is accepted.
  (`apps/inventory/docs/DATA-MODEL.md` explains the permission levels.) **To undo the lock:** set read back to Site
  members everywhere, and write back to Site members on `icarus_tasks`, `icarus_comments`, `production_parts` and the
  `inventory_*` collections.
- **Set permissions with the Data Permissions API or in the CMS** (CMS → the collection → Permissions). When you add a
  collection for a new app, set it Admin/Admin from the start and reach it only through `/api`.
- **Define collections in code** so they can be recreated. Inventory's are described in
  `packages/data/src/inventory/schema.ts` (17 `inventory_*` collections, including `inventory_meta`).

**Inventory's collections** exist on the live Wix site with the team's data imported (Nov 2026, per
`apps/inventory/README.md`). If they were ever lost or you need a copy on another site, the one-time script
`apps/inventory/scripts/import-from-sheet.mjs` can create them (`--create-collections`) and fill them from CSV exports
of the old Google Sheet; the exact steps are in [apps/inventory/README.md](https://github.com/Team-6220/team6220.org/blob/main/apps/inventory/README.md#going-live-needs-a-human-with-wix-admin-access).
`node apps/inventory/scripts/import-from-sheet.mjs --print-schema` prints the definitions so you can also create them by
hand in the dashboard.

**A new app's collections:** create them (by hand or by script), set the permissions above, and write the access code in
`packages/data` ([Add an App](Add-an-App#5-add-the-data-layer)). Note the CMS storage limit (about 10 GB, per
the plan): do not store photos there. Apps that take photos (Inventory) are meant to put the file in Google Drive and
only a link in the CMS.

## API keys

An **API key** lets a script act as the site owner. It is powerful and **must never be committed** to this public repo,
put in a `.env` file that is committed, or shipped to a browser.

**CI uses one.** The Wix CLI in the preview and release workflows logs in with an API key stored as the secret `WIX_API_KEY` in
the GitHub environment `wix` (repo Settings → Environments), next to `WIX_CLIENT_ID`, `WIX_CLIENT_INSTANCE_ID`,
`WIX_CLIENT_PUBLIC_KEY` and `WIX_CLIENT_SECRET` ([Deploy and CI](Deploy-and-CI#secrets)). That key lives in the Wix account of
`losalfrc@gmail.com` (Account → API Keys). When you rotate it, update the GitHub secret, then revoke the old key. An older
key named "Wix CLI for Claude" in `programming@team6220.org` is no longer used and should be deleted.

**Local development** uses `.env.local` from `wix env pull`, which also holds a client secret and is git-ignored.

**Server-only secrets** (the timer and webhook secrets, the Apollo key hash, the GitHub App and token, the TBA key, the
Discord bot token and OAuth client) live in
**Wix Secrets Manager** (Dashboard → Developer Tools → Secrets Manager); the names and what each is for are in
[Operations Server](Operations-Server#setup). For a one-off script, put `WIX_API_KEY` and `WIX_SITE_ID` in your shell for
that single run, then `unset` them and **revoke the key** afterwards. Never commit one.

## Domain and DNS

`team6220.org` was bought through Wix, so **all DNS changes are made in Wix**: Dashboard → **Domains → team6220.org →
Manage DNS Records**. The records that matter now:

- the three **A** records for `team6220.org` and the **CNAME** `www` → `cdn3.wixdns.net` (these serve the website;
  `team6220.org` redirects to `www.team6220.org`),
- the **MX / TXT** records for team email and Google (SPF, site verification), and
- the **TXT** record `_github-pages-challenge...` that once verified the domain for GitHub Pages (harmless; can stay).

**Do not touch the A, CNAME, MX or TXT records** unless you know what they do: the website and team email depend on them.
The `dev` CNAME (`dev.team6220.org` → `team-6220.github.io`) that served the old prototype was **deleted on 2026-11-21**.
`public/CNAME` in the repo still says `dev.team6220.org`; it does nothing any more and can be deleted in a cleanup.

## Forms and emails

The public site has **three forms**, all stored in **Wix Forms** (Dashboard → **Customers & Leads → Forms & Submissions**):

| Form | Where on the site | What it is |
| --- | --- | --- |
| Interest form (Join the team) | The newsletter signup on `/about/join` | Name, email, student or parent, grade, interests |
| Sponsor and donation inquiry | `/sponsors` ("Ask about sponsoring") | Name, company, email, phone, message |
| Volunteer | `/sponsors` ("Volunteer with us") | Name, email, phone, role (mentor, parent, alumni), background, availability |

The page script (`sites/main/scripts/site-b.js`) sends each submission to the Wix Forms API with a visitor token; Wix emails
every submission to **operations@team6220.org** and keeps it under Forms & Submissions. The form IDs are at the top of the
forms section of that script. To test, submit each once and check the email arrives and the row appears in Wix; delete the
test rows afterwards. A design for one Google Group per topic is in
[History: Migration Plan](History-Migration-Plan) (not built); when it is, update group membership in Google Workspace each
season, not in Wix.

## What to do each season

Do this after the season ends and again before kickoff. Items from the plan are marked (plan); the rest are sensible
checks.

1. **Members** (plan): in the Member List, give graduated members `Alumni` in place of `Team Member` (don't remove them);
   import this year's roster so new students are approved when they finish their profile. Remove old leads' `Attendance Admin` / `Web Admin` /
   `Lead` badges and give them to the new leads. Check the **Pending** tab is empty.
2. **Admin accounts**: confirm someone current can log in to all three shared accounts and has the 2FA recovery codes.
   Rotate passwords if a former student knew them. Confirm GitHub org owners and the `webmasters` team are current.
3. **Attendance Sheet**: make sure the account that owns the attendance API Apps Script still exists and has edit access
   to the Sheet ([Apps Script Backends](Apps-Script-Backends)).
4. **API keys**: revoke any key you no longer use.
5. **Redirect URIs**: remove addresses that no longer serve the site; add new ones before they are needed.
6. **Google Groups** (plan, when forms exist): update membership.
7. **Site content**: new robot, sponsors, summer camp switch and links, merch ([Cookbook Small Changes](Cookbook-Small-Changes)).
8. **Dependencies and GitHub alerts**: merge or close Dependabot pull requests; read any security alerts.

## If something breaks

- **The whole site or sign-in is broken after a release:** Dashboard → **Settings → Development & integrations → Headless
  Settings → Switch Back** restores the previous site. Then fix the problem on a pull request and release again
  ([Deploy and CI](Deploy-and-CI#releasing-to-the-live-site)).
- **Someone cannot get in:** check they have a badge ([Badges](#badges)); a member with no badges is refused everything on
  purpose.
- **Login shows a redirect error:** add the address to the headless client ([above](#headless-client-and-redirect-uris)).
- **The attendance kiosk says "sign-in expired":** the `WIX_CLIENT_ID` Script Property of the attendance API holds an old
  client ID ([above](#headless-client-and-redirect-uris)).
- **GitHub task sync misbehaves:** add a Wix secret `GITHUB_SYNC_PAUSED` with the value `yes` to stop it at once; remove the
  Apps Script triggers or the GitHub webhook to stop it at the source ([Operations Server](Operations-Server#timer-and-webhook)).
- **The collection lock breaks an app:** put the old permissions back (see [CMS collections](#cms-collections)).

How the move onto Wix hosting was done, step by step, is in [History: Go-Live](History-Go-Live) and
[History: Migration Plan](History-Migration-Plan).

---
_Moved from `docs/WIX-SETUP.md` in the repo on 2026-11-21. This wiki page is now the source of truth._
