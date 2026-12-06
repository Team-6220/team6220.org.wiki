# Business (`/apps/business`)

> **Live (Dec 2026, [#319](https://github.com/Team-6220/team6220.org/pull/319)).** The sponsor and
> grant trackers, Stats, the whole **1-2-3-100** fundraising workflow, and Operations' sponsor emails, benefits, social posts
> and packet moved from Google Sheets and Docs into the website, through `/api/ops` like the [Calendar](Operations-Calendar).
> Part of the [Team Operations plan](Operations-Overview). The old tracker Sheet's sponsors and grants (2019–20, 2022–23,
> 2025–26) were imported once in Dec 2026; the Sheet is no longer the source.

## Who sees what

| Who | Does |
| --- | --- |
| Team members (`Team Member`) | Do their own **1-2-3-100**; see every company and grant's stage (so two people never pitch the same company) and **Stats**; copy the **Answer bank**; read the **Email templates**; download the **Sponsorship packet** |
| Operations (`Subteam: Operations`) and leads (`bizApprover`) | Approve what students send, see everyone's status, send sponsor emails, change the templates, change the social post template. Web admins can also upload the packet (`packetUploader`) |
| Leads | The 1-2-3-100 settings and the Answer bank |
| Business role: Operations, leads, mentors and boosters | See contacts, amounts and notes; change anything on the trackers; use Sponsor benefits and mark posts |

## Screens

| Menu section | Screen | Address | What it does |
| --- | --- | --- | --- |
| 1-2-3-100 | My 1-2-3-100 | `/apps/business/my` | Pick restaurant day, grants, sponsor pitches or merch, and see progress and the next step |
| | Restaurant day | `/apps/business/restaurant` | Plan (flyer, distance from school, date), then the result with the proof |
| | Grants | `/apps/business/grants` | Two grants: plan and application PDF for approval (with the **Kind** of grant and **Quick answers** from the Answer bank), then the submitted application |
| | Sponsor pitches | `/apps/business/pitches` | Plan, the email built from the template, sent, follow-ups, the reply, the result |
| | Merch | `/apps/business/merch` | Sales toward the goal |
| Trackers | Sponsor tracker, Grant tracker | `/apps/business/sponsor-tracker`, `/grant-tracker` | Companies and grants by stage; prior sponsors. At the top: the **season** box, **+ Add**, **Import** (from a previous season, or a CSV file) and **Export**. Each row has an edit menu with the type of funder and **Delete** (grants also have their questions and answers) |
| | Stats | `/apps/business/stats` | Money raised, stage counts, the 1-2-3-100 progress. The season picker is at the top of the left menu |
| Sponsor management | Sponsor benefits | `/apps/business/benefits` | What each sponsor has been given for their tier, logos missing, what to do next, and the **thank-you posts** to make |
| | Sponsor emails | `/apps/business/emails` | Invitations, thank-you letters and the monthly update: ready to send, preview, send, sent log |
| Resources | Email templates | `/apps/business/templates` | The master copy of every email, "send a test of every template", and "Check that sending works" |
| | Answer bank | `/apps/business/bank` | Team facts (legal name, EIN, links) and long answers grant forms keep asking for |
| | Sponsorship packet | `/apps/business/packet` | The PDF, its history; Operations, leads and web admins upload a new one. The main site's Sponsors page downloads the newest one |
| | Social post template | `/apps/business/social` | The background picture and the two captions for the thank-you post |
| Operations and leads | Approvals, Review, Everyone's status, 1-2-3-100 settings | `/apps/business/approvals`, `/review`, `/status`, `/settings` | Approve or send back plans and results, remind people, deadline, restaurant limit, reminders, live-list links, the pitch email copy address |

## The rules

- **Operations aren't held to the 1-2-3-100 limits.** Operations and leads (`bizApprover`) can fill out restaurant days, grants,
  pitches and merch as many times as they need (up to 25 of each), without picking an option first, and the team's restaurant-day
  limit does not stop them. What they send is **approved on the spot** (no waiting for each other), so their buttons say
  "Save and move to step 2" instead of "Send to Operations for approval".
- **Pitch emails are sent by the app.** On a student's pitch page, **Send it with the packet attached** (and **Send follow-up 1/2**) sends the email
  from `business@team6220.org` through the helper, attaches the newest sponsorship packet, copies the addresses in the 1-2-3-100
  settings (**Pitch emails** box; leads change it), sets replies to `operations@team6220.org`, and marks the pitch sent (follow-up
  reminders start, the company goes to the Sponsor tracker as Pending). The pitch page then says which packet went out (`sentPacket`). Students can still open Gmail themselves; no packet is attached then.
- **Type of funder** (the grant kinds: FIRST, Local, Corporate, Foundation, Government) is on every sponsor, grant and pitch. A pitch
  plan needs it; it is copied to the Sponsor tracker, and a grant that is added to the Sponsor tracker brings it. A **Local** funder
  puts the word Local in a pitch email's subject (the optional `[Local?]` field). The contact name on a pitch is optional.
- **Grant questions** are pairs (a question and our answer), added and removed one by one in the grant's edit menu. They show in the
  Answer bank under Longer answers. Anyone on the team can add a question and answer to the Answer bank; leads change or remove them.
- **Show in roster.** A person with `showInRoster` set to false (an alt or test account) is skipped by the exempt list, Everyone's
  status, the 1-2-3-100 reminders and RSVP. See the Site Management issue for the toggle.
- **Slow things show they are working** (sending the tests, downloading the packet, uploading): the button changes its words and a
  small spinner says to wait. Uploads can be up to 25 MB.

- **Plan, then result.** Each 1-2-3-100 item has a *plan* (Operations approves before the student starts) and a *result*
  (Operations approves to make it count). An approved sponsor result updates the Sponsor tracker; an approved grant result
  adds the grant to the Grant tracker. Restaurant days only need the plan approved; merch only needs the end confirmation.
  The wording and the numbers live in `packages/data/src/business/fundraising.ts`, which the demo backend uses too.
- **Tier follows the amount.** For a money sponsor the tier fills in from the amount (Lion, Eagle, Griffin) and can still be
  changed by hand (`business/plan.ts`).
- **Nothing is sent automatically.** Sponsor emails go out only when an Operations member or a lead clicks Send. Each
  sponsor gets their own email from `business@team6220.org` (nobody sees anyone else), and replies go to
  `operations@team6220.org`. One look for every email: `business/emailHtml.ts` (Jura font, gold `#ffa300` links, the black
  logo with wings under the signature). The words come only from the template.
- **Email templates** are kept in Wix (`biz_templates`), not in the code, because they hold the EIN and contact details.
  The code only has plain starter text for a template that has never been saved. Fields written like `[Contact]` or
  `[Company]` are filled in; a paragraph that is only an empty field (for example `[About]`) is left out.
- **Invitations.** Operations picks the event on the Sponsor emails screen (any upcoming competition or event on the
  Calendar). There is no flag on Calendar events.
- **Benefits have no due dates.** The to-do list on Sponsor benefits only holds the monthly update, requested benefits and posts to make.
- **Benefits** come from the tier: Lion, Eagle and Griffin each get their own and everything below (`DEFAULT_BENEFITS` in
  `business/types.ts`). The thank-you, regular updates and invitations tick by themselves when the matching email is sent;
  the social post ticks when it is marked posted; the rest are changed by hand (To do, Requested, Scheduled, Done, Not
  wanted). Logo files are tracked per sponsor (Missing, PNG, SVG).
- **Social posts.** Only Eagle and Griffin sponsors that reach 5. Received get one. The picture is drawn in the browser
  from the background PNG (made in Canva, 1080 × 1080) with the sponsor's name and tier; Operations downloads it, copies a
  caption, posts it on Instagram and LinkedIn, then marks it posted or skipped. Nothing is posted automatically.
- **The packet is public.** `GET /api/sponsorship-packet.pdf` (no sign-in) sends the newest uploaded packet; until one is
  uploaded, or if the Drive helper can't be reached, it sends people to `public/sponsorship-packet.pdf`. The Sponsors page
  and the pitch screen link to it.
- **Files** (restaurant flyers, proofs, applications, the packet, the social background) are kept in the team's Drive folder
  by the Business Apps Script, never in the repository (below).

## Notifications

`biz.waiting` (something is waiting for Operations), `biz.decided` (approved or sent back), `biz.reminder` (the 1-2-3-100
deadline reminders) and `biz.followup` (a pitch's follow-up is due). They are in the Notifications catalog under the app
name **Business**. The daily job `runBizReminders` sends the reminders and follow-up nudges; the weeks before the deadline
and how often afterwards are set in 1-2-3-100 settings.

## Data

All collections are **Admin-only** in Wix (the server decides who sees which fields). Only `/api/ops` reads or writes them.

| Collection | Holds |
| --- | --- |
| `biz_sponsors`, `biz_grants` | The trackers, one row per company or grant per season |
| `biz_settings` | One row: season, deadline, restaurant limit, reminders, the live-list links, the pitch copy address |
| `biz_choices`, `biz_restaurant`, `biz_student_grants`, `biz_pitches`, `biz_merch_sales` | Each student's 1-2-3-100 |
| `biz_templates` | The six email templates (three pitch emails, invitation, thank you, team update) |
| `biz_answers` | The Answer bank |
| `biz_emails` | The log of sponsor emails sent |
| `biz_benefits` | Each sponsor's benefit statuses, and (with `benefitId` `logo`) the state of their logo file |
| `biz_posts` | Whether a sponsor's thank-you post was posted or skipped |
| `biz_social` | The social post template: two captions and the background file |
| `biz_packets` | The sponsorship packet history |

## The Drive and mail helper (`backend/apps-script/biz-files/`)

A small Apps Script web app that runs as `business@team6220.org`. The website calls it for two things: keeping files in a
Drive folder, and sending the sponsor emails. The team logo is kept inside the script (`LOGO_PNG_BASE64`) and put inside each email
as `cid:logo`, so sending never depends on fetching a picture. It only has permission to send mail, not to read it. Run the
`authorize` function once after pasting new code, then deploy a new version (Deploy → Manage deployments → pencil → New version, so the `/exec` address stays the same).
**Email templates → Check that sending works** shows the helper's version (the app refuses to attach the packet through a copy older than `HELPER_VERSION`, which lives in both `Code.gs` and
`business/emailHtml.ts`), whether Drive, email and the logo work, and whether the newest packet can be attached. **Send a test of every template** attaches the packet to the three pitch emails.
An email with both the logo and the packet is built by the helper itself (`sendWithFile_`, through the Gmail advanced service in `appsscript.json`), because Gmail's own send turns the inline logo into a second attachment.
Wix allows only a few outside calls per request, so the server sends a whole batch of emails in **one** call.

| Where | What |
| --- | --- |
| Script Properties | `ROOT_FOLDER_ID` (the Drive folder the files live under; the script never reads outside it), `FILES_SECRET` (a long random text) |
| Wix secrets | `BIZ_FILES_URL` (the web app's `/exec` address), `BIZ_FILES_SECRET` (the same text as `FILES_SECRET`) |
| Deploy | Execute as me (`business@team6220.org`), access Anyone. Every request is refused without the secret |

Without the two Wix secrets, uploads and sends answer "Uploads aren't set up yet" and nothing else is affected.

## Tests

`packages/data/test/business-server.test.ts`, `fundraising-server.test.ts`, `resources-server.test.ts`,
`email-html.test.ts`, and the `business` tests in `e2e/tests/apps.spec.ts`.
