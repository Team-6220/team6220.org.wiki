# Icarus, the tasks and Gantt app (`/apps/icarus`): plan

> **Rebuilt to the design in Dec 2026** (the Gantt chart, Kanban board, Tasks, task page, Log, Projects, People and Plan the season, each
> its own address). [The screens](#the-screens) below describes what is built; where an older section says something
> different, this page's [screens](#the-screens) win.
>
> **Built (steps 0–6, Nov 2026); the "Not in the first release" items are still to do.** The real-data setup is in [Operations Setup](Operations-Setup).
> Part of the [Team Operations plan](Operations-Overview). Source: issue
> [#141](https://github.com/Team-6220/team6220.org/issues/141) and the Gantt chart sheets in Google Drive
> ("Gantt Chart Template", "2026 Competition Gantt Chart", "2027 Competition Gantt Chart").
>
> **Icarus** is the team's name for this app (decided Nov 12, 2026). The address, folder, data collections and
> GitHub label all use it.

## The screens

Each screen has its own address and menu item.

```
/apps/icarus
  Views    Gantt chart · Kanban board (/board) · Tasks (/all) · Log (/log)
  Manage   Projects (/projects) · People (/people) · Plan the season (/plan)
  (a task) /apps/icarus/task?t=<id>     ?new=1 starts one (&parent=, &project=, &subteam= fill it in)
```

Old links of the form `/apps/icarus?task=<id>` still work: they open the task page.

| Who | Can |
| --- | --- |
| Leads | Everything: any task, projects, seasons, events, milestones, templates |
| Team members | Create tasks; move, resize, change the status of, edit and comment on tasks they own or made; comment on any task |
| Guests | Look at the Gantt chart, board, tasks, log and projects. Nothing else (People and Plan the season are for the team) |

- **Gantt chart.** The design's grid: 22 px per day, the task and people columns pinned on the left, a group per subteam
  (General only when it has something), then projects as boxes under each subteam they belong to, with that subteam's
  tasks inside. A target date that comes up more than once ("Design review") is one ◆ row with a numbered ◆ for each.
  Events are lines with their name; today is a white line; weekends are shaded; school breaks from the Calendar are shaded
  gold. A bar's text says how long is left ("1w 4d left"). Options: show people, show time till the next event, show time
  left, show subtasks, full screen. **Days / Weeks** switch the chart: Weeks squeezes it to one column a week, and the
  header shows only each Sunday's date. Filters: project, All subteams / My subteam / My tasks, Hide done.
  A task with only a due date starts the day it was added; one with only a start date runs to the end of the season.
  - **Left click** a bar (or a task number) opens that task's page.
  - **Drag** a bar to move it, drag an end to resize it. A task in a project stays inside the project's dates; a Lead can
    move a project bar, which moves its tasks with it, but not shrink it past its tasks.
  - **Drag across empty days** in a subteam's heading row (or a project's row) to make a task: a bar follows the mouse,
    and on letting go the new task asks for its name (Enter saves, Esc cancels).
  - **Right click a bar:** *Mark done* and *Delete* (red; only for people who may delete that task: its creator and Leads).
    **Right click empty space:** *Add milestone* there (people who can plan the season).
  - **Saving is instant.** Every change shows on the page at once and is sent to the server in the background, one at a
    time and in order. The dot at the top right says *Saving…* or *All changes saved*; if one fails the page says why and
    reloads what the server has. Leaving while something is still saving asks first.
  - Members can move only tasks they own or made; Leads any task and any project. Guests can only look.
  - Events set in Plan the season also show on the **Calendar** (as read-only competitions; they are changed in Icarus).
  - **Export:** the sheet's CSV (TASK, OWNER(S), NOTES, STATUS, START, DUE), an **.icarus** file (JSON: the season's tasks,
    milestones and the projects they use; people by name, subtasks pointing at their parent), or print.
  - **Import:** an old Gantt sheet as CSV or XLSX (columns matched by name; a heading row with only a subteam's name starts
    that subteam; `t12 Title` and `t12.1 Title` keep their numbers as parent and subtask; dates like 1/9, Jan 9 or a real
    date cell; status as the icons or words) or an .icarus file. Tasks already in the season (same title and dates) are
    skipped, so importing twice changes nothing. People are matched by name; names that aren't on the team are listed and
    those tasks are left unassigned. A Lead importing an .icarus file also creates the projects it names.
  - **On a phone** (700 px or narrower) the Gantt only *looks*, like the design's phone version: the left column is 64 px
    and shows only the task number (`t4`, `t3.1`, with the design's lines to subtasks), the owners column is hidden, a
    subteam's name runs across the chart columns and stays in place when you scroll sideways, and there is no dragging,
    resizing, adding or right-click menu. A tap opens the task, where everything is edited.
- **Kanban board.** Columns are status, subteam, person or label; drop a card on a column to set that on the task.
  Projects get their own box. A ✓ on a card marks it done. On a phone the board only looks: no dragging and no ✓.
- **Tasks.** Season tasks, each project's tasks, and tasks with no dates, as tables you can sort and group; search,
  filters (subteam, people, project), "Just my tasks", and Open / Closed with counts. The **Tasks** menu item shows how many
  open tasks are yours in the season on screen.
- **Task page.** Title; a Markdown description with a toolbar (heading, bold, *italic*, quote, code, link, lists,
  checklist), Write and Preview, and list handling on Enter and Tab. A triple-backtick block is a code block with a
  **Copy** button. Typing `@` offers people (by name) and subteams, `t` tasks, `p` projects and `#` the open issues of the
  GitHub repository (the task's issue repository, else its project's, else its season's); they become links (and
  `@username` notifies that person; a person is shown by name, not username). Each checklist item in the preview can
  become a task or a subtask. **Subtasks go two levels deep** (`t1`, `t1.2`, `t1.2.3`) and no further. **Attach files** goes
  to the team's Drive (the Files helper's `icarus` area), and names download through the site. Below: the conversation
  (comments can have files too) and the history.
  - **Changes save the moment they are made** (the title after a short pause; the saving dot shows it). The description
    has an **Update task** button; a new task has **Create task**. There is no Save changes button.
  - **Add subtask** has a green **done** check (green button, white check) to its right. Clicking a section's heading in the
    right-hand column opens it, the same as its gear.
  The right-hand column: status, people, **labels** (free text; a label's colour comes from its name), project, subteam,
  dates, relationships, the GitHub issue (**Create GitHub issue**, or **Link existing…** by number; a green dot means in
  sync), and **needs materials** (tick a material when it has been received; the Inventory stock and **Add to BOM** show
  for what hasn't), then the Production parts for the task.
- **Log.** Started, done, edited (title, description, other), comments, reopened, cancelled and project changes, by day,
  with the days a finished task took. Built from the history Icarus writes whenever a task is saved, plus the comments.
- **Projects.** Cards with the project's colour (six to pick from, or any), its subteams, parts being made, BOM spending
  and tasks done. Leads create and edit them, set the dates, and connect a GitHub repository.
- **People.** Everyone's subteams and GitHub usernames; members change their own, Leads and Mentors anyone's.
- **Plan the season.** Everything about seasons is here (the only place a season is chosen):
  - **Seasons** table: each season with **Preview**, **Make current** and edit. The **current season** is the one everyone
    sees; only one season is current. **Preview** shows another season on *your* screen only (kept in your browser;
    nobody else sees it, and it never changes the current season).
  - A season's page holds its details (name, dates, GitHub repository for `#` issues), its **Events** (looked up by code on
    The Blue Alliance, or typed for a scrimmage; events belong to the season they are made in), its **Milestones**, a
    **Save this season as a template** button, and a red trash button that deletes the season with its tasks, comments,
    milestones and events after you type the season's name.
  - **New season** has a **template** dropdown (blank, or a saved template), dates and an optional GitHub repository.
  - **Templates** table: the saved templates.
  - At the top of the sidebar every Icarus screen shows the season on screen as a plain **indicator** ("Current season", or
    "Previewing: only you see this season"). It is not a selector.

**People's usernames.** The @username people type is their name with no spaces plus the last four digits of their student ID
from the roster, like `samlee4821`; someone with no student ID (a mentor, a parent) gets four made-up digits that they
keep. Everywhere a person is shown, their name is shown instead of the username.

**Old Gantt sheets.** The team's earlier Gantt charts in Google Drive were imported in Dec 2026 as seasons (2026
Competition, Design Offseason 2025, Offseason 2025, Offseason 2025 To-Do, Summer Bot 2025, Beach Blitz 2024, Beach Blitz
2022 and 2022 Regional: 175 tasks, their events and milestones). A sheet's owner names are kept in each task's notes
(people are not matched to members), and ended seasons' tasks are marked done.

