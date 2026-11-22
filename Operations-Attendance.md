# Attendance (`/apps/attendance`)

> **Live (Nov 2026, [#313](https://github.com/Team-6220/team6220.org/pull/313)).** Attendance moved from the Google Sheet
> and Apps Script to Wix, through `/api/ops` like the [Calendar](Operations-Calendar). The screens follow the prototype
> (Claude Design canvas, Attendance screens). Part of the [Team Operations plan](Operations-Overview).

Students sign in at a kiosk with their student ID. Everyone on the team can see who is here, who isn't, their own hours
and the season's numbers. Meetings, who each is for and which are mandatory come from the Calendar.

## Who sees what

| Who | Sees |
| --- | --- |
| Team members (`Team Member`, `Mentor`, `Booster`, `Lead`) | Today, Did I sign in?, My hours, Past meetings, Stats |
| Attendance Admins (the `Attendance Admin` badge) | The same, plus the Kiosk, Import from the Sheet and **Copy this month's data** on Past meetings. They don't need the Team Member badge |
| Everyone else | A sign-in prompt, or "waiting for approval" |

Students at the kiosk need **no login**: an open kiosk holds its own token. Student IDs never reach the browser, except in
the copy an Attendance Admin makes of a month.

## Screens

| Screen | Address | What it shows |
| --- | --- | --- |
| Today | `/apps/attendance` | Who is here (name, subteam, time, hours this season, absences this season) and who is absent. Counts: here today, this month's average per meeting, absent, your hours. **Open kiosk** for admins |
| Did I sign in? | `/apps/attendance/mine` | Your sign-ins, newest first, for every meeting you were expected at (Here or Absent) |
| My hours | `/apps/attendance/hours` | Hours this season and this month, your attendance %, mandatory meetings, a warning below the minimum, and a chart by month |
| Past meetings | `/apps/attendance/past` | Every past meeting: who it was for, how many signed in, mandatory, and who was absent |
| Stats | `/apps/attendance/stats` | Average per meeting, season attendance, best day and meeting, individual attendance, members above the minimum, a chart (team and each subteam, competitions marked) and a subteam table |
| Kiosk | `/apps/attendance/kiosk` | Admins. Sign in, or **Sign out (leaving early)**; type or scan an ID; **Random quick sign in**; a name form for an ID that isn't on the roster; sound; full screen; who signed in today |
| Import from the Sheet | `/apps/attendance/import` | Admins, once: paste columns A and B of the old Sheet's Data tab |

## The rules

- **Expected:** a meeting is expected from a member when it is for everyone, or for one of their subteams (their account's
  subteams, or the roster's if they haven't signed in to the apps). Someone from another subteam who comes still counts as here.
- **Absent** (Today): expected, not signed in. It shows for every meeting, mandatory or not.
- **Hours:** from signing in until the meeting ends, or until they sign out if that is earlier. Signing in after the meeting
  ends counts nothing.
- **Season:** the school year, August to July (`seasonOf`). Only meetings up to today count; Past meetings stops at yesterday.
- **Attendance %:** meetings attended out of meetings expected. The minimum (default **75%**) is read from `att_settings`;
  its screen comes with Site Management.
- **Names follow the roster:** a sign-in records the student ID, and the name shown is the roster's, which the profile keeps
  in sync. A name change updates every past and future sign-in.
- **Your own screens** (Did I sign in?, My hours) use your account's roster row (`ops_roster.memberId`, set when you finish your
  profile). If there is none, they say so. Someone already in the apps can link it themselves in **Account → Link my student
  ID** (`linkStudentId`): the student ID and last name must match the roster, and only a row nobody else has is linked. A wrong
  ID and a wrong last name give the same answer, so it can't be used to look IDs up. It gives no badge.

All of this is worked out in `packages/data/src/attendance/stats.ts`, which the server and the demo backend share.

## The kiosk

An Attendance Admin opens it (`attOpenKiosk`) on the meeting room's screen. The server keeps only a **hash** of the kiosk's
token (`att_kiosks`); the token lives in the tab's session storage. It closes by itself after `kioskHours` (default 6), or
when closed. A USB or Bluetooth scanner that "types" the ID and presses Enter works; so does typing. A sign-in is one per
person per day; a second tap says when they signed in. An ID that isn't on the roster asks for a first and last name (if
`allowNewMembers` is on, the default), adds them to the roster and signs them in.

### Random quick sign in

On the Sign in tab, five random student IDs show as buttons across the screen (no names). **Clicking one is the same as scanning
that ID**, so nobody has to type, and it goes through the same checks (known ID, sign in or out, the name form for an unknown
ID). The five are picked at random (`attKioskQuick`) from the roster, leaving out anyone who already signed in today so each
button can sign someone in, and they change after each sign-in. Later, a member's chance of being picked will go up with
their scouting-app rewards (not built). From the prototype's comments (Nov 14, 2026).

Also: **Open kiosk** on Today goes full screen and opens the kiosk at once (full screen has to start in the click). The ID box
always keeps the cursor: clicking the background or a button gives it straight back, unless the cursor went to the name form.

## Data

Three Wix CMS collections, Admin read and Admin write (members only reach them through the server). The roster is the existing
`ops_roster` (see [Operations Server](Operations-Server)).

| Collection | Fields |
| --- | --- |
| `att_signins` | `season` ("2026" = Aug 2026 – Jul 2027), `date` (yyyy-mm-dd), `studentId`, `signedInAt`, `signedOutAt` (ISO time, "" until they sign out), `source` (`kiosk` or `import`) (text) |
| `att_kiosks` | `tokenHash`, `openedBy`, `openedAt`, `expiresAt` (text); `closed` (boolean) |
| `att_settings` | One row: `minPercent`, `kioskHours` (number); `allowNewMembers` (boolean). No row means the defaults (75, 6, on) |

Reading a season takes a few pages of 1000 (`query` has a `skip`). One season is a few thousand rows; the server refuses past 8000.

## Loading the old Sheet

The old "6220 Attendance" Sheet's **Data** tab has `Timestamp`, `Student ID #` (and name, weekday and subteam, which are not
needed). To bring it in, after the Attendance release is live:

1. In the Sheet's Data tab, select columns A and B, and copy.
2. Open **Import from the Sheet**, paste, and press **Import**. It says how many sign-ins it read and how many it skipped.
3. Stop using the old kiosk.

It reads `M/D/YYYY H:MM:SS` stamps as team time. A stamp with no time (typed by hand, exactly midnight) starts when that day's
meeting did. The same person twice on a day is one sign-in (the earliest). An ID that isn't on the roster is skipped and
counted. Running it twice skips what is already in.

## Server actions

See [Operations Server](Operations-Server#attendance-actions-attendancets).

## Still to come

- A screen for the minimum percent and "allow new names at the kiosk" (Site Management).
- Retiring the old Apps Script attendance deployments (`backend/apps-script/attendance*`), once a real meeting has run on this.
