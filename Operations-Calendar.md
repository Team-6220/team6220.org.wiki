# Calendar (`/apps/calendar`)

> **Built in parts (Nov 2026).** Part 1, the Calendar core, is live
> ([#306](https://github.com/Team-6220/team6220.org/pull/306)). Part 2, scheduling for leads, is in review
> ([#307](https://github.com/Team-6220/team6220.org/pull/307)). Parts 3 (supervision sign-ups) and 4 (Comps & More,
> .ics export, public view, Home cards) are next. The screens follow the prototype (Claude Design canvas, Calendar
> screens). Part of the [Team Operations plan](Operations-Overview).

The Calendar replaces the **FRC Meeting Schedule** Google Sheet (one tab per month, with parents typing their names
under each shift). It shows team meetings and their supervision shifts, competitions, other team events, and breaks.

## Who sees what

| Who | Sees |
| --- | --- |
| Members, leads, mentors, boosters, supervisors | Every screen. Supervision shifts and supervisors' names are never public |
| Alumni | Can open the Calendar (`"alumni": true` in `apps.json`) |
| Signed out | A sign-in prompt. The public calendar comes in part 4 |

Meetings can be for some subteams only (#291). They show on those members' calendars. Everyone else sees them only
with **Show other subteams' meetings** on, and then dimmed. Leads, and people with no subteam (mentors, boosters,
supervisors), see every meeting.

## Screens

| Screen | Address | What it shows |
| --- | --- | --- |
| Month | `/apps/calendar?month=2026-11` | The month grid. Each day has its meeting time, then its shift chips (gold dashed = open, white = yours). Competitions and events show as blue blocks, and breaks as a grey bar across the days they cover. Toggles: **Show shifts**; **Show tasks** (your Icarus tasks with due dates, members only); **Show other subteams' meetings**. The toggles are remembered in the browser |
| Year | `/apps/calendar/year` | The school year (August to July) as 12 small months |
| Coming up | `/apps/calendar/agenda` | The next two weeks as a list |
| Meeting or event | `/apps/calendar/event?id=...` | One meeting with its supervision shifts, or a competition, event or break |

## Data

Two Wix CMS collections. Members **read** them through the server (`listRecords`). **Every change** goes through
`/api/ops` (part 2 onward). Both are Admin read and Admin write, so nobody can write them straight from the browser.

| Collection | Fields |
| --- | --- |
| `cal_events` | `type` (`meeting`, `competition`, `event`, `break`, `part`), `title` ("" for an ordinary meeting, shown as "Team meeting"), `startDate`, `endDate` (yyyy-mm-dd), `startTime`, `endTime` (HH:MM, 24-hour, team time), `location`, `notes`, `setupDate` (competitions) (text); `mandatory`, `public`, `cancelled` (boolean); `subteams` (tags) |
| `cal_shifts` | `eventId`, `start`, `end`, `memberId`, `name`, `signedUpAt` (text). One row per supervision slot on a meeting. `name` without `memberId` is a parent's name copied from the old sheet |

Dates and times are plain text in team time (America/Los_Angeles), so they sort as text and never shift with time
zones. Removing something sets `cancelled`. Nothing is deleted, so one bulk save does it.

`listRecords` refuses a collection with 1000 or more rows. One season is about 150 events and 250 to 400 shifts, so
before the third season old rows need to move out (an archive step, not built yet).

Code: `packages/data/src/calendar/` (types, dates, reads, demo data) and `apps/calendar/` (the screens).

## Loading the old sheet (done Nov 22, 2026)

The FRC Meeting Schedule sheet was read once and loaded into Wix: **134 events and 224 shifts** (64 with a parent's
name). Decisions made for it:

- From the first meeting (**Aug 25, 2026**). The July camp is left out.
- Anything marked TBD or TBC is left out, and so is the LA District day.
- Competitions: only the two past ones, **SoCal Showdown** (Oct 10–11, set-up Oct 9) and **Beach Blitz** (Oct 31 –
  Nov 1, set-up Oct 30). 2027 competitions get added when the official dates are out.
- Typos fixed: Mar 22 is 3:17–5:00 (its 5–7 shift was dropped), Mar 23 is 3:17–7:00, and Mar 31 is 10:00–4:00.
- Assumed (check in the app and fix if wrong): first meeting 3:20–5:00; kickoff (Jan 9) 8:00–2:00; competition days
  7:45–6:00; Beach Blitz in San Juan Capistrano; the break ranges (Thanksgiving Nov 21–28, Finals Dec 13–18, Winter
  Dec 19 – Jan 3, Ski week Feb 14–22, Spring Mar 27 – Apr 4, AP testing May 3–14).
- Parent meeting, New parent meeting and Moving of donations are team-only (`public: false`).
- These meetings are **fixed days**: Meeting schedule (part 2) never moves them.

## Still to come

- **Part 2:** edit mode, New event and New break, edit one day, Meeting schedule (season parts), Assign meetings to subteams (#291), View as a member.
- **Part 3:** My shifts, Open shifts, sign up and withdraw, Supervisors, Become a supervisor, shift notifications. Parents from the old sheet get linked to their accounts.
- **Part 4:** Comps & More, .ics export, the public calendar, and Home cards.
