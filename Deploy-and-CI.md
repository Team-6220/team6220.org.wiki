# Deploy and CI

How a change travels from your keyboard to the website, what the automatic checks do, how to release, and where
secrets belong. Plain-language explanations of GitHub Actions and the Wix CLI are in [Tools Explained](Tools-Explained).

## The flow today (Wix hosting)

```mermaid
flowchart LR
  A["You: branch + edit"] --> B["Open a pull request"]
  B --> C["ci.yml + e2e.yml run<br/>(required job: ci)"]
  B --> P["wix-preview.yml builds a<br/>hidden preview link, posts it on the PR"]
  C -- "green + 1 review" --> D["Merge to main"]
  D --> R["wix-release.yml runs<br/>by itself"]
  R --> L["Live at www.team6220.org"]
```

1. Create a branch, make your change, push it.
2. Open a **pull request** into `main`. The template (`.github/pull_request_template.md`) reminds you what to check.
3. **`ci`** runs automatically and must pass before the merge button works. **`e2e`** (browser tests) and **Wix
   preview** run too.
4. Open the **Wix preview** link the bot posts on the PR to try your change on a real Wix build, signed in if you want.
   Previews only last about **3 days** (their server code stops working); push again, or re-run the "Wix preview"
   workflow, to get a fresh link.
5. A reviewer approves (GitHub routes PRs to `@Team-6220/webmasters` through `.github/CODEOWNERS`) and you merge.
6. **Merging publishes the site.** The Wix release workflow starts by itself and the change is live a few minutes later
   (next section).

## Releasing to the live site

**Every merge to `main` releases the site** (since 2026-11-22; before that a Web Admin ran it by hand). The pull request
has already passed `ci` and a review, so nothing else is needed:

1. The merge starts **Actions → Wix release**. It checks out `main`, installs everything, runs `wix build`, then
   `wix release`, with the merged commit's first line as the comment in Wix's release list. It ends with "Site published
   on team6220.org", a few minutes after the merge. It refuses to run on any branch other than `main`, so a preview
   branch can never go live by mistake. Two merges close together release one after the other, never at the same time.
2. Releasing also clears the site's cache, so visitors get the new version.
3. **To release again without a change** (the cache looks stale, or a release failed for a reason outside the code), open
   **Actions → Wix release → Run workflow**, keep the branch on `main`, type a short comment, and run it.

**If a release breaks the site:** in Wix → **Headless Settings** use **Switch Back** to restore the previous site, then fix
the problem on a pull request. (Switch Back was the undo for the whole migration; it is still the quickest way back.)

The two Wix workflows read **`wix.config.json`** to know which Wix app and site to release to. It was rewritten by
`wix finalize-migration` on 2026-11-21; do not hand-edit it.

## The workflows (`.github/workflows/`)

### `ci.yml` (name: CI, required job: `ci`)

Runs on every pull request. In order:

