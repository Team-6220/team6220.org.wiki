# How the whole thing fits together

Read this first. It explains the pieces and how a click in a browser ends up as data in a Wix database or a Google
Sheet. New words are explained in [Tools Explained](Tools-Explained).

## The idea in one paragraph

`team6220.org` is one website built from **one GitHub repo**. The public pages (home, about, robots, sponsors, ...) and
the team **apps** (dashboard, Attendance, Inventory, Icarus, BOM, Production, GoldSim, WingIt) are all built together by
**Astro**. The result is **hosted by Wix** (since the switch on 2026-11-21), which also provides our member login and
our database (the CMS). The site has a small **server side** of its own: `/api/*` endpoints that run on Wix hosting,
check who is asking, and read and write the database. **Google Apps Script** runs two small helpers outside Wix: the
attendance API (it writes the attendance Google Sheet) and the "Ops Timer" clock (it pokes the server every few
minutes). The story of how we got here is in [History: Migration Plan](History-Migration-Plan).

## The big picture

```mermaid
flowchart LR
  subgraph Repo["GitHub repo Team-6220/team6220.org"]
    Site["sites/main + src/pages<br/>public pages (Astro)"]
    Apps["apps/*<br/>dashboard, attendance, inventory,<br/>icarus, bom, production (React)"]
    Imported["apps/goldsim, apps/wingit<br/>(own tooling)"]
    Data["packages/data<br/>the ONLY code that talks to backends"]
    Server["src/server/*<br/>the /api routes"]
    GS["backend/apps-script/*<br/>Apps Script source"]
  end
  Repo -- "wix build + wix release<br/>(Actions: Wix release)" --> WixHost["Wix hosting<br/>www.team6220.org"]
  Browser(("Visitor's browser")) --> WixHost
  Browser -- "sign in (Google)" --> Login["Wix Members login"]
  Browser -- "app actions" --> API["/api/ops, /api/inventory,<br/>/api/site"]
  API -- "checks session + badges,<br/>reads/writes with elevated rights" --> CMS[("Wix CMS collections<br/>icarus_*, bom_*, ops_*, inventory_*")]
  Browser -- "attendance" --> AS["Apps Script web app<br/>attendance-api"]
  AS -- "checks the member's token<br/>and badges" --> Login
  AS --> Sheet[("Google Sheet<br/>Data + MemberLookup tabs")]
  Timer["Apps Script 'Ops Timer'<br/>every 5 min + daily"] -- "x-timer-secret" --> API
  GitHub["GitHub webhook (Issues)"] --> API
```

Four things to take from the picture:

