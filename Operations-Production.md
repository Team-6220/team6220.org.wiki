# Production app (`/apps/production`): plan

> **Rebuilt to the design in Dec 2026** (Design and Manufacturing roles from badges, tracker by subassembly, print queue, log). The real-data setup is in [Operations Setup](Operations-Setup).
> Part of the [Team Operations plan](Operations-Overview). Source: issue
> [#207](https://github.com/Team-6220/team6220.org/issues/207), the "Production Form" and "Production List" in
> Google Drive, the "Production Tracker/To do list" doc, and the cut planner that already exists inside Inventory
> ([DATA-MODEL.md](https://github.com/Team-6220/team6220.org/blob/main/apps/inventory/docs/DATA-MODEL.md)).

## What it replaces

| Today | Becomes |
| --- | --- |
| Production Form (Google Form) | **Design → Request a part** |
| "Production List" sheet (Status, Manufacturer, Submitted, Designer, Part Name, CAD Link, Project, Materials, Quantity, Accuracy, Priority, Due Date, Method, Files) | **Manufacturing → Tracker** |
| "To do list" doc where people type their name next to a part and "(unfinished)" | Claiming a part, and handing it back with a note |
| Cut planner and "Mark as cut" inside Inventory (`inventory_production`) | **Manufacturing → Cut planner** and **Confirm cut** when a part is finished |
| A free cut-list website (like opticutter.com) for manual planning | **Manufacturing → Cut optimizer** |

## Layout and who can do what

Each screen has its own address and menu item.

```
/apps/production
  Design          Request a part · Requests · Print queue
  Manufacturing   Tracker · Shapeoko pending · Cut planner · Cut optimizer · Log
  (a part)        /apps/production/part?p=<id>: details, cut plan (the real stock piece drawn with its reserved spots), history and comments
```

Who may do what comes from badges, checked on the server ([Operations Server](Operations-Server)). Everyone on the team can read every screen and comment. Leads can do everything.

| Badge | Can |
| --- | --- |
| `Subteam: Design` (and Leads) | Request parts, edit their own requests (Leads: anyone's), **cancel** a part, edit a print, reorder the print queue |
| `Subteam: Manufacturing` (and Leads) | **Claim**, pause and finish parts, set up and release Shapeoko parts, move prints along, plan cuts |

A person on neither subteam can look but not change anything. Mentors and Boosters can look.

## A part

| Field | Notes |
| --- | --- |
| Number | `PR-0123`, given by the server |
| Part name | "Same as CAD" |
| Designer | The signed-in member who requested it |
| Subassembly | Free text with a picker of earlier names ("Elevator", "Intake"); the Tracker groups by it |
| Task | Optional Icarus task. The project, due date and urgency come from the task. Without one the form asks for them |
| CAD link, files | The Onshape link stays on the part. STL (prints) and STEP (Shapeoko) files are uploaded to Drive, or pasted as a link |
| Material, thickness, size | From the method: handmade (sheet, polycarbonate, tube, bracket, hex shaft), Shapeoko (sheet, polycarbonate), print (PETG, PLA, TPU). Length and width are optional but let the Cut planner place it |
| Quantity, accuracy | |
| Method | Handmade, Shapeoko (CNC), 3D print |
| Status | See below |
| Claims | Everyone who worked on it, with when, and where the piece was put or left |

### Status

```
Pending setup (Shapeoko only) ─▶ Open ─▶ In progress ─▶ Done
                                  ▲          │ Pause (says where it is)
                                  └─ Paused ◀┘
Prints: Queued · Next · Printing · Done (Failed goes back to Queued with the reason)
Cancel requested ─▶ Cancelled
```

- **Claim:** several people can claim a part. Claiming also claims its Icarus task; finishing the part marks the task done once all the task's parts are done.
- **Finished ✓:** asks "Where did you put it?". For a part planned on Inventory stock this runs **Confirm cut** first (below).
- **Pause:** asks where the piece was left. The part stays In progress while anyone else still has it.
- **Cancel:** Design (or a Lead) asks. A part nobody started is cancelled at once; otherwise whoever claimed it must **Verify cancel** (they are notified).

## Design section

- **Request a part:** pick how it is made first; the form follows. Only Design and Leads see it working.
- **Requests:** every part, newest first. Click a cell to edit it (your own, or anyone's for Leads). A "Just my requests" toggle replaces the old My requests screen. Sort from the column headers; group by task, method, material, status or requester.
- **Print queue:** the order is the priority. Drag a row (or use the arrows) to change it. Columns: part, filament, printer, estimate, status. "Add a print" opens the request form for a print.

## Manufacturing section

- **Tracker:** parts grouped by subassembly with "1 of 4 made" and **Open subassembly**; filters for subassembly, method, mine and unclaimed. Each row has the buttons that fit: Claim, Finished ✓, Pause, Verify cancel.
- **Shapeoko pending:** cards for parts waiting for setup. **Set up and release** takes the stock size, toolpath file and notes; the part becomes Open and records who released it. Manufacturing is notified when one arrives, and the menu shows the count.
- **Log:** claimed, finished, paused, cancelled, edited and comments, by day, with the time taken. Filter by event, subassembly or person, "Just my tasks", and search.

### Cut planner

Moved from Inventory and rebuilt in React. Unchanged rules: it works on Inventory's real stock, offcuts before full sheets, extra stock around each part (1/4 in by hand, 3/4 in or 1 in on the Shapeoko), and **Reserve these spots** so nobody cuts the same piece twice. Design and Leads can also type parts straight in; they become requests.

### Confirm cut updates Inventory

When someone finishes a part that has reserved spots, the stock piece is first replaced by what is left of it (Inventory's "Mark as cut" rule); leftovers are flagged to measure at the next audit. Cancelling a part gives its spots back.

### Cut optimizer

The design's optimizer, with nothing saved and Inventory untouched. Its engine is in `packages/cut-engine` (`dxf.ts`, `nest.ts`, `bars.ts`) and its look is the design's own stylesheet (the `.cutopt` rules in `apps/production/src/production.css`).

- **2D Sheets:** guillotine ("rip-first") nesting with kerf. DXF files are read as real outlines (lines, arcs, circles, polylines, splines). **Interlock parts** tries pairs of parts against each other on a raster and packs the pairs that save material. Every cut is recorded, numbered and measured, on the screen and in the PDF. Settings: units, kerf, DXF scale, 90° rotation, show cut order / lengths / part sizes.
- **1D Bars:** tube and shaft, longest first with 400 shuffled tries; leftovers at least the "reusable" length count as reusable, shorter ones as scrap.
- **Choose from Inventory** and **Import from Production** fill the stock and part lists from the real data.
- **Export PDF** makes the team's branded PDF in the browser (jsPDF 2.5.1; the Jura and Karnivore fonts and the logo are in `packages/assets`). It is a pure drawing of the result, one page per sheet.

### Files

Uploaded STL, STEP and toolpath files go to the team's Google Drive through the **Files helper**: the team's general file-store Apps Script on the programming account (`backend/apps-script/files`). Everything is kept under one Drive folder (Script Property `FILES_FOLDER`); each kind of file is an *area*, a folder of its own inside it. Production's is `production` and Icarus's is `icarus` (files attached to tasks and comments); the media gallery can add its own later. Redeploy the helper's `Code.gs` after an area is added. It is separate from the ops timer (an unattended clock) and from Business Files (which sends email as the business account). The Wix secrets are `TEAM_FILES_URL` and `TEAM_FILES_SECRET`. Each uploader gets a subfolder. The site never keeps the files. Opening one downloads it through the site, so nothing in Drive needs to be public. A pasted link also works, and until the helper is set up uploads say so and links still work.

## Connections

| With | How |
| --- | --- |
| Inventory | Reads raw materials, material lists and locations; writes leftovers on Confirm cut. Inventory's own Cut planner and Production page are gone: its Raw Materials tab has a **Plan cuts in Production** link instead. Its cut jobs (`inventory_production`) are still what a part's reserved spots are |
| Icarus | A part can belong to a task and a project; the task shows the part's status. A part's due date defaults to its task's due date |
| BOM | If no stock piece fits, the planner offers **Add to BOM** for the material |
| Apollo | **Lists** parts (`listParts`: by status, method, unclaimed, or due within N days, with a count of every status), **creates** requests and **comments**. It cannot claim, finish or cancel, which are for people with the Manufacturing and Design badges |

## Moving the existing data

- The Production List sheet had no rows, and no cut-planner jobs needed moving, so nothing was imported. Old production tracker sheets stay in Drive as history.
- Inventory's own Cut planner and Production page were removed from its screens (Dec 2026), the same way the old Apps Script app was retired. The Apps Script files stay in `backend/apps-script/inventory` as the original; `apps/inventory/test/shim.test.ts` lists `JsPlanner.html` as removed on purpose.

## Not built yet

Automatic 2D outlines and nesting from STL files ([#220](https://github.com/Team-6220/team6220.org/issues/220)), printer hookup, G-code generation, machine time estimates, tool wear tracking.

## Done means

- A designer can request a part from a phone in under a minute.
- A manufacturer can see what to make next, claim it, and pause it with a note on where it is.
- Finishing a part cut from Inventory stock changes the stock piece with no second entry.
- A Shapeoko part shows who set it up and released it.
- Only Design can cancel and only Manufacturing can claim, and the server says so.