1. Check out the code, install **pnpm**, install **Node** from `.nvmrc` (22), with a pnpm cache.
2. `pnpm install --frozen-lockfile`: fails if `package.json` and `pnpm-lock.yaml` disagree.
3. `npm ci` inside `apps/goldsim` (GoldSim has its own lockfile).
4. `pnpm content:check`: validates `sites/main/content/*.json` against their schemas (see [Cookbook](Cookbook-Small-Changes)).
5. `pnpm check`: type-check (Astro's checker). Must report 0 errors.
6. `pnpm -r --if-present test`: run every package that has a `test` script.
7. `pnpm build:static`: build the whole site as plain HTML (the "static" flavor, no Wix secrets needed), including GoldSim
   and WingIt.

Reproduce it before pushing: `pnpm install && pnpm content:check && pnpm check && pnpm -r --if-present test && pnpm build:static`.
A concurrency rule cancels an older run when you push again.

### `e2e.yml` (name: E2E)

Browser smoke tests of the **built** site (Playwright, Chromium; see [E2E Tests](E2E-Tests)). It builds the static site and a
second copy with made-up inventory data, checks the old-address redirect map, then runs the tests. On failure it uploads
the report as an artifact. It is not a required check, but treat a red E2E as a real problem.

### `wix-preview.yml` (Wix preview)

On every pull request from this repo (not from forks, which have no secrets), it logs in to Wix, runs `wix build` and
`wix preview`, and comments the hidden preview link on the PR (updating the same comment on each push). If the Wix
secrets are missing it skips quietly.

### `wix-release.yml` (Wix release)

Runs on every push to `main` (every merge), and can be run by hand (`workflow_dispatch`) to release again. Only from
`main`. See [Releasing to the live site](#releasing-to-the-live-site).
Both Wix workflows use Node 24 (the Wix CLI needs 24.22.1 or newer) and the GitHub **environment** named `wix`.

### `goldsim.yml` (GoldSim checks)

GoldSim's own lint, typecheck and tests (`npm run check` in `apps/goldsim`, about 8 minutes). It runs only when files under
`apps/goldsim/` change, and it is **not required** to merge. The workflows inside `apps/goldsim/.github/` came with the
import and do **not** run (GitHub only reads the root `.github/`).

### Dependabot

`.github/dependabot.yml` opens pull requests weekly for npm packages (Astro packages grouped, `@wix/*` grouped; at most
5 open) and for GitHub Actions. Review them like any PR; `ci` tells you whether the update breaks the build. Be careful
with `astro`, `@astrojs/react`, `react` and `typescript` bumps: the combinations are pinned for reasons listed in
[Troubleshooting](Troubleshooting#version-pins).

## Branch protection and who can merge

Set in GitHub (not in code): a ruleset on `main` that requires a pull request, **1 approval**, review from Code Owners,
the **`ci`** status check, and blocks force-pushes and deletions. Repo admins can merge with the **bypass** option, which was
used during the migration so a webmaster did not have to approve every docs-only change. Use it sparingly. The org owners
and the `webmasters` team are listed in [History: Phase 0](History-Phase-0). If merging behaves differently than described,
check **Settings → Rules → Rulesets**.

**Merging pull requests that add or move whole imported folders** (GoldSim, WingIt): use **Create a merge commit**, not
squash or rebase, or their history is lost.

## Preview your change before you push

```sh
pnpm dev                          # live-reloading dev server at http://localhost:4321 (GoldSim and WingIt are not served here)
pnpm build:static && pnpm preview # the static flavor served from dist/ (no Wix parts, no /api)
```

`pnpm dev` and the static build have no `/api` server, so the apps run on demo data there (`?demo=...`). To try the real
server side, use a Wix preview link on a pull request.

## Secrets

**This repo is public. Assume anyone can read every file, every commit, and every byte shipped to a browser.**

| Safe to commit | Never commit or ship to a browser |
| --- | --- |
| The Wix headless **client ID** (`packages/data/src/config.ts`) | Wix **API keys** and the client secret in `.env.local` |
| Apps Script web-app `/exec` URLs | The Nexus and The Blue Alliance keys |
| `PUBLIC_*` build settings (like `PUBLIC_ATTENDANCE_API_URL`, `PUBLIC_MEDIA_BASE`) | Passwords, passcodes, recovery codes |
| Made-up test data | Real inventory exports (`.gitignore` blocks CSVs under `apps/inventory/` except test fixtures) and student data |

Where each kind of secret goes:

| Secret | Home |
| --- | --- |
| Your own API key for a one-off script | Your shell for that run only, then revoke it ([Wix Setup and Maintenance](Wix-Setup-and-Maintenance#api-keys)) |
| Local settings | `.env` / `.env.local` files. They are git-ignored (`.env`, `.env.*`, except `.env.example`). `wix finalize-migration` and `wix env pull` write `.env.local` |
| CI secrets | GitHub: the environment **`wix`** (repo Settings → Environments): `WIX_API_KEY`, `WIX_CLIENT_ID`, `WIX_CLIENT_INSTANCE_ID`, `WIX_CLIENT_PUBLIC_KEY`, `WIX_CLIENT_SECRET` |
| Server-side keys | **Wix Secrets Manager** (Wix dashboard → Developer Tools → Secrets Manager), read by `/api` code only when an action needs it. Names are listed in [Operations Server](Operations-Server#setup) |
| Apps Script settings | Script Properties of that project |

`.env.example` shows which variables exist. Anything beginning with `PUBLIC_` is baked into the page and visible to
everyone: that is intentional and only for non-secret values.

If you commit a secret by accident: **revoke/rotate it first** (a key in git history is burned), then tell a webmaster.
Secret scanning and push protection are in GitHub **Settings → Code security**.

## Build variables

A `PUBLIC_*` variable is read at build time. To set one for the live site, add `env:` to the build steps of
`wix-release.yml` (and `wix-preview.yml` so previews match). Locally put it in `.env` or prefix the command
(`PUBLIC_INVENTORY_BACKEND=mock pnpm build:static`).

| Variable | Effect | Default |
| --- | --- | --- |
| `PUBLIC_MEDIA_BASE` | Base URL for the public site's photos (`sites/main/lib/media.ts`) | `/assets/main` |
| `PUBLIC_INVENTORY_BACKEND` | `wix` or `mock` for the Inventory data | `wix` for the Wix build, `mock` for `pnpm dev` and tests |
| `PUBLIC_ATTENDANCE_API_URL` | Overrides the attendance API URL | `ATTENDANCE_API_URL_DEFAULT` in `packages/data/src/config.ts` |
| `PUBLIC_WIX_BUILD` | Set automatically to `on` for the Wix build; tells browser code that `/api` exists | set by `astro.config.mjs` |

## Two builds of the same site

| | Wix build (`pnpm build`, `wix build`) | Static build (`pnpm build:static`) |
| --- | --- | --- |
| Used by | The live site and Wix previews | CI, the E2E tests, the redirect check |
| Astro output | `server` (pages render per request) plus the Wix integration | `static` (plain HTML in `dist/`) |
| Has `/api`? | Yes | No (apps run on demo data) |
| Needs Wix secrets? | Yes (`wix env pull` values) | No |

Mark pages that need no server code with `export const prerender = true`.
Remember `NODE_USE_ENV_PROXY=1` if you run the Wix CLI behind a proxy ([Troubleshooting](Troubleshooting#uploads-fail-with-fetch-failed)).

---
_Moved from `docs/DEPLOY-AND-CI.md` in the repo on 2026-11-21 and rewritten for the live Wix site. This wiki page is now the source of truth._
