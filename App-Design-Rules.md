# App design rules

The one page to read before you design or change a team app. It covers the rules for how apps are built and connected,
and points to the detailed pages for UI standards, UX, and branding. Why the apps exist at all is in
[Information management and continuity](Information-Management-and-Continuity). The step-by-step build guide is
[Add an app](Add-an-App).

> **How to read it.** Rules marked **Rule** are decided and enforced by code or by the team. Rules marked **Proposed** are
> suggestions that the team has not confirmed; change or delete them.

## 1. How apps connect (the data flow)

```mermaid
flowchart LR
  subgraph People
    Member["Member / Lead / Mentor<br/>(signed in with Google)"]
    Guest["Guest (view only)"]
    Apollo["Apollo<br/>(team assistant on a Raspberry Pi)"]
  end
  Apps["The apps in the browser<br/>Icarus, BOM, Production, Inventory,<br/>Attendance, Site Manager"]
  Member --> Apps
  Guest --> Apps
  Apps -- "session cookie" --> API["/api/ops, /api/inventory, /api/site<br/>(server code on Wix hosting)"]
  Apollo -- "API key" --> API
  API -- "checks badges,<br/>reads and writes" --> CMS[("Wix CMS<br/>icarus_*, bom_*, ops_*,<br/>production_*, inventory_*")]
  API <-- "issues and tasks, two-way" --> GH["GitHub issues"]
  GHhook["GitHub webhook (Issues)"] --> API
  Timer["Apps Script 'Ops Timer'<br/>every 5 min + daily"] --> API
  API -- "event dates" --> TBA["The Blue Alliance"]
  Apps -- "attendance only" --> AS["Apps Script: attendance-api"]
  AS --> Sheet[("Google Sheet<br/>attendance")]
  AS -- "verifies the member's<br/>token and badges" --> Login["Wix Members login"]
  Apps -- "Site Manager opens<br/>a pull request" --> Repo["GitHub repo<br/>(site content)"]
  Discord(("Discord")) -. "to document:<br/>how the team uses it<br/>with Apollo and the apps" .- Apollo
```

How to read it:

