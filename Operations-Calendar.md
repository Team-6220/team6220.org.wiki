# Calendar (`/apps/calendar`)

> **Built in parts (Nov 2026).** Part 1, the Calendar core ([#306](https://github.com/Team-6220/team6220.org/pull/306)),
> part 2, scheduling for leads ([#307](https://github.com/Team-6220/team6220.org/pull/307)), and part 3, supervision
> ([#309](https://github.com/Team-6220/team6220.org/pull/309)), are live. Part 4 (Comps & More, .ics export, public view,
> Home cards) is next. The screens follow the prototype (Claude Design canvas, Calendar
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

### Changing the calendar (leads, mentors, boosters)

| Screen | Address | What it does |
| --- | --- | --- |
| Edit mode | Toggle at the top of Month | Click a day for New event, New season part or New break. Drag over several days to add a season part or a break. Click a meeting, event or break to edit it. Right-click (long-press on Android) a meeting for Edit, ★ Mark as mandatory or Remove, or a day to add something |
| New event / New break | `/apps/calendar/new?type=meeting\|event\|break&date=` | A team meeting with supervision shifts, an event, or a break. A break added here is only marked on the calendar: meetings still happen during it |
| Edit | `/apps/calendar/edit?id=...` | One meeting or event. For a meeting from a season part, only that day changes |
| Meeting schedule | `/apps/calendar/schedule` | Season parts (days, times like `3:20–5:00 · Sat 10:00–2:00`, shifts like `1 · Sat 2`) and breaks. **Save schedule** makes the meetings from tomorrow on |
| New season part | `/apps/calendar/part?from=&to=` | From the calendar; saves straight away |
| Assign meetings | `/apps/calendar/assign` | **Leads only.** The next four weeks: who each meeting is for, and which are mandatory (#291) |
| View as a member | `/apps/calendar/member` | **Leads only.** The next four weeks as one subteam's member sees them |

**How Meeting schedule works.** A meeting is either *fixed* (added by hand, or loaded from the old sheet) or made from
a season part (`partId`). Saving the schedule only adds, moves and removes meetings made from season parts, and only
from tomorrow on. It makes no meetings on Meeting schedule breaks or competition days, or on a day that already has a
fixed meeting. Changing or removing a season part's meeting for one day marks it `edited` (and keeps `partDate`, the
day it was on), and the schedule leaves that day alone from then on. When a meeting's times change, its shifts are
made again. Supervisors on a shift whose times changed are taken off, and part 3 will notify them.

### Supervision

| Screen | Address | Who | What it does |
| --- | --- | --- | --- |
| My shifts | `/apps/calendar/myshifts` | Supervisors | Your upcoming shifts, with **Withdraw** |
| Open shifts | `/apps/calendar/open` | Everyone | Shifts in the next four weeks with no supervisor. Approved supervisors **Sign up**; leads, mentors and boosters **Put in…** any approved supervisor |
| Meeting page | `/apps/calendar/event?id=` | Everyone | Sign up, Withdraw, or (leads, mentors, boosters) Put in… / Take off, per shift |
| Supervisors | `/apps/calendar/supervisors` | Leads, mentors, boosters | Everyone with supervisor paperwork: approved month, shifts and hours supervised, status. **+ Add supervisor** picks an account; the pencil changes status and the five steps |
| Become a supervisor | `/apps/calendar/become` | Anyone signed in, **even before a web admin approves their account** | Your five steps (Done / Waiting / Not yet). **I want to supervise** starts your paperwork and tells the leads, mentors and boosters |

How it works:

- A supervisor's paperwork is kept **on their own account row** (`ops_people.supervisor`: `status` = `started`, `approved` or `inactive`; `steps`, five of `done`, `waiting` or ""; `approvedMonth`). There is no separate supervisor list.
- **Approving** someone gives them the Supervisor badge, and approves their account if it was still waiting for a web admin.
- Only approved supervisors can take a shift. One supervisor per shift.
- **The old sheet's shifts** carry only a parent's name. When that parent asks to supervise, or is approved, the shifts with exactly their name (letter case doesn't matter) move onto their account, so their history counts. A matching name never gives access by itself.
- Only leads, mentors, boosters and the person themselves see the paperwork steps. Everyone else sees only whether someone is a supervisor (`listRecords` trims other people's rows, [#310](https://github.com/Team-6220/team6220.org/pull/310)).
- **Notifications** (Account → Notifications, "Calendar"): *You supervise a meeting tomorrow* (the timer, once per shift); *Your shift moved, was removed, or someone put you in one*; *A supervisor withdrew, so a shift is open* (leads, mentors, boosters and approved supervisors); *Someone wants to become a supervisor* (leads, mentors, boosters).

## Data

Two Wix CMS collections. Members **read** them through the server (`listRecords`). **Every change** goes through
`/api/ops` (part 2 onward). Both are Admin read and Admin write, so nobody can write them straight from the browser.

| Collection | Fields |
| --- | --- |
| `cal_events` | `type` (`meeting`, `competition`, `event`, `break`, `part`), `title` ("" for an ordinary meeting, shown as "Team meeting"), `startDate`, `endDate` (yyyy-mm-dd), `startTime`, `endTime` (HH:MM, 24-hour, team time), `location`, `notes`, `setupDate` (competitions), `partId`, `partDate` (text); `mandatory`, `public`, `cancelled`, `edited`, `skipMeetings` (breaks from Meeting schedule) (boolean); `subteams` (tags); `pattern` (season parts: `[{ day, start, end, shifts }]`, day 0 = Sunday) |
| `cal_shifts` | `eventId`, `start`, `end`, `memberId`, `name`, `signedUpAt` (text); `cancelled` (boolean). One row per supervision slot on a meeting. `name` without `memberId` is a parent's name copied from the old sheet |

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
- These meetings are **fixed days**: Meeting schedule never moves them. There are no season parts yet.
- Its 8 breaks are Meeting schedule breaks (`skipMeetings`), so they show in Meeting schedule.

## Still to come

- **Part 4:** Comps & More, .ics export (also on My shifts), the public calendar, and Home cards.
