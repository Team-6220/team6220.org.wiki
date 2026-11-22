# Information management and continuity

Where the team keeps what it knows, who owns the accounts, and why the team builds its own apps. This is the "why" behind
the tools. The rules for *building* an app are in [App design rules](App-Design-Rules).

> **How to read it.** Statements about where things live and who manages accounts come from the team's own stated rules
> (issue #266). Statements about the apps come from the [Migration plan](History-Migration-Plan) and the app pages. Anything
> marked **To confirm** is an inference that the team has not confirmed; please correct or delete it.

## The one-sentence rule

> **Apps** hold anything the team, parents, boosters and others will use many times every season. **Google Drive** documents
> knowledge, provides resources and makes education easier. **Discord** is for communication and documentation.
> **Onshape** and **GitHub** are separate, and the only other main places we store knowledge and open often.

## Where things live

| Place | What belongs there | Notes |
| --- | --- | --- |
| **The team apps** (`team6220.org/apps`) | Tools used repeatedly all season: tasks (Icarus), purchasing (BOM), part making (Production), parts and tools (Inventory), meeting sign-in (Attendance) | One login, one dashboard. See [App design rules](App-Design-Rules) |
| **Google Drive / Google Workspace** | Knowledge, resources, how-tos, education material | **Everything in the Workspace is shared with the team drive**, except information students should not see (for example private information for the booster club). Leads-only material lives in a **restricted Drive folder owned by `losalfrc@gmail.com`**, shared only with the current leads (decided 2026-11-22). Owning it from the shared account means it never leaves with a graduating lead |
| **Discord** | Day-to-day communication, and documentation that is part of the conversation | |
| **Onshape** | CAD | |
| **GitHub** | Code, issues, and this wiki (the website's documentation) | The repo is public, so nothing private goes here |
| **Wix** | The live website, the member login, and the database the apps use | Not where people write documents. See [Wix setup and maintenance](Wix-Setup-and-Maintenance) |

Rule of thumb: if people will open it again and again during the season, it should be an app. If it explains something or
teaches something, it belongs in Drive (or this wiki, if it is about the website and apps). If it is a conversation, it is Discord.

## Accounts and who can get in

The goal is that no knowledge or control is lost when a student graduates.

- **`losalfrc@gmail.com`** and **`admin@team6220.org`** should be able to manage everything.
  - `losalfrc@gmail.com` should have everything a captain needs and access to as much as possible, including most team accounts
    that are not subteam-specific. For example, the Wix site, the CI API key and the attendance API script are on it.
  - `admin@team6220.org` keeps control of, and access to, all the other `@team6220.org` accounts.
- **Shared accounts own shared things**, never a student's own account. Examples today: Claude and the **Ops Timer** Apps Script
  are on `programming@team6220.org`; the **attendance API** Apps Script is on `losalfrc@gmail.com`; some other Apps Script
  projects are on other accounts. A script is only visible to its owner, so know which account holds which
  ([Apps Script backends](Apps-Script-Backends#the-three-projects)).
- **2FA** is on for the shared accounts and the **recovery codes** are stored where two leads or a mentor can reach them
  ([History: Phase 0](History-Phase-0)).
- **Wix admins** (people who edit the Wix site) are a different list from **site members** (people who log in to the website),
  and both are different from **GitHub** access ([Wix setup and maintenance](Wix-Setup-and-Maintenance#who-can-administer-wix)).
- **Students and families sign in with any Google account.** Access in the apps comes from **badges** that a Web Admin or Lead
  gives, not from having a `team6220.org` address.

## Continuity: what to do each season

1. **Make graduated members alumni** (swap `Team Member` for `Alumni`; never remove them), clean up badges, and import this
   year's roster so new students are approved when they sign in. Update who can open the leads-only Drive folder on
   `losalfrc@gmail.com`: add the new leads and remove the old ones
   ([Wix setup and maintenance](Wix-Setup-and-Maintenance#what-to-do-each-season)).
2. **Check the shared accounts**: someone current can sign in to each, and has the 2FA recovery codes. Rotate passwords if a
   former student knew them.
3. **Check who owns each Apps Script**, and that the attendance Sheet still has an owner with edit access.
4. **Revoke API keys** nobody uses; **replace** any token that is about to expire (the GitHub token for task sync has an expiry).
5. **Read the wiki pages you depend on** and fix anything that is out of date. This wiki is only as good as the last person who fixed it.
6. **Keep the reasons, not just the facts.** When the team decides something (who can edit inventory, why signup is open), write the
   decision and why in the page it belongs to, so the next team does not have to guess.

## Why the team builds its own apps

These come from the Migration plan and the app pages.

- **One home for everything.** The apps used to be scattered across Google Apps Script links, GitHub Pages and Google Forms.
  Now there is one dashboard (`/apps`) and one login.
- **The site is where the team's tools and its public face meet.** The original redesign notes want the website to have
  "everything": documentation, internal resources, CAD, history ([History: Original redesign](History-Original-Redesign)). The
  apps are the interactive part.
- **Real software skills.** Website and app work becomes normal software work (React, Git, pull requests), so it is easier to
  share across the team and pass to future leaders.
- **Replace stopgaps.** Inventory and Attendance began as Apps Script apps; Production tracking was Google Forms and
  spreadsheets. Each app replaces a tool the team already used.
- **To confirm:** the apps also serve the team's mission of teaching students, because students build and run the tools they
  use. WingIt (teaches the team's design principles) and GoldSim (an open-source strategy and design simulator) are the
  clearest examples.

### The apps at a glance

| App | Why it exists | Who can use it |
| --- | --- | --- |
| Dashboard | One home screen and login for every app | Signed-in members (public apps are shown to everyone) |
| Attendance | Members sign in at meetings (kiosk mode for scanning ID cards) | Team members view; Attendance Admins open the kiosk |
| Inventory | Parts, tools, stock audits; moved from Google Sheets to Wix | Team members edit; any signed-in member can read |
| Icarus | Tasks and the team Gantt chart | Team members; Guests view |
| BOM | What we buy: orders, mentor signatures, deliveries | Team members edit drafts; Mentors and Boosters sign and buy |
| Production | Request parts, see what to make next, run the print queue | Team members |
| Site Manager | Web Admins edit regular site content with forms (opens GitHub pull requests) | Web Admins |
| GoldSim, WingIt | Open-source strategy simulator; a game that teaches design principles | Anyone |
| Scouting, Pit display | Planned: match data from the stands, a pit TV screen | Planned |

Statuses change often; the current source is each app's README in the repo and the [Operations overview](Operations-Overview).

## Open questions for the team

- Should every app be public by default unless it handles team data, or team-only by default? Today the dashboard marks
  each app individually.
- Who owns teaching new members to use each app, and where should that guide live?
- Which Apps Script projects are on which accounts? The three listed above are confirmed; the rest are not written down.
- Is mobile and kiosk support a written requirement for every new app? (It is proposed in [App design rules](App-Design-Rules).)

---
_Written 2026-11-21 from the old `docs/APPS-PHILOSOPHY.md` (split into this page and [App design rules](App-Design-Rules)) and issue #266._