- **Everything goes through one doorway on the server.** An app asks `packages/data`, which calls an `/api` action. The action
  checks the member's badges on the server, then reads or writes the database. The database collections are Admin only, so
  there is no other way in ([How it fits together](Architecture#where-security-really-lives)).
- **Apollo uses the same actions** with an API key instead of a cookie, and can do only what the table in
  [Operations Server](Operations-Server#who-can-do-what) allows it. It can never sign, approve or mark ordered.
- **Attendance is the exception.** It keeps writing the same Google Sheet through its own Apps Script, which checks the Wix
  token itself, so the old and new screens can run side by side.
- **Two clocks poke the server**, not the browser: the Apps Script "Ops Timer" and the GitHub webhook. Both prove who they are
  with a secret that only Wix Secrets Manager and that sender know.
- **Discord**: the team uses it for communication and documentation. How Discord and Apollo are wired together is not
  written down yet; fill it in here when it is.

### One example, end to end: a task

```mermaid
sequenceDiagram
  participant M as Member in Icarus
  participant S as /api/ops
  participant W as Wix (session, badges, CMS)
  participant G as GitHub
  M->>S: saveRecord (icarus_tasks) + the session cookie
  S->>W: who is this, and which badges?
  W-->>S: a Team Member
  S->>W: write the task, number it (t43), log it in ops_history
  S-->>M: the saved task
  Note over S,G: every 5 minutes the Ops Timer calls syncGithub
  S->>G: push the task to its GitHub issue (if the project has a repo)
  G-->>S: webhook: an issue changed, bring it back
```

## 2. The design rules

### One login for everything (**Rule**)
Members sign in once, with Wix Members and "Sign in with Google", using any Gmail account (no `team6220.org` account is needed).
Signup is open; what a person can do comes from the **badges** a Web Admin or Lead gives. A person with no badges is refused
everything. The table of which badge allows what is in [Operations Server](Operations-Server#who-can-do-what), implemented once in
`rolesFor` (`packages/data/src/ops/roles.ts`).

### Wix is the backend, not the website builder (**Rule**)
Wix hosts the site and stores the data (CMS collections, member logins, form submissions, email). Pages are designed in this
repo, not in Wix's editor. Every app gets its own collections with an **app prefix** (`inventory_`, `bom_`), set to **Admin** read
and write, reached only through `/api`. The exception is Attendance, which writes the same Google Sheet through Apps Script.

### Apps never touch Wix directly (**Rule**)
Apps never import the Wix SDK. They call functions from `@team6220/data`, the only code allowed to talk to Wix and Apps Script. That
is why the backend could change from "browser talks to Wix" to "browser talks to our `/api`" without rewriting any screen.

### Public versus team (**Rule**)
Each app is marked public (shown to everyone) or team (signed-in members) in `packages/assets/data/apps.json`, the single list of
apps. Open-source tools such as GoldSim stay public. Anything that writes data or shows team-internal information needs a login,
and admin-only actions need a badge. Hiding a button is only cosmetic: the **server** enforces every rule. Student ID numbers are
never shown to viewers.

### Built for phones, kiosks and bad Wi-Fi
- **Rule:** Attendance has a full-screen **kiosk mode** where students scan an ID card with a USB or Bluetooth scanner or type
  the ID, with big green, amber and red feedback.
- **Rule:** every table becomes a stack of cards on a phone, and nothing may need horizontal scrolling
  ([UX rules, section 3 and 14](UX-Rules)). The end-to-end tests check every page at a phone width ([E2E tests](E2E-Tests)).
- Planned: Scouting should work "from the stands, even with bad Wi-Fi", with an offline queue; the Pit display is a public read-only page.
- **Proposed:** treat phone and kiosk use as a requirement for every new app, not an afterthought.

### Simple for new members
- **Rule:** one dashboard with one card per app, in one list; adding an app is adding one entry ([Add an app](Add-an-App)).
- **Rule:** every app has demo modes (`?demo=...`) so people can try screens with made-up data, and the static build and
  `pnpm dev` run on demo data.
- Inventory has no separate role: every Team Member can edit (team decision, Nov 2026).
- **Proposed:** an app should be usable by a first-year member without a training session.

### Easy for future students to maintain (**Rule**)
- One repository, one language family (Astro and React), so any programmer on the team can work on any part.
- Each app owns its folder and has its own `CODEOWNERS` line, so pull requests go to that app's maintainers.
- Brand colors and fonts come from `@team6220/ui`; shared media from `packages/assets`.
- Shared admin accounts (not one student's account) own the GitHub org and Wix site, with 2FA
  ([Information management and continuity](Information-Management-and-Continuity#accounts-and-who-can-get-in)).
- Each app documents itself (a README and, where needed, a data-model or plan page), and **a pull request that changes how
  something works updates its wiki page**.
- Webmasters change regular content without code through the **Site Manager** app ([Site Manager Plan](Site-Manager-Plan)).

### Open source where it makes sense
Code is MIT licensed; logos, photos, site text and media are © Los Al Robotics, all rights reserved
([NOTICE.md](https://github.com/Team-6220/team6220.org/blob/main/NOTICE.md)). GoldSim is open source, independent work inspired by public
descriptions of HighTide's TideSim.

## 3. UI standards, UX and branding (the detailed pages)

| Topic | The short version | The page |
| --- | --- | --- |
| **Icons over words** | An icon with a tooltip and `aria-label` where the icon is widely understood; destructive actions are always a trash icon, confirmed if they cannot be undone | [UX rules, section 1](UX-Rules#1-icons-over-words) |
| **Buttons, chips, tabs, toggles** | Chips are filters or statuses, never navigation; tabs switch content; a status chip is also the control that changes it, and every changeable status uses the one shared chip | [UX rules, section 2](UX-Rules#2-buttons-inputs-and-chips) |
| **Lists and tables** | Newest or most urgent first, grouped by something people recognize, same action icon in the same column; every table has the standard sort and group-by menus, or drag to reorder | [UX rules, section 3](UX-Rules#3-lists-and-tables) |
| **Keybinds** | `S` pins, `Ctrl+K` search, `` ` `` panel, `Shift+F` full screen, `Shift+1…0` apps by rail position, `1…0` screens; arrows off by default; all changeable in Account → Keybinds | [UX rules, section 7](UX-Rules#7-keybinds) |
| **The frame** | One rail, panel, pins and account menu for every app; settings follow the account to every device | [UX rules, section 7a](UX-Rules#7a-the-frame-rail-panel-pins-and-settings) |
| **How apps work together** | One source of truth: a task, part, order or person is stored once and shown in several apps; show the other app's state, don't copy it | [UX rules, section 9](UX-Rules#9-how-apps-work-together) |
| **Colours that carry meaning** | Gold is reserved for tasks outside a project; status colours (grey, blue, green, red) are used for nothing else | [UX rules, section 10](UX-Rules#10-projects-tasks-and-colours-that-carry-meaning) |
| **Feedback, errors, undo** | Say why an action is disabled; never fail silently | [UX rules, section 13](UX-Rules#13-feedback-errors-and-undo) |
| **Before a screen ships** | A checklist | [UX rules](UX-Rules#checklist-before-a-screen-ships) |
| **Brand colours** | Primary Gold `#ffa300` almost everywhere; one place to change them: the `--brand-*` variables in `packages/ui/src/tokens.css` | [Branding](Branding#rules-decided-so-far) |
| **Fonts** | Karnivore (KarnivoreGold) for titles, always all uppercase or all lowercase; Jura for body text. Write 6220, never 622o | [Branding](Branding#rules-decided-so-far) |
| **Light and dark** | One light/dark choice in the frame's account menu, dark by default, saved as `team6220.theme` | [Branding](Branding#rules-decided-so-far) |
| **Page furniture and icons** | `packages/ui/src/app.css` classes (`t-page`, `t-header`, ...) and the team icon set; `apps/template` shows one of each | [Branding](Branding#rules-decided-so-far) |

If a rule and a screen disagree, fix the screen, or change the rule in the same pull request so the next person sees why.

## 4. Before you build an app: a short checklist

1. Is this something people will use many times a season? (If not, it may belong in Drive; see
   [Information management and continuity](Information-Management-and-Continuity#where-things-live).)
2. Copy `apps/template`, add one entry to `packages/assets/data/apps.json` ([Add an app](Add-an-App)).
3. Decide who can use it: public, or which badges. Put the rule in one place (`rolesFor`) and enforce it on the server.
4. Put its data in collections with your app prefix, **Admin** read and write, reached through `/api`
   ([Operations Server](Operations-Server) shows how).
5. Never ship a secret; use Wix Secrets Manager ([Deploy and CI](Deploy-and-CI#secrets)).
6. Follow the UX rules and brand tokens; check it on a phone width; give it a `?demo=` mode.
7. Write its wiki page in the same pull request.

## Open questions for the team

- Public by default unless an app handles team data, or team-only by default?
- Is mobile and kiosk support a written requirement for new apps (**Proposed** above)?
- How are Discord and Apollo connected, so this page can show it?

---
_Written 2026-11-21 from the old `docs/APPS-PHILOSOPHY.md`, [UX rules](UX-Rules), [Branding](Branding) and issue #266._