## What it replaces

One Google Sheet per season. Each sheet has columns TASK, OWNER(S), NOTES, STATUS, START and DUE, then one column
per day. Above the days are two countdown rows (days left and weeks left until the season's end date), the month,
the date and the weekday. Tasks are grouped under a subteam heading (for example "Programming"). Events such as
"SOCAL SHOWDOWN" and "BEACH BLITZ" are typed onto their day. Status is one of four: 🗒️ Not Started, ✏️ In Progress,
✅ Done, 🚫 Cancelled. A row's bar is colored by hand.

Icarus keeps all of that and removes the hand work. The [checklist below](#everything-the-sheet-does) goes through
the sheet feature by feature.

## Words

| Word | Meaning | Written as |
| --- | --- | --- |
| Task | One piece of work, like a GitHub issue | `t42` |
| Subtask | A task inside a task, to any depth | `t42.1`, `t42.1.3` |
| Project | A group of tasks with a goal (new scouting app, elevator code, Summer Bot) | `p10` |
| Milestone | A target date. For the whole team (scrimmage, kickoff) or for one or more subteams (design review, design talk with programming) | name and date |
| Event | A competition or scrimmage, defined by its event code, with a display name | `2027casd` → "San Diego Regional" |
| Season | One Gantt chart: a start date, an end date and a template | "2027 Competition" |

Task numbers and project numbers are separate counters, so `t10` and `p10` are different things. Numbers are never
reused. Typing `t42` or `p10` in any description, note or comment in the three apps makes a link.

## What a member can do

**Everyone (Team Member)**

- Open the Gantt chart for the current season; switch to a list, a board by status, or "My tasks".
- Filter by subteam, project, owner or status; search by number or text.
- Create a task or subtask; edit tasks they own or are assigned to; change status; comment.
- Open a project page: its tasks, its parts in Production and its BOM orders with totals.
- Pick their own subteams ([Subteams](#subteams)).

**Leads (Lead badge)**

- Edit any task; assign owners; drag bars on the Gantt to change dates.
- Create and edit milestones, events, projects and seasons.
- Edit templates and start a new season from one.
- Connect a project to a GitHub repository.
- Change any member's subteams (Mentors can too).

A person with several badges gets the rights of the highest one.

## Subteams

The team has five subteams: **Design, Manufacturing, Programming, Electrical and Operations**. Each is a **Wix
badge** (`Subteam: Design`, `Subteam: Manufacturing`, ...), so every app on the site can use it, not only
Icarus. In Icarus a subteam decides which group of rows a task sits in, which milestones apply to a person, what
"My subteam" filters to, and which GitHub label maps to it.

On the Gantt the groups appear in that order, after a **General** group for whole-team tasks that belong to no
subteam (the sheet template has the same heading).

Assigning has to be quick, so there are three ways:

| Where | Who | How |
| --- | --- | --- |
| Icarus → **My subteams** | Any member, for themselves | Tick boxes. Shown the first time a member opens Icarus |
| Icarus → **People** | Leads and Mentors, for anyone | One table: a row per member, a tick box per subteam, with search and "select many, then set" |
| Site Manager (`/apps/site`) → Members | Web Admins | The same table next to the other badges, once Site Manager can assign badges (#100, #109) |

A member can be on several subteams. Subteam badges give no planning rights; the single **Lead** badge does. Only
Web Admins can give Lead, Mentor, Booster or Supervisor. The list of subteams is edited by Leads in Icarus; adding
one creates its badge.

Badges are changed by the backend, never by the browser
([Operations Architecture](Operations-Architecture#subteam-badges)).

## A task

| Field | Notes |
| --- | --- |
| Number | `t42`, given by the server |
| Title, description | Description supports links and `t`/`p` references |
| Parent task | Makes it a subtask (`t42.1`) |
| Project | One, optional |
| Subteams | One or more |
| Owners | One or more members (replaces the typed OWNER(S) column) |
| Status | Not Started, In Progress, Done, Cancelled (the same four as the sheets) |
| Start, due | Dates. A task with no dates shows in the list but not as a bar |
| Notes | The sheet's NOTES column |
| Relations | **Parent / child**, **needs completion of** (blocked by) / **blocks**, **related to** |
| Needs materials | Links to Inventory items or BOM lines, each with a quantity ([how it behaves](#needs-materials-and-needs-part)) |
| Needs part | Links to Production parts |
| GitHub issue | Optional link, kept in sync ([GitHub sync](#github-two-way-sync)) |
| History | Who changed what and when |

A task that "needs completion of" an unfinished task shows as blocked. The app warns, and does not stop anyone,
when a task is due before the task it depends on.

## The Gantt view

- One row per task, grouped by subteam, then project; subtasks fold under their parent.
- **Countdown rows** above the days, as in the sheets: days left and weeks left to the season's end date, then
  month, date and weekday. Saturdays and today are highlighted.
- Bars are drawn from start to due and colored by status (overdue is marked). No hand coloring.
- Milestones are diamonds on the row of each subteam they belong to; whole-team milestones and events are vertical
  lines across every row with their display name.
- Dependency arrows between bars (can be turned off).
- Leads drag a bar to move it or drag its end to change the due date.
- On a phone the default is the list ("My tasks" first); the chart scrolls sideways with the task column pinned.
- **Print / export:** a printable chart, and a CSV in the sheet's column order (TASK, OWNER(S), NOTES, STATUS, START,
  DUE).

### Everything the sheet does

Checked against the "Gantt Chart Template" and the 2026 and 2027 Competition sheets. If the team uses something in
the sheets that is not in this table, it is missing from the plan and should be added here.

| In the sheet | In Icarus | When |
| --- | --- | --- |
| Title and "Project Due" / season end date | The season's name and end date | First release |
| Days-left countdown row (112, 111 ... 0) | Same row, counted to the season's end date | First release |
| Weeks-left countdown row (16, 15 ... 0) | Same row | First release |
| Month, date and weekday rows | Same rows | First release |
| TASK, OWNER(S), NOTES, STATUS, START (START-BY), DUE columns | Same columns, pinned on the left; owners are real members | First release |
| Subteam heading rows ("Programming", "General") | Groups that fold open and shut | First release |
| Status key: 🗒️ Not Started, ✏️ In Progress, ✅ Done, 🚫 Cancelled | The same four statuses and icons | First release |
| A colored bar between start and due | Drawn automatically, colored by status | First release |
| Events typed on their day ("SOCAL SHOWDOWN", "BEACH BLITZ") | Event lines from the event's code, with the display name | First release (typed by hand until step 6 brings FIRST / TBA) |
| "Note: color full row..." directions and the Saturday note | Not needed; Saturdays are highlighted | First release |
| Adding columns to make the chart longer | Change the season's dates | First release |
| Free choice of bar color per row | A color per project or per subteam, chosen once | Later (**Proposed**; bars are colored by status first) |
| Typing anything into any day cell | A note pinned to a task on a date | Later (**Proposed**) |
| A countdown to each event, not only to the season's end | "Days to next event" beside the title, and on each event line | Later (**Proposed**) |

## Templates and seasons

A template is a saved set of tasks, subtasks and milestones whose dates are stored as offsets from an anchor date
("kickoff + 3 days", "first event − 14 days"). Two templates ship first, **Season** and **Offseason**, and leads
can edit them or add more (Summer Bot, Summer Camp).

Starting a season: pick a template, set the anchor dates, choose the events, review the generated tasks, confirm.
Nothing is created until the confirm step. Changing a template later does not change seasons already started.

**Proposed:** fill the first Season template from the 2026 Competition Gantt and the Offseason template from the
"Offseason 2025" and "Summer Bot 2025" sheets, then let leads correct them.

## Events (FIRST, The Blue Alliance)

- A lead adds an event by its code. The app fetches the name, dates and location from The Blue Alliance (and the
  FIRST Events API as a second source) through the backend, because the API keys must stay off the public site.
- Each event has a **display name** the team can change ("Beach Blitz" in place of the official name).
- **Add the team's events:** one button lists every event Team 6220 is registered for in a year.
- Events that are not in either system (local scrimmages) are added by hand with a made-up code or set as a milestone.
- Event dates refresh once a day. If an official date changes, tasks tied to that event by a template offset are
  flagged for a lead to review; they do not move by themselves.
- Nexus and match13 are [later](Operations-Overview#later-not-in-the-first-release).

## GitHub two-way sync

Covers every repository in the Team-6220 organization. A lead connects a repository to a project; from then on:

| On GitHub | In Icarus |
| --- | --- |
| New issue in a connected repository | New task in that project, linked to the issue |
| Title or description edited | Task title or description updated |
| Issue closed / reopened | Task set to Done (or Cancelled if closed as "not planned") / back to In Progress |
| Assignees changed | Task owners changed, for members whose GitHub username is known |
| Label matching a subteam name | Task subteam set |

| In Icarus | On GitHub |
| --- | --- |
| Title or description edited on a linked task | Issue updated |
| Status set to Done or Cancelled / reopened | Issue closed (completed or not planned) / reopened |
| Owners changed | Assignees changed |
| "Create GitHub issue" on an unlinked task | New issue, linked |

Rules that keep it safe:

- Dates, relations, materials and parts live only on the task. GitHub has no place for them.
- If both sides changed since the last sync, **the newer edit wins** and the other is kept in the task's history.
- Synced changes are written to GitHub by a team bot account. Closing or reopening from Icarus also posts a comment
  saying who did it ("Closed from Icarus (team6220.org) by Alex.").
- Sync runs every 5 minutes, so a change can take up to five minutes to appear on the other side. **Sync with GitHub
  now** on Icarus → Projects runs it at once.
- Deleting a task never deletes an issue, and the other way round.
- Pull requests are not synced.
- Each member sets their GitHub username on Icarus → People (Leads, Mentors and Web Admins can set anyone's). Without
  it, issues assigned to them come in without an owner.
- Only repositories in the Team-6220 organization can be connected.

**Built (step 6).** Not yet: showing a task's linked pull requests, and syncing subteam labels back to GitHub
(labels are read from GitHub only).

## Needs materials and needs part

- **Needs materials** (decision 11: link and warn only). A task lists Inventory items or BOM lines with a quantity.
  The task shows each item's current stock and location, or the BOM line's state (waiting for signatures, ordered,
  received). If stock is below what the task needs, the task shows a warning and an **Add to BOM** button that
  starts a BOM line for the shortfall. Stock counts never change from a task.
- **Needs part.** A task lists Production parts. The task shows each part's status and who is making it. A task can
  also start a part request, which opens Production's form with the task and project filled in.

## Apollo (the team's Hermes agent)

Apollo uses the shared API ([Operations Architecture](Operations-Architecture#api-for-apollo)) to list, create and update tasks,
projects and milestones, and to ask "what is overdue", "what is blocked" and "what is assigned to this person".
Everything Apollo writes is recorded under the Apollo user in the task history.

## Not in the first release

Time tracking, workload charts, recurring tasks, attendance-based capacity, critical path, Nexus and match13.

## Done means

- A lead can start the 2027 season from the Season template in under ten minutes and the chart matches what the
  sheet would have shown (countdown rows, events, subteam groups).
- A member can find their tasks and change a status on a phone in three taps from `/apps`.
- A linked GitHub issue and its task agree within five minutes of a change on either side.
- A task that needs an out-of-stock item shows the warning and can start a BOM line.

---
_Moved from `docs/operations/ICARUS.md` in the repo on 2026-11-21. This wiki page is now the source of truth._