1. **The server decides, not the browser.** Every app action goes to a `/api/*` endpoint on Wix hosting. It looks up
   who you are from your Wix session, checks your badges, and only then touches the database. Hiding a button in the
   browser is only cosmetic ([details](#where-security-really-lives)).
2. **`packages/data` is the single doorway.** Apps never talk to Wix themselves; they call functions from
   `@team6220/data`. That is why we could move from "browser talks to Wix" to "browser talks to our `/api`" without
   rewriting the screens.
3. **Wix owns identity and almost all data; Apps Script owns attendance rows.** Attendance keeps writing to the same
   Sheet in the same row format so the old scanner and the new screen can run side by side.
4. **Two build flavors of the same site.** The real one (Wix, server-rendered) and a static one used by tests and CI
   (plain HTML, no Wix secrets needed). See [Deploy and CI](Deploy-and-CI).

## The folder map

```text
astro.config.mjs        Astro settings: the two build flavors (Wix and static), integrations, the site URL
package.json            Root scripts (dev, build, check, test, wix ...)
wix.config.json         Which Wix app and site this repo releases to (rewritten by `wix finalize-migration`)
pnpm-workspace.yaml     Which folders are packages (and which are not)
src/
  pages/                Every web address. Thin files: pick a layout, drop in sections or an app
  layouts/              BaseLayout (head tags, favicon, cookie default), AppLayout (plain shell for apps)
  server/               The /api routes: ops-route, inventory-route, site-route, ops-timer-route, github-hook-route,
                        plus session.ts (who is asking) and wix-secrets.ts (reads Wix Secrets Manager)
sites/main/             The public website: content, styles, scripts, media. Nothing else imports from here
  config/site.ts        Webmaster switches (summer camp on/off, store link, Log In link)
  data/                 Lists the pages are built from (nav.ts, robots.ts, resources.ts, apps.ts, old-anchors.ts)
  sections/             The actual page content, one folder per page
  components/           Header, Footer, hero banner, logo sprite, loader and intro markup
  styles/site.css       All public-site styling and its color/font variables
  media/                Images and videos for the public site -> served at /assets/main/...
apps/
  dashboard/            /apps: Home, All apps, Account and settings, sign-in and "finish your profile"
  attendance/ inventory/ icarus/ bom/ production/   The team apps
  site/                 The Site Manager app (Web Admins edit content with forms)
  template/             A small working app to copy when you build a new one (open /apps/template in pnpm dev)
  goldsim/, wingit/     Imported apps with their own tooling; built into the site by integrations/build-apps.mjs
packages/
  data/                 Wix + Apps Script access, login, badges, the ops and inventory services, and tests
  content/              The site's editable content files and their validator
  cut-engine/           Works out where to cut parts from stock (Production's Cut planner and optimizer)
  ui/                   Shared design tokens (tokens.css), the React kit every app builds screens from (src/kit:
                        tables, status chips, cards, forms, notes) and frame.ts (talks to the frame from React)
  assets/               Shared logos, fonts, favicon (published at /assets/shared/ and the site root), plus:
    data/apps.json      THE list of apps: sections, icons, each app's menu. Home, the frame and Resources read it
    scripts/app-sidebar.js  The frame around every app: rail, menu panel, pins, search, keybinds, account menu,
                        phone layout (plain JavaScript, so GoldSim and WingIt get it too)
backend/apps-script/    Source of the Google Apps Script projects (attendance, attendance-api, inventory, ops-timer)
integrations/           Astro build helpers: sync-media.mjs, build-apps.mjs, site-api.mjs
e2e/                    The end-to-end tests (Playwright)
docs/                   Only files that scripts check (the redirect list). Everything else moved to this wiki
.github/                CI, the Wix preview and release workflows, CODEOWNERS, Dependabot, PR template
```

## How a page gets built

```mermaid
flowchart TD
  A["pnpm build (astro build) or wix build"] --> B["sync-media runs first:<br/>copies media into public/"]
  B --> C["build-apps: npm ci + build GoldSim"]
  C --> D["Astro renders pages and builds the /api server code"]
  D --> E["build-apps copies GoldSim + WingIt into the output"]
  E --> F["dist/ = the whole website + its server"]
```

- **`integrations/sync-media.mjs`** runs whenever Astro starts (including `pnpm dev`). It copies
  `packages/assets/<folder>` to `/assets/shared/<folder>/`, `packages/assets/favicon/*` to the site root,
  `sites/<name>/media` to `/assets/<name>/`, `sites/<name>/scripts` to `/assets/<name>/js/` and `apps/<name>/media`
  to `/assets/<name>/`, all inside `public/`. `public/assets/` and the generated favicons are **git-ignored copies**;
  edit the sources, never the copies.
- **`integrations/build-apps.mjs`** runs on `astro build` only. It builds GoldSim (`npm run build` with base path
  `/apps/goldsim/`, installing its dependencies first if needed) and copies WingIt's files. `pnpm dev` does **not**
  serve them.
- **Public pages** are `.astro` files that render HTML. **App pages** under `/apps` ship a React component that runs in
  the browser (`client:only="react"`), because what it shows depends on who is signed in.
- **Two flavors.** `pnpm build` (and `wix build`) makes the Wix server build. `pnpm build:static` makes plain HTML with
  no Wix parts; the tests, the redirect check and CI use that.

## Login: how the browser proves who you are

Members sign in with **Wix Members + Google** (no `team6220.org` account needed). Wix's Astro integration owns the
`/api/auth/*` routes; after sign-in your browser holds a Wix session (a cookie), and every `/api` call carries it.

```mermaid
sequenceDiagram
  participant M as Member's browser
  participant S as Site (/apps)
  participant W as Wix login page
  M->>S: open /apps, press Sign in
  S->>W: send to the Wix login page (our headless client ID)
  W->>W: member picks "Log in with Google"
  W->>S: redirect to /api/auth/callback
  S->>M: sets the session cookie, back to where you started
  M->>S: any app action: POST /api/ops (cookie attached)
  S->>W: checks the session and the member's badges
  S-->>M: the answer, or "forbidden"
```

- **Who gets in.** Signup is open: anyone with a Google account can sign up (manual approval was switched off on
  2026-11-21). A new account has **no badges**, and the server refuses it everything. A Web Admin or Lead then gives
  badges (`Team Member`, `Lead`, ...). See [Wix Setup and Maintenance](Wix-Setup-and-Maintenance).
- **Badges** are labels in Wix. Their exact spelling is in `BADGES` in `packages/data/src/config.ts`; always compare
  with that constant, never a typed string. Which badge allows what is one table in
  [Operations Server](Operations-Server#who-can-do-what), implemented in one function (`rolesFor`).
- **Redirect addresses.** Wix only sends people back to addresses listed on the headless client. If login says the
  redirect URI is not allowed, see [Troubleshooting](Troubleshooting#redirect-uri-rejected).

## Where the data lives

| App | Data lives in | How it is reached |
| --- | --- | --- |
| Public pages | In the repo (`sites/main/data`, `sections/`, `config/`) | Rendered by the site |
| Home, Account | Wix Members (who you are, your badges); `ops_people` (profile, settings that follow you); `ops_roster` (students) | `/api/ops` `whoAmI`, `getAccount`, `saveMyProfile`, `savePrefs`, `finishProfile` |
| Attendance | A Google Sheet (tabs `Data`, `MemberLookup`) | The `attendance-api` Apps Script, which checks the member's Wix token and badges |
| Inventory | Wix CMS collections `inventory_*` | Reads straight from Wix by any signed-in member; **all changes** through `/api/inventory` |
| Icarus (tasks, Gantt) | `icarus_*` collections | `/api/ops` |
| BOM | `bom_*` collections | `/api/ops` |
| Production | `production_parts` and related | `/api/ops` |
| Calendar | `cal_events`, `cal_shifts` | Read with `listRecords`, changed through `/api/ops` ([Operations Calendar](Operations-Calendar)) |
| People, counters, history | `ops_people`, `ops_roster`, `ops_counters`, `ops_history`, `ops_projects` | `/api/ops` |
| Notifications (inbox, Discord) | `ops_notifications`, `ops_link_codes` | `/api/ops` (`myInbox`, `markRead`, ...); Discord DMs sent by the server with the bot's token; `/link` from Apollo |
| GoldSim, WingIt | The visitor's browser only | Static files |
| Scouting, Pit display | Planned | Not built |

## Where security really lives

The repo and every byte sent to a browser are public, so locks have to be on the server:

- **`/api/*` endpoints check badges on every request.** "Only Attendance Admins can open the kiosk" and "only Leads
  can create projects" are real rules, not hidden buttons. A removed badge stops working at once.
- **Wix CMS permissions are locked** (set 2026-11-21): the Icarus, BOM, Ops and `production_parts` collections are
  read and write **Admin** only; the `inventory_*` collections are readable by signed-in members and writable by Admin
  only. The server writes with elevated rights. So even a member calling Wix's Data API directly gets refused. Any
  signed-in member *can* read inventory directly; that is accepted.
- **The attendance Apps Script** verifies each member's token and badges with Wix on every request.
- **Secrets** (Apollo key hash, timer secret, GitHub webhook secret and token, TBA key, the GitHub App key) live only
  in **Wix Secrets Manager** and are read by server code when needed. Never in the repo.

## Why it is organized this way

- **One list per fact.** The apps list is `packages/assets/data/apps.json` (typed in `apps/dashboard/src/apps.ts`);
  Home, the frame, the Resources page and the Resources menu all read it. Menu: `sites/main/data/nav.ts`. Robots: `sites/main/data/robots.ts`.
- **Each app owns its folder** so a CODEOWNERS line per app can route reviews.
- **`packages/data` is the only Wix/Apps Script code**, so swapping a backend never touches UIs.
- **Media sits next to what uses it** (`sites/main/media`, `apps/<name>/media`) or in `packages/assets` when shared.

---
_Moved from `docs/ARCHITECTURE.md` in the repo on 2026-11-21 and updated for the live Wix site. This wiki page is now the source of truth._
