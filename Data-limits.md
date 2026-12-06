# Data limits (the Wix database is full at 4,000 items)

**Short version:** Wix lets this site keep **4,000 items in total, across every collection**. When it is full, Wix refuses every new save, anywhere in the apps, and the apps say "The team's database is full". Archive finished seasons before it gets there. The Home screen warns Leads, Mentors and Web Admins at 80% and 90%.

Background and decisions: [issue #363](https://github.com/Team-6220/team6220.org/issues/363).

## What counts

An *item* is one row in a Wix collection: one task, one BOM line, one sign-in, one sponsor. All collections share the same 4,000. The next Wix plan only raises the limit to 20,000 and costs much more, so we archive instead.

The biggest users (December 2026):

| Collection | What it is | Grows |
|---|---|---|
| `att_signins` | one row per person per meeting day | all season |
| `bom_lines`, `bom_sections`, `bom_orders` | the BOMs | each season |
| `icarus_tasks` | tasks | each season |
| `biz_sponsors`, `cal_shifts`, `cal_events` | Business and Calendar | slowly |

## Check how full it is

- **Home** shows "The team's database is N% full" to Leads, Mentors and Web Admins once it is past 80%.
- Or ask the server (signed in as one of those people), from the browser console on any team.org page:

```js
await (await fetch("/api/ops", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ action: "dataUsage" }) })).json()
// { ok: true, items: 3292, limit: 4000, percent: 82, level: "warn" }   level: ok, warn (80%), high (90%), full
```

- Wix's own numbers: Wix dashboard, CMS, "Usage".

## What to do when it is getting full

**1. Archive the oldest finished season.** An archive packs a finished season's rows into **one** item in the `ops_archive` collection. The screens keep showing archived rows, so nothing disappears from the apps. Archiving writes the archive first, reads it back and compares every row, and only then removes the live rows. If anything doesn't match it removes nothing.

Run these from the browser console (same snippet, change the body). They need a Lead, Mentor or Web Admin.

```js
const ops = (body) => fetch("/api/ops", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify(body) }).then((r) => r.json());

await ops({ action: "archiveAttendance", season: "2025" })   // sign-ins of a school year that is over (2025 = Aug 2025 to Jul 2026)
await ops({ action: "archiveBom", bomId: "<the BOM's id>" })   // a BOM whose orders are all finalized; the BOM stays listed
await ops({ action: "archiveIcarus", seasonId: "<the season's id>" }) // an Icarus season that has ended (not the current one): its tasks and comments
await ops({ action: "listArchives" })                         // what is archived
await ops({ action: "restoreArchive", id: "att_signins:2025" }) // put the rows back (needs free items)
```

What can be archived:

- **Attendance: automatic.** A daily timer job (`archiveOldSeasons`, 3 am) archives the oldest attendance season that is more than a year over, one per run. The current and previous seasons always stay live, so the stats and "last year" work. You only run it by hand to catch up.
- **BOMs: by hand.** A BOM whose orders are all finalized. The BOM row itself stays, so it still appears in the list.
- **Icarus: by hand.** A season that has ended and isn't the current one: its tasks and comments are packed away; the season, its milestones and its events stay. Archived tasks are read-only (they can't be edited or commented on) until the season is restored.
- Business data is not archivable yet (see below).

**2. Never delete rows by hand in the Wix dashboard** to make room. Archive instead, so the data stays in the apps and can be restored.

**3. If it is already full** and nothing can be saved: archiving needs one free item for the archive itself. Free a little room first by removing something you are sure you don't need (the old test items in `icarus_tasks`, for example), then archive.

## Still to do (so this is not forgotten)

- A button for archiving in the apps, instead of the console.
- **After merging the archive work, update the timer script once** so the daily attendance job has its trigger: in the team's Apps Script project "6220 Ops Timer" (script.google.com, signed in as the team Google account), open `Code.gs`, replace everything with the new `backend/apps-script/ops-timer/Code.gs` from the repository, press Save, pick `setupTriggers` in the function list and press Run (it makes all seven triggers and never doubles them). Until then attendance archives by hand.
- Archive BOMs and Icarus seasons automatically too (their rules need a decision about what "finished" means).
- Move BOM and attendance to a hosted database (Cloudflare D1, Supabase or Turso, on a free tier, owned by a shared team account) behind the server's `OpsData` interface (`packages/data/src/ops/server/env.ts`), chosen per collection. Not needed until archiving stops being enough.

## How it works (for the next developer)

- `packages/data/src/ops/server/archive.ts`: the archive and restore actions, the readers, and the usage check. Its tests are `packages/data/test/archive.test.ts`.
- Archive items live in `ops_archive`: `att_signins:<season>` (`rows` is the list of sign-ins), `bom:<bomId>` (`rows` is `{ bom_orders, bom_sections, bom_lines }`) and `icarus:<seasonId>` (`rows` is `{ icarus_tasks, icarus_comments }`).
- The readers put archived rows back where the screens read them: attendance's `seasonSignIns` (attendance.ts) and `listRecords` for the BOM and Icarus collections (records.ts). `saveRecord` refuses to change an archived task or comment on one.
- The usage numbers come from Wix's Site Data Usage API (`dataUsage` in `src/server/ops-env.ts`).
- A full database is reported by `handler.ts` as `database-full` with a plain message, instead of "Something went wrong".

## What happened on 2026-12-06 (so it is not repeated)

The site reached 4,033 items after the old Gantt charts were imported, and every save failed. A first archive attempt deleted 50 sign-ins *before* the archive was stored, then failed to store it. They were rebuilt from the old "6220 Attendance" Google Sheet, which still holds every sign-in the import came from. Lesson: store and check first, delete last (the code now does exactly that). Keep that Sheet as a backup of the sign-ins.
