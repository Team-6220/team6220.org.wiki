# Add a new app

A step-by-step guide from an empty folder to a working app with a dashboard card, data, login, badges and CI. The
running example is a **Scouting** app (`/apps/scouting`), which is on the plan but not built. Replace `scouting` with
your app's short lowercase name everywhere.

Read [Architecture](Architecture) first (ten minutes) and have [Tools Explained](Tools-Explained) handy.

**Start from `apps/template`.** It is a small working app (open it at `/apps/template` while `pnpm dev` runs) with the four
sign-in states and one example of each shared piece: buttons, form fields, status messages, a table and images.
Copy the folder and its page, rename things, and replace the examples with your screens.

**Other real examples to copy from** (they are small and current):

| If your app is like... | Copy from |
| --- | --- |
| a React screen, with a server in Apps Script | `apps/attendance` + `packages/data/src/attendance` + `backend/apps-script/attendance-api` |
| a React screen whose data is in Wix CMS | the data side of `packages/data/src/inventory` (Wix and mock adapters) |
| the simplest possible React screen | `apps/dashboard` |
| a finished app that already has its own tooling | `apps/goldsim` / `apps/wingit` ([section at the end](#if-your-app-already-exists-as-its-own-project)) |

Rules you must keep (from the [migration plan](History-Migration-Plan)):

- **Apps never import the Wix SDK.** They call functions from `@team6220/data`.
- **Each app owns its folder** and gets a CODEOWNERS line.
- **React 18 only** (the Wix integration needs `react ^18.3`).
- **Brand and building blocks come from `@team6220/ui`** ([Branding](Branding)). Build screens from the shared kit
  (`Screen`, `PageHeader`, `Section`, `Btn`, `Pill`, `StatusChip`, `Tabs`, `Toggle`, `Cards`, `DataTable`, `Field`,
  `NotesEditor`, ... in `packages/ui/src/kit`, styles in `@team6220/ui/kit.css`) before writing your own; `apps/dashboard`
  uses them all. The frame (rail, menu panel, pins, search, keybinds), light/dark mode and fonts come with `AppLayout`.
- The route is `/apps/<name>`, never under `/api/auth/*`, `/_api`, `/_wix`, and no service worker called `/sw.js`.

---

## 1. Make the folder and package

```text
apps/scouting/
  package.json
  src/
    index.ts          exports the app component
    Scouting.tsx      the app's main component
    scouting.css      the app's styles (uses the shared tokens)
  media/              images only this app uses  ->  /assets/scouting/<file>   (optional)
```

`apps/scouting/package.json` (modeled on `apps/attendance/package.json`):

```json
{
  "name": "@team6220/scouting",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "description": "/apps/scouting: ...",
  "main": "src/index.ts",
  "exports": {
    ".": "./src/index.ts",
    "./scouting.css": "./src/scouting.css"
  },
  "dependencies": {
    "@team6220/data": "workspace:*"
  },
  "peerDependencies": {
    "react": "^18.3.1"
  }
}
```

`src/index.ts`: `export { default as Scouting } from "./Scouting";`

`src/Scouting.tsx`: a React component. Start with the pattern from `apps/dashboard/src/Dashboard.tsx` (load state,
show "loading / signed out / waiting for approval / ready").

`src/scouting.css`: your styles. Use the shared variables (`var(--color-gold)`, `var(--space-3)`, ...) and the
`.t-button` class instead of your own colors. See `apps/attendance/src/attendance.css` for how an app adds its own
prefixed class names (`att__title`) so styles never collide.

**Wire it into the site.** In the **root** `package.json`, add to `dependencies`:

```json
"@team6220/scouting": "workspace:*",
```

Then run `pnpm install` at the repo root. (`pnpm-workspace.yaml` already includes every folder in `apps/*`, and
`tsconfig.json` already covers `apps/*/src`.)

## 2. Give it a page

Create `src/pages/apps/scouting/index.astro` (the folder name is the address `/apps/scouting`), copying
`src/pages/apps/attendance/index.astro`:

```astro
---
import AppLayout from "../../../layouts/AppLayout.astro";
import { Scouting } from "@team6220/scouting";
import "@team6220/scouting/scouting.css";
---

<AppLayout title="Scouting | Los Al Robotics" description="Match scouting for Los Al Robotics (FRC Team 6220).">
  <Scouting client:only="react">
    <main slot="fallback"><p>Loading scouting…</p></main>
  </Scouting>
  <noscript><p>Scouting needs JavaScript turned on.</p></noscript>
</AppLayout>
```

- `AppLayout` gives the plain app shell, the shared tokens and `noindex` (search engines skip apps).
- `client:only="react"` runs the component only in the browser. **Use it for anything that calls Wix or reads the
  signed-in member**; those calls throw during the static build.
- `slot="fallback"` is what shows while the component loads.

Run `pnpm dev` and open <http://localhost:4321/apps/scouting>.

## 3. Add it to the list of apps (rail, menu, All apps)

Every app is one entry in **`packages/assets/data/apps.json`** (typed by `apps/dashboard/src/apps.ts`). Home, All apps,
the frame's rail and menu panel, search, and the main site's Resources menu all read it. A `"planned"` entry may already
exist for your app (it shows "Coming soon"): change it to

```json
{
  "id": "scouting",
  "name": "Scouting",
  "description": "Match data from the stands, even with bad Wi-Fi.",
  "href": "/apps/scouting",
  "status": "live",
  "access": "team",
  "category": "Strategy",
  "icon": "eye",
  "sections": [
    { "label": "Views", "items": [
      { "name": "Matches", "icon": "list", "view": "" },
      { "name": "Teams", "icon": "people", "view": "teams" }
    ] }
  ],
  "ready": true
}
```

- `access`: `"team"` shows it to approved members; `"public"` also to signed-out visitors (GoldSim, WingIt);
  `"web-admin"` only to Web Admins. `guests: true` also shows it to Guests. `publicView: true` shows it to everyone who
  can't open it fully (signed out, waiting for approval, alumni), because the app has a public view (the Calendar).
  `note` is an optional small line on its card.
- **The menu only appears with `"ready": true`.** Without it the app has a rail icon and no left panel (Attendance
  went live without it once, and had no menu until it was added).
- **Who sees an app in the rail, the top bar, search and the main site's Resources → Apps menu** follows those flags:
  signed out, waiting for approval and alumni see the public apps and `publicView` apps; Guests add the `guests` apps;
  team members see everything except Web Admin apps; Web Admins see all. The apps' own pages save who is looking in the
  browser (`ops.getViewer` → `saveAccessHint`, next to the name in `team6220.member`), and `account.js`
  (`team6220Account.canOpen`) decides. It only decides what to **show**; each app and the server still check for themselves.
  It filters only on the team server's build, so the static test build and `?demo=` pages show every app.
- `category` is its section in the rail and All apps (Operations, Mechanical, Strategy, Fun, Admin). Apps never move
  between sections; people reorder them inside one.
- `icon` is a name from `packages/assets/scripts/icons.js` (add one there if you need it).
- `sections` is the app's menu: each item opens `/apps/<id>/<view>` (`""` is the first page). Give every screen its own
  page under `src/pages/apps/<id>/`. `1…0` jump to these screens in order.
- `ready: true` turns on the menu panel. Leave it off until the screens in `sections` exist; the app then shows the rail
  with no panel.

Live apps also appear automatically on `/resources` and in the Resources menu (`sites/main/data/apps.ts` filters this
one list; you do not edit it).

## 4. Decide who can use it (login and badges)

Everyone signs in on `/apps`. Inside your app, ask `@team6220/data` who the person is:

```ts
import { auth, BADGES } from "@team6220/data";

const access = await auth.getAccess();            // "approved" | "pending" | "signed-out"
const isLead = await auth.hasBadge(BADGES.webAdmin);   // cosmetic: for showing or hiding buttons
```

- `signed-out` -> show a "Sign in" button calling `auth.login("/apps/scouting")`, or link to `/apps`.
- `pending` -> "Waiting for approval" (a Web Admin has not approved them or given the `Team Member` badge).
- `approved` -> show the app.

`Attendance.tsx` and `Dashboard.tsx` are working examples of all three states.

**A new badge.** If a role needs its own permission (for example "Scouting Lead"):

1. Create the badge in Wix with the exact title ([Wix Setup and Maintenance](Wix-Setup-and-Maintenance#badges)).
2. Add it to `BADGES` in `packages/data/src/config.ts` and always compare with that constant.
3. If an Apps Script backend checks badges by title (attendance-api does), update its constants too.

> **Important: badge checks in the browser only hide buttons.** Anyone can read your JavaScript. The real locks are on the
> server: your app's actions must be checked in a `/api` endpoint (see the operations server in
> [Operations Server](Operations-Server)), and your collections must be Admin read and write so nobody can reach them
> around it. Do not put anything in an app that a signed-in member must not be able to reach.

## 5. Add the data layer

All data access goes in **`packages/data/src/scouting/`**, then is exported from `packages/data/src/index.ts`.
Apps import `{ scouting } from "@team6220/data"` and never see Wix.

Recommended shape (the same in `attendance/` and `inventory/`):

| File | Purpose |
| --- | --- |
| `types.ts` | The data shapes and error codes |
| `index.ts` | The functions the app calls (`listMatches()`, `saveMatch(...)`), exported as one namespace |
| `mock.ts` or `memory-store.ts` | An in-memory stand-in so `pnpm dev` and tests work with no network |
| the real adapter | Talks to Wix CMS (see below) or an Apps Script web app |

Export it in `packages/data/src/index.ts` the way attendance is: `export * as scouting from "./scouting";`

### Option A: data in Wix CMS (the default for new apps)

> **Read this first: the older steps below describe a browser-to-Wix design.** The live site now sends app data through
> server endpoints. For a new app, make its collections **Admin read and write** and put the reads and writes behind a
> `/api` action that checks the member's badge, the way the operations apps do
> ([Operations Server](Operations-Server), [Operations Architecture](Operations-Architecture)): add the actions to the
> server handler, add the badge-to-role rule in one place (`rolesFor`), and test it against the in-memory fake of Wix
> (`packages/data/test/ops-*.test.ts` show how). The browser code in your app still only calls `packages/data`.
> Inventory is the one app that still reads straight from Wix, with its changes going through `/api/inventory`.

1. **Collections.** Name them with your app prefix: `scouting_matches`, `scouting_teams`. Create them in the Wix dashboard
   (**CMS**) with permissions read/insert/update/remove = **Admin** (never "Anyone", and no longer "Site members" for
   anything the server guards). Inventory's
   `packages/data/src/inventory/schema.ts` describes its collections in code, and
   `apps/inventory/scripts/import-from-sheet.mjs --create-collections` creates them from that description; you can do the
   same or click them together by hand ([Wix Setup and Maintenance](Wix-Setup-and-Maintenance#cms-collections)).
2. **Adapter.** Copy the idea of `packages/data/src/inventory/wix-store.ts`: get the shared client from
   `packages/data/src/wix.ts`, add `@wix/data`'s `items` module with `client.use(items)`, and call
   `items.query("scouting_matches")`, `items.save(...)` and so on. Load `@wix/data` with a dynamic `import()` so mock
   builds do not download it.
3. **Mock vs real.** Inventory picks the backend with the `PUBLIC_INVENTORY_BACKEND` build variable and otherwise uses
   Wix for `pnpm build` and the mock for `pnpm dev` (`inventoryBackend()` in `inventory/index.ts`). Copy that, with your
   own variable name, and add it to `.env.example`.

### Option B: a Google Apps Script backend

Copy the attendance pattern: a `client.ts` with the rules, an `http.ts` transport that sends a `POST` with
`Content-Type: text/plain` and a JSON body (this avoids the CORS preflight that Apps Script cannot answer), a `mock.ts`,
and a `backend/apps-script/<name>-api/` project that checks the member's Wix token and badges on **every** request.
Steps to deploy it: [Apps Script Backends](Apps-Script-Backends). Put its public `/exec` URL in `packages/data/src/config.ts` like
`ATTENDANCE_API_URL`.

### Keep secrets out

The repo is public. The Wix **client ID** and Apps Script `/exec` URLs are fine to commit. Wix API
keys, Nexus / The Blue Alliance keys and passcodes are not; they go in Wix Secrets Manager and are read only by `/api`
server code ([Deploy and CI](Deploy-and-CI#secrets)). On the static build and `pnpm dev`, use mock data for anything that
needs a private key.

### Tests

Put tests in `packages/data/test/` (vitest) or give your app package a `"test": "vitest run"` script and add
`vitest` to its `devDependencies`. CI runs `pnpm -r --if-present test`, so any package with a `test` script is picked up.
Run yours with `pnpm --filter @team6220/data test`.

## 6. Ownership and CI

- **CODEOWNERS.** In `.github/CODEOWNERS`, uncomment/add a line such as `/apps/scouting/  @Team-6220/webmasters` (or the
  app maintainers' team). It sends pull requests that touch your folder to them.
- **CI needs nothing new** for a normal pnpm app: `ci.yml` already runs install, `pnpm check`, tests and `pnpm build`
  for the whole repo. Your page is built automatically.
- **GitHub label.** Issues for the app use a label like `APP: SCOUTING` (the convention from GoldSim and WingIt).
- If your app needs its own build step (it is a separate project), see the next section.

## 7. Docs and final checklist

Add your app to the table in `apps/README.md` and, if people need to know something non-obvious, a short
`apps/scouting/README.md`. Then check:

- [ ] `pnpm check` prints 0 errors; `pnpm build` succeeds; tests pass (`pnpm -r --if-present test`)
- [ ] The app opens at `/apps/scouting` while signed out, pending and approved, and shows the right screen for each
- [ ] All apps and the rail show it to the right audience, and its menu items open the right screens
- [ ] Collections (if any) exist in Wix with **Admin** permissions behind a server action; no secrets in the diff
- [ ] Badge names match Wix exactly; CODEOWNERS line added
- [ ] Docs updated; a mentor or webmaster reviewed the pull request

---

## If your app already exists as its own project

GoldSim (Vite, npm workspaces) and WingIt (static HTML) came in this way. Details are in
[apps/README.md](https://github.com/Team-6220/team6220.org/blob/main/apps/README.md#imported-apps-goldsim-wingit). In short:

1. Add the project under `apps/<name>` **with its history** (`git subtree add`), and exclude it from pnpm in
   `pnpm-workspace.yaml` (a `"!apps/<name>"` line) so `pnpm install` leaves its own lockfile alone.
2. Make it build with the right base path (`/apps/<name>/`) and teach `integrations/build-apps.mjs` to build it and copy
   it into `dist/apps/<name>/`. Remember: that integration runs on `pnpm build` only, not `pnpm dev`.
3. If it has its own `npm ci`, also add the install step to `ci.yml`, `e2e.yml`, `wix-preview.yml` and `wix-release.yml` (GoldSim has one in each).
4. Add its entry to `packages/assets/data/apps.json` with `href: "/apps/<name>/"`. It sits inside the frame because it
   loads `/assets/shared/scripts/app-sidebar.js` (keep that file name).
5. **Merge the pull request that adds the folder with "Create a merge commit"**, not squash or rebase, or the history
   is lost.

## Why app code stays simple

Nothing you write for the app UI depends on where the data lives. `packages/data` calls the `/api/<name>` endpoints on Wix
hosting, and badge checks run in those endpoints. Keep all Wix and Apps Script calls inside `packages/data` and this keeps
working if the backend changes again. How we got here is in
[History: Migration Plan](History-Migration-Plan#phase-2-migration-preview).

---
_Moved from `docs/ADD-AN-APP.md` in the repo on 2026-11-21. This wiki page is now the source of truth._
