# Team 6220 website and apps: the wiki

Start here. These pages are written for someone who has **never seen this repo** and may never have used the tools in it:
a future team member who wants to make a small change, overhaul the site, or build a new app, with zero context.
If you only have ten minutes, read [How it fits together](Architecture), then jump to the guide that matches what you want to do.

> **Status (Nov 2026).** The site is **live on Wix hosting at `https://www.team6220.org`** (switched on 2026-11-21). It is built from
> the GitHub repo [Team-6220/team6220.org](https://github.com/Team-6220/team6220.org) with Astro, hosted and logged in by
> Wix, with server endpoints under `/api`. The old `dev.team6220.org` prototype is gone. **A merge to `main` publishes the
> site by itself** a few minutes later ([Deploy and CI](Deploy-and-CI#releasing-to-the-live-site)). This wiki is the
> source of truth for the docs; the repo's `docs/` folder keeps only files that scripts check.

## I want to...

| I want to... | Read |
| --- | --- |
| Understand what all the pieces are and how they connect | [How it fits together](Architecture) |
| Learn what Astro, pnpm, React, Wix, Apps Script, GitHub Actions and the Wix CLI are | [Tools explained](Tools-Explained) |
| Change something small (a robot, a sponsor logo, summer camp on/off, merch, a link, the menu, an email address) | [Cookbook: small changes](Cookbook-Small-Changes) |
| Build a brand-new app (folder, dashboard card, data, login and badges, CI) | [Add an app](Add-an-App), then [App design rules](App-Design-Rules) |
| Release the site, understand CI, preview a change, or know where secrets go | [Deploy and CI](Deploy-and-CI) |
| Give someone access, manage badges, the login client, collections, API keys, DNS, forms, yearly chores | [Wix setup and maintenance](Wix-Setup-and-Maintenance) |
| Deploy or redeploy the Google Apps Script backends (attendance API, Ops Timer, inventory) | [Apps Script backends](Apps-Script-Backends) |
| Fix an error | [Troubleshooting](Troubleshooting) |
| Change colors, fonts or logos | [Branding](Branding) |
| Understand why the team builds its own apps, and where the team keeps its knowledge | [Information management and continuity](Information-Management-and-Continuity) |
| Understand how the Icarus, BOM and Production apps and their server work | [Operations overview](Operations-Overview) |
| Understand what happened during the move to Wix, and why | [History](#history-and-plans) |

## Pages by topic

**How it works**
[How it fits together](Architecture) · [Tools explained](Tools-Explained) · [Deploy and CI](Deploy-and-CI) ·
[Wix setup and maintenance](Wix-Setup-and-Maintenance) · [Apps Script backends](Apps-Script-Backends) · [E2E tests](E2E-Tests) ·
[Troubleshooting](Troubleshooting)

**Making changes**
[Cookbook: small changes](Cookbook-Small-Changes) · [Add an app](Add-an-App) · [App design rules](App-Design-Rules) ·
[UX rules](UX-Rules) · [Branding](Branding) · [SEO](SEO) · [Audiences](Audiences) · [Site Manager (plan and status)](Site-Manager-Plan)

**The operations apps (Icarus, BOM, Production)**
[Overview](Operations-Overview) · [Architecture](Operations-Architecture) · [Server (`/api/ops`)](Operations-Server) ·
[Setup](Operations-Setup) · [Icarus](Operations-Icarus) · [BOM](Operations-BOM) · [Production](Operations-Production) · [Calendar](Operations-Calendar) · [Attendance](Operations-Attendance)

**The team and its knowledge**
[Information management and continuity](Information-Management-and-Continuity) · [App design rules](App-Design-Rules)

### History and plans

These record the 2026 move to Wix hosting. They show what was decided and done at the time, not necessarily how things work now.
[Migration plan](History-Migration-Plan) · [Phase 0 setup](History-Phase-0) · [Wix CLI spike](History-Wix-CLI-Spike) ·
[Phase 2](History-Phase-2) · [Go-live checklist](History-Go-Live) · [Issue 69 status](History-Issue-69-Status) ·
[Archive of the 2026 site](History-Archive-of-the-2026-Site) · [Original redesign notes](History-Original-Redesign)

## First day checklist

1. Install **Node 22 or newer** (the repo's `.nvmrc` says 22; the Wix workflows use 24) and
   [pnpm](https://pnpm.io/installation). Check with `node -v` and `pnpm -v`.
2. Clone the repo, then in its folder run `pnpm install`.
3. Run `pnpm dev` and open <http://localhost:4321>. You are looking at the site on your own computer. Edit a file,
   save, and the page updates. (The `/api` server does not run here; apps show demo data with `?demo=...`.)
4. Before you open a pull request, run `pnpm check` (looks for mistakes), `pnpm -r --if-present test` (unit tests) and
   `pnpm build:static` (builds the whole site as plain HTML). CI runs the same things and a pull request cannot be merged
   unless they pass.
5. Open a pull request. A bot posts a **Wix preview link** on it so you can try your change on a real Wix build.

Every change goes through a **pull request** with one review. You never edit the live site directly. Merging into `main`
**releases** it to the live site by itself ([Deploy and CI](Deploy-and-CI#releasing-to-the-live-site)).

## Rules of thumb (the short version)

- **The repo is public.** Never commit API keys, passcodes or `.env` files. Secrets live in Wix Secrets Manager and the GitHub
  environment `wix` ([Deploy and CI](Deploy-and-CI#secrets)).
- **The server decides, not the browser.** Hiding a button is cosmetic. Real permission checks run in the `/api` endpoints and in
  the Wix collection permissions ([How it fits together](Architecture#where-security-really-lives)).
- **Apps never import the Wix SDK.** They call functions from `packages/data`. This is what lets us change the backend without
  rewriting every app.
- **Each thing lives in one place.** The list of apps is one file, the menu is one file, the robots are one file. If you
  find yourself editing the same fact in five places, check the [cookbook](Cookbook-Small-Changes) first.
- **Don't edit generated files.** `public/assets/` and `dist/` are rebuilt every time.
- **If a page and the code disagree, trust the code and fix the page.** Docs rot; pull requests that change behavior
  should change the matching wiki page too.

## Keeping this wiki true

The wiki is its own git repository (`Team-6220/team6220.org.wiki`), edited on GitHub (the **Wiki** tab) or by cloning it. When you
change how something works in the repo, update the page that mentions it in the same sitting, and say so in the pull request.
Page names are the file names (`Deploy-and-CI.md` is the page "Deploy and CI"). If you add a page, add it to this page and to the
sidebar (`_Sidebar.md`). Paths in these pages are relative to the repo root.
