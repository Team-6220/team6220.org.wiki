# RSVP (`/apps/rsvp`)

> **Live (Nov 2026, [#317](https://github.com/Team-6220/team6220.org/pull/317)).** Competition and event RSVPs moved from the
> Google Form to Wix, through `/api/ops` like the [Calendar](Operations-Calendar). The app is hidden by default in the
> menu (Account → Apps), like the other Operations apps. Part of the [Team Operations plan](Operations-Overview).

A lead makes a form for a competition or event on the Calendar, adds any extra questions, picks an answer-by date and
publishes it. Team members answer, everyone can see who is coming, and leads, mentors and boosters also see what people
wrote privately. The form is the old Google Form without the t-shirt size.

## Who sees what

| Who | Does |
| --- | --- |
| Team members (`Team Member`) | Are asked, reminded and counted. Open forms, answer, Who's coming (names and Yes/No/Maybe only) |
| Mentors and boosters | See Who's coming and the private details (what people have to miss, extra answers), but are **not** asked or counted |
| Leads (`Lead`) | Everything above, plus Manage forms, New form and Reminders. Only leads see drafts |

## Screens

| Screen | Address | What it shows |
| --- | --- | --- |
| Open forms | `/apps/rsvp` | Forms published for events that haven't ended, with your answer: none, Maybe, or done |
| Answer | `/apps/rsvp/answer?form=` | Each day Yes / No / Maybe, the pit crew question (competitions with a setup day), what you have to miss, then the lead's extra questions |
| Who's coming | `/apps/rsvp/results?form=` | Filters All, Coming any day, Not coming, No answer; CSV export; a private table for leads, mentors and boosters |
| Manage forms | `/apps/rsvp/manage` | Leads. Forms by season with status (Draft, Open, Overdue, Ended), counts, **Send reminder** and edit |
| New form / Change form | `/apps/rsvp/new` | Leads. Pick a calendar event (one form per event), answer-by date, extra questions, reminder switches, **Save as draft** or **Publish to the whole team** |
| Reminders | `/apps/rsvp/reminders` | Leads. Days before the answer-by date, how often after it, the lead summary and the link |

## The rules

- **The calendar owns the event.** The form stores only the event id, so dates, times and place stay right if the event moves.
- **Which events:** competitions and events that haven't ended (`formableEvents`). One form per event.
- **Done means:** every asked day is Yes or No, the pit crew question (if asked) is answered, "what you have to miss" has
  something in it (write N/A), and every extra question is answered. A **Maybe** saves but doesn't finish the form, so the
  person keeps getting reminders.
- **Extra questions:** Yes/No, short text, or pick one (2 to 8 choices), up to 12 per form. Once someone has answered, a
  question can't be removed (it would orphan their answers); it can be reworded.
- **Deadline and disappearing:** the answer-by date stops the reminders; the form can still be answered after it. The form
  disappears from members' Open forms when the event ends. It is never deleted, and leads still see it under its season.
- **Seasons:** the form belongs to its event's school year (August to July), e.g. 2026-27. Manage forms switches seasons.

All of this is worked out in `packages/data/src/rsvp/plan.ts`, which the server and the demo backend share.

## Reminders

A separate daily job, `runRsvpReminders` (8 am, from the [ops-timer](Apps-Script-Backends) clock), because the Wix
call budget didn't leave room inside `runReminders`. It does nothing when no form is due.

- **Before the deadline:** to team members who haven't finished, on the days in Reminders (default 7, 3 and 1 days before,
  and the morning it is due).
- **After the deadline:** every 2 days (default) until the event ends. Both can be switched off per form.
- **Lead summary:** the morning it is due, who has answered, to the leads.
- **Send reminder** on Manage forms reminds the unfinished now.
- Kinds are `rsvp.reminder` (Discord and push) and `rsvp.summary` (leads, Discord); see [Server](Operations-Server#notifications).
  Dedupe keys are `rsvp.reminder:<form>:<day>:<when>` and `rsvp.summary:<form>:<day>`, so nothing is sent twice.
  Home also shows "N RSVP forms need your answer" to team members. Push waits for the push step.

## Data

| Collection | Permissions (read / write) | Fields |
| --- | --- | --- |
| `rsvp_forms` | **Admin** / Admin | `eventId`, `status` (`draft` or `published`), `answerBy`, `publishedAt` (text); `questions` (array); `remind`, `remindAfter` (boolean); `finished`, `asked` (number: counts kept on the form) |
| `rsvp_answers` | **Admin** / Admin | `formId`, `memberId`, `answeredAt` (text); `days`, `extra` (object); `pit`, `misses` (text); `complete` (boolean) |
| `rsvp_settings` | **Admin** / Admin | The reminder schedule: `before` (days), `afterEvery`, `leadSummary`, `includeLink` |

Only the server reads or writes them. Actions are in [Server](Operations-Server#rsvp-actions-rsvpts).

Tests: `packages/data/test/rsvp-server.test.ts` (server) and the `rsvp ?demo= modes` tests in `e2e/tests/apps.spec.ts`.
Demo mode: `/apps/rsvp?demo=member`, `?demo=lead`, `?demo=mentor`.

## Known gaps

Seasons switch with chips above the Manage table (the prototype puts them in the sidebar); no rail badge; no per-day
descriptions; no "reminded on" line on Who's coming; no notification when a form is published; push waits for step 7.
