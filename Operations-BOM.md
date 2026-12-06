# BOM app (`/apps/bom`): plan

> **Built (steps 0–6, Nov 2026) and rebuilt like the Business screens in Dec 2026 (see "The screens"); the "Not in the first release" items are still to do.** The real-data setup is in [Operations Setup](Operations-Setup).
> Part of the [Team Operations plan](Operations-Overview). Source: issues
> [#147](https://github.com/Team-6220/team6220.org/issues/147) and
> [#156](https://github.com/Team-6220/team6220.org/issues/156), and the BOM sheets in Google Drive ("BOM Template",
> "2026 Offseason BOM", "2026 Competition BOM").
>
> "BOM" here means what the team's sheets mean: the **list of things to buy**, grouped into orders.

## What it replaces

One Google Sheet per season (for example "2026 Offseason BOM"). Each **tab is one order** ("Order 1", "Summer Bot
(Order 2)", "Order 5 (Super Pit)", "Mouser Order"). Inside a tab, lines are grouped under **vendor headings**:
Amazon, McMaster-Carr, AndyMark, REV Robotics, The ThriftyBot, WestCoast Products, Ganahl Lumber (in-person) and
Single Items. Columns:

`Item Name · Link · Item Cost · Qty · Cost · Two Mentor Signature (two columns) · Ordered · Received · Store Subtotal
· Store Total · Total · Comments`

Each vendor block also has an **Order Date** and an **Approval to Order** cell, a subtotal (before tax and shipping)
and a total (what was really paid). The tab shows a grand total. The Mouser tab adds a vendor part number column.

## The screens (rebuilt Dec 2026)

The BOM uses the shared left menu like Business does. Each screen has its own address.

| Menu | Address | What it does |
| --- | --- | --- |
| BOM picker (top of the menu) | | Chooses the season's BOM. Leads also get **New BOM** (`/apps/bom/newbom`, optionally from an old sheet's CSV) |
| Orders | `/apps/bom/order?o=<id>` (`/apps/bom` opens the newest) | One order in three modes, below. The menu lists every order of the chosen BOM |
| Needs my signature | `/apps/bom/sign` | Mentors and boosters: every line in a finalized order they can still sign, by vendor, picked with drag or shift-click, signed together |
| Waiting to arrive | `/apps/bom/arriving` | Ordered lines not all here yet. The gold **Received** button asks how many arrived and what to do in Inventory (add to the part, make a new part, or don't track) |
| New order | `/apps/bom/neworder` | Leads: plain, for a project, custom-named, or from an old sheet tab (CSV). A new order starts with **no vendor boxes** |
| Vendor preferences | `/apps/bom/prefs` | The vendor list (each can have a picture), the vendor each item type usually goes to, and specific items; leads change them |
| Spending | `/apps/bom/spending` | What is asked for on orders not placed yet, what was paid (with tax and shipping), by order and by vendor |

### One order: Edit, Review, Order

- **Edit.** Everyone on the team types in the boxes: item name, link, cost, quantity, a note (the notepad in the row's ⋯ menu). **Enter** moves to the same box
  of the next row, and after the last row opens a new one; in the new-item row Enter goes across (name, link, cost, quantity) and the quantity's Enter saves it and opens the next.
  Typing a name lists old items that match; **Tab** takes the highlighted one (its link and cost fill in when empty) and goes on to the next box. A link shows without `https://www.` and is clipped when long; click into it to
  see all of it, or use the ↗. **Add item below** is in the ⋯ menu; the **+** adds to the end. The **⋮⋮** handle only **drags** a row to a new place in its vendor box (a phone uses **Move up / Move down** in the ⋯ menu). **Click the empty space of a row** to pick it (Shift for a range, Ctrl or Cmd to add one; on a phone a checkbox does this); picked rows can be copied
  (Ctrl+C or Copy), moved to another order (**Move to…**) or removed. **Click the thin line between rows** to add an item there. Ctrl+V with a vendor box clicked pastes rows after the picked row. **+ Add vendor** lists the vendors not already in the order,
  and **Other…** adds an *Untitled vendor* box to rename (it is not added to the vendor list). When the order is ready, **Finalize order** tells mentors and boosters.
- **Review.** Once finalized, mentors and boosters **Approve** (sign) a line, or **Approve all** for a vendor, or pick several and press **Approve picked**. A vendor whose lines all have two signatures gets **Approval to order**.
- **Order.** Whoever places the order types the vendor's **order total** (tax and shipping included); only then can **Ordered** be ticked (and only for lines with two signatures in a box with Approval to Order). **Received** opens the same
  dialog as Waiting to arrive. Ordered lines are frozen. The finalizer or a lead can **Reopen** an order until something is ordered.
- **Placeholders** (top of Edit): things asked for with **Add to BOM** (Inventory's low-stock list and part editor, Icarus, the cut planner) or by Apollo wait here. Each shows its details (editable), a vendor box
  filled from **Vendor preferences** (specific item first, then item type; "✓ Preferred vendor for electrical connectors"), and **Approve**, which makes a line in that vendor's box of the order you are looking at.
  Asking again for something already waiting adds to its quantity.

Orders from before Finalize existed count as finalized, so signing keeps working on them.

## Words

| Word | Meaning |
| --- | --- |
| BOM | One season's purchasing: "2027 Competition BOM" |
| Order | One round of buying inside a BOM (a tab today) |
| Vendor section | The lines for one vendor inside an order |
| Line | One item: name, link, unit cost, quantity |
| Catalog item | A remembered thing the team buys, with its supplier options and last prices |
| Saved list | A reusable set of catalog items ("common items", "kickoff order") |

**Order names.** By default orders are numbered in sequence: `Order 1`, `Order 2`. An order can belong to a project,
and is then named after it with its own count: `Summer Bot 1`, `Summer Bot 2`. Or it can have a custom name
("Mouser Order").

## Roles

| Who | Can |
| --- | --- |
| Team Member | See BOMs; add, edit and remove lines that are not yet signed; comment; mark lines received |
| Mentor (badge, #156) or Booster (badge) | **Approve:** sign lines (two **different** people are needed per line) and give "Approval to Order". **Buy:** mark vendor sections ordered, enter the order date and the final total |
| Supervisor (badge, #156) | View only. A supervisor cannot add or change lines, sign, approve, order or receive |
| Lead | Create BOMs and orders, edit saved lists, reopen a signed line |

Mentors and Boosters have exactly the same rights here; below, "approver" means either. Mentor, Supervisor and
Booster are new Wix badges and give no other permissions (#156 covers the first two; Booster was added on
Nov 12, 2026). A person with several badges gets the rights of the highest one, so a Supervisor who is also a
Mentor can approve and buy. These checks are real: they run in the backend, not only in the browser ([Operations Architecture](Operations-Architecture#who-can-do-what)).

## A line's life

```
Draft ─▶ Signed 1/2 ─▶ Signed 2/2 (approved) ─▶ Ordered ─▶ Received (all or part) ─▶ in Inventory / not tracked
  ▲           │
  └── edited ─┘   changing the item, link, cost or quantity of a signed line removes its signatures
```

- A line needs a name, a link (or "in person"), a unit cost and a quantity before it can be signed.
- An approver cannot sign the same line twice. An approver who added a line may sign it; the second signature must be
  someone else.
- Only approved lines can be marked Ordered. A vendor section also needs an approver's Approval to Order, and its order total entered first.
- An order is signed only after it is **finalized** (the people who built it say it is ready).
- Editing a signed line clears its signatures and says so before saving, so nobody approves one price and orders
  another.

### Signing many lines at once

Approvers rarely sign one line at a time, so (decision 5):

- **Drag** down the signature column to select a run of lines.
- **Click** one line, then **shift-click** another to select everything between them.
- **Sign section** on a vendor heading, or **Sign order** at the top.
- Then one **Sign selected (12 lines, $431.20)** button with a confirm step that lists the lines and the total.
- On a phone: long-press to start selecting, then tap or drag.

Lines the approver has already signed, or that are not ready, are skipped and counted in the confirm step.

### Ordering

The buyer's view of a vendor section (a Mentor or Booster, on the **Order** tab) has:

- **Open all links** for that vendor (#147), and a copyable list of part numbers and quantities.
- A short checklist for whoever is ordering, including future booster volunteers (#147): the options (size, color,
  pack count) match the line; the price matches; then enter the **final total including tax and shipping**.
- The **order total** box, then **Ordered** ticks on each line: sets the order date, who ordered and the final total.
- If the price at checkout is different from the signed price by more than a small amount (**Proposed:** $5 or 5%),
  the line goes back for signatures.

### Receiving into Inventory

Marking lines **Received** opens a confirm step (decision 14). For each line:

| The line is | The step offers |
| --- | --- |
| Linked to an Inventory item | "Add 10 to *Anderson Battery Connector* (now 4 → 14)". The quantity can be changed for a short shipment |
| Not linked, but a similar Inventory item exists | Pick the match, or create a new item |
| Not linked | **Create Inventory item**, prefilled with name, supplier and link; the member picks category and location |
| A consumable or a one-off | **Don't track** |

Part of an order can be received; the line then shows "6 of 10 received". A pack ("100-pack zip ties, qty 3") asks
how many units to add.

## Adding lines faster

- **Catalog and remembered prices** (decision 17). Every received line teaches the catalog: item, vendor, link, last
  price paid and date. Typing a name suggests catalog items. An item with several supplier options shows them side
  by side with the cheapest known price marked, and the member chooses.
- **From Inventory:** a low-stock item has **Add to BOM**, which uses its catalog entry.
- **From a task or the cut planner:** **Add to BOM** for a shortfall, with a link back to the task or part.
- **Saved lists:** "Buy common items" opens a saved list with quantities to adjust, then adds the chosen lines to an
  order. Lists can be marked as suggested for a time of year (kickoff, before first event), which is how this plan
  reads "default BOM orders for certain times" in #147 (open question 3).
- **Paste a link:** the vendor is guessed from the link's website and long tracking parameters are trimmed from
  Amazon links.
- **New vendor:** adding a vendor adds a section; vendors are shared with Inventory's supplier list.

## Export and import

- **Export** one order or a whole BOM as CSV or XLSX in **exactly today's layout**: the same columns in the same
  order, vendor heading rows, the Order Date and Approval to Order cells, Store Subtotal, Store Total and the grand
  total, with one tab per order in the XLSX. Signatures export as the signers' names ("Tamas V"), as in the sheets.
  A test compares the export of an imported 2026 BOM with the original sheet.
- **Import** an existing BOM sheet (downloaded as XLSX or CSV): the importer reads tabs as orders and heading rows
  as vendors, shows what it understood, and saves after a confirm step. Imported signatures are kept as text and
  marked "imported", since they were not made by a signed-in approver.
- The website is the source of truth. There is no live sync with Google Sheets (decision 6).

## Connections

| With | How |
| --- | --- |
| Inventory | Receiving adds stock or creates items; low stock starts lines; suppliers are one shared list; an item page shows its open BOM lines |
| Icarus | A task's "needs materials" can point at a line and shows its state; a project page shows its orders and what was spent |
| Production | The cut planner can start a line for missing stock |
| Apollo | Reads BOMs and totals, **adds placeholders** (`addPlaceholder`: "add camera lens wipes to the BOM"), lists what is waiting for signatures (`bomWaiting`) and what is on its way (`bomArriving`), reports "what is waiting for signatures" and "what was ordered but not received", and can **mark lines received and add them to Inventory**. Apollo can never sign, approve or mark ordered. See [Apollo](#apollo) |

## Apollo

Apollo, the team's Hermes agent, can **add a placeholder** (name, quantity, optional link, note and item type; it shows on the order screen as "Asked Apollo: ..." for a person to check, pick a vendor and approve), and can receive deliveries, for example when someone tells it "the REV order came,
everything was in the box".

- It uses the same receiving step as a person: for each line it adds the quantity to the linked Inventory item,
  creates the item, or marks the line "don't track".
- If a line is not linked and Apollo is not sure which Inventory item it matches, it must ask a person, not guess.
  The backend refuses a receive request that leaves this choice out.
- Everything is recorded under the **Apollo user**: the line shows "Received by Apollo", the Inventory item's
  history shows "Apollo added 10 (BOM line, Order 4)", and the entry names the member who asked Apollo when Apollo
  passes that along.
- A person can undo a receive from the line's history, which takes the quantity back out of Inventory.

## Money shown

Per vendor section: subtotal of lines, final total paid. Per order and per BOM: total requested, approved, ordered
and received. Per project: total across its orders. **Proposed:** a budget amount per BOM with a bar showing what is
left.

## Not in the first release

Live prices and shipping estimates, receipt uploads and tax categories, a cart-filling agent, live Google Sheets
sync, vendor accounts or payment of any kind. The app never stores card numbers or vendor passwords.

## Done means

- A Supervisor can open every BOM and cannot change anything, even by calling the backend directly.
- A mentor or booster can sign thirty lines in one action by dragging or shift-clicking, and cannot provide both
  signatures for a line.
- A line cannot be marked Ordered without two signatures from different mentors or boosters, even by someone calling the backend directly.
- Receiving a linked line raises the Inventory count with no second entry.
- The exported file for an imported 2026 order matches the original sheet's layout cell for cell.
- Someone who has never ordered for the team can place a vendor order using only the app's checklist.

---
_Moved from `docs/operations/BOM.md` in the repo on 2026-11-21. This wiki page is now the source of truth._
