# Web Deploy Workflow

This page covers the end-to-end release process for [proton-pulse-web](https://github.com/mdeguzis/proton-pulse-web) -- from local changes through staging review to production.

## Contents

- [Branch and issue workflow](#branch-and-issue-workflow)
- [Overview](#overview)
- [Before you start](#before-you-start)
- [Step 1: make changes and pre-push](#step-1-make-changes-and-pre-push)
- [Step 2: commit and push to staging](#step-2-commit-and-push-to-staging)
- [Step 3: deploy to staging site](#step-3-deploy-to-staging-site)
- [Step 4: review on staging](#step-4-review-on-staging)
- [Step 5: open a PR and merge to main](#step-5-open-a-pr-and-merge-to-main)
- [Step 6: promote to production](#step-6-promote-to-production)
- [Full pipeline deploy](#full-pipeline-deploy)
- [Staging deploy paths (pick the smallest one that fits)](#staging-deploy-paths-pick-the-smallest-one-that-fits)
- [CI workflows](#ci-workflows)
- [Skipping staging](#skipping-staging)
- [Emergency overrides](#emergency-overrides)

---

## Branch and issue workflow

Every change needs a GitHub issue. This is the paper trail and the anchor for staging/prod comments.

All in-progress code goes to the `staging` branch. Production (`main`) only receives code through a reviewed and approved PR.

### Features

1. Create a GitHub issue: `gh issue create --repo mdeguzis/proton-pulse-web --title "..." --label enhancement`
2. Create a feature branch off `staging`: `git checkout staging && git checkout -b feature/<short-name>`
3. Do all work on the feature branch. Reference the issue in commits: `feat: ... (closes #N)`
4. Merge the feature branch into `staging` when ready: `git checkout staging && git merge feature/<short-name> && git push origin staging`
5. Go through the staging review flow. Open a PR `staging` -> `main` once satisfied.
6. After the issue closes, delete the branch: `git push origin --delete feature/<short-name>`

### Bugs

1. Create a GitHub issue: `gh issue create --repo mdeguzis/proton-pulse-web --title "..." --label bug`
2. Commit the fix to the `staging` branch (or a `fix/<short-name>` branch merged into `staging`).
3. Reference the issue in the commit: `fix: ... (closes #N)`

Branch naming: `feature/<short-name>` for features, `fix/<short-name>` for standalone bug branches.

---

## Overview

All changes follow this path:

```
local changes -> pre-push checks -> push to staging -> staging deploy -> staging review -> PR staging->main -> production
```

Production (`main`) is never touched until staging has been reviewed and the PR has been approved. Branch protection on `main` requires 1 approved review and a passing `test` CI check before any merge can proceed.

### Hosting: Cloudflare Pages (as of #362)

The site was migrated off GitHub Pages onto Cloudflare Pages. Two projects:

| Environment | CF Pages project | Custom domain |
|---|---|---|
| Staging | `proton-pulse-web-staging` | `staging.proton-pulse.com` |
| Production | `proton-pulse-web` | `www.proton-pulse.com` |

Per-game data buckets (~187k files) live in the R2 bucket `proton-pulse-data`, served at `data.proton-pulse.com`. The Pages projects only host the shell + a few dozen small top-level JSON files.

Because the Pages host has no `data/` files, a request for `/data/...` there would fall through to the SPA shell and come back as HTML with a 200. `publish-cloudflare.sh` writes a `_redirects` rule, `/data/* $DATA_BASE/data/:splat 302`, so anything still using the old path lands on R2. Plugin builds up to v1.15.0 rely on it (decky-proton-pulse#131, #562). New code should go to `data.proton-pulse.com` directly (the web app uses `dataUrl()`).

`DATA_BASE` is set per environment: `https://data.proton-pulse.com` for prod and `https://staging-data.proton-pulse.com` for staging. It goes into both `data-config.json` and `_redirects`. Until [#590](https://github.com/mdeguzis/proton-pulse-web/issues/590), `publish-shell.yml` didn't set it, so every staging shell push pointed staging at the prod bucket. `publish-cloudflare.sh` now refuses to deploy a project paired with the other environment's data host.

Pages rejects any single file over 25 MiB. `coverage.html` crossed that once the PCGamingWiki catalog came back (26.2 MiB, [#592](https://github.com/mdeguzis/proton-pulse-web/issues/592)), so its rows moved out of the page. Finalize writes them to `coverage-rows.json`, `publish-cloudflare.sh` uploads that to `reports/coverage-rows.json` in the environment's bucket before the Pages deploy, and the page reads the data host from `data-config.json` and fetches the rows with a `?v=<hash>` that finalize bakes in. Shell-only deploys reuse the live page and the rows already in R2. The script also checks every file it ships to Pages against the 25 MiB limit before it touches R2. Before that check, a file that was too big got through the R2 sync and then failed at the wrangler step, which left new per-game data next to old top-level files.

### Workflow state in R2 (#396)

State that has to survive between workflow runs is moving off the gh-pages branch and into a `_state/` prefix in each environment's data bucket. `scripts/r2-state.sh get|put` is the only way in. `get` exits 3 when the object isn't there and 1 on any other failure, so a caller can't confuse "not there" with "couldn't read it". Objects are uploaded with `Cache-Control: no-store`, so a read through the public data host is never stale. Nothing in `_state/` is secret.

Moved so far: `cert-status.json`, `cert-history.json`, and the store catalog caches `gog-catalog-cache.json` and `epic-catalog-cache.json`. The weekly GOG and Epic workflows pull their cache with `scripts/catalog-state.sh`, fetch, and push it back. Push refuses a catalog with no entries, so a bad upstream day can't overwrite the good copy. A failed pull only means a full re-fetch, since a catalog can always be rebuilt. Finalize, on prod and staging, reads both over the public data host with `scripts/fetch-public-state.sh`, which needs no keys. It falls back to the gh-pages copy until the first weekly run has filled R2, then `seed-catalog-cache.sh` keeps whichever copy has the newer `_ts`. Retired instead of moved: `enrich-steam-types.yml`, which re-typed gh-pages' `search-index.json` through `appdetails` every 6 hours. Nothing live reads gh-pages, and the nightly GetItems sweep types every Steam game (#261), so its runs found nothing to do. `steam-type-cache.json` persists in the Actions probe cache like the other finalize caches. The nightly's `data/` base is `_state/data-snapshot.tar.zst` now (see Data-Pipeline.md), and the finalize cache seeds from gh-pages were dropped because the Actions probe cache already carried them. The probe chunk state (`_state/pipeline-state/`, see Data-Pipeline.md) moved too, per env, so staging pipeline runs no longer write prod's manifest. The pages-only, staging-preview and two backfill jobs, and `deploy-on-merge.yml` that dispatched pages-only on every merge, were retired rather than moved: they only ever deployed to gh-pages or the old staging repo. Still reading gh-pages: the one-time fallbacks for the data snapshot, the catalogs and the cert history, and the `deploy_target=ghpages` rollback path.

**Every push to `staging` or `main`** that touches a user-facing file (`*.html`, `css/**`, `js/**`, `gh-pages-manifest.txt`, `scripts/publish-cloudflare.sh`, `scripts/preserve-cert-monitor.sh`, or `.github/workflows/publish-shell.yml`) auto-triggers `publish-shell.yml`, which deploys the shell to the matching CF Pages project within ~1-2 minutes. No manual step required for typical UI changes.

The retired GitHub Pages deploy path (`gh-pages` branch + `pages-build-deployment`) is kept as a rollback option only; see [Rollback to GitHub Pages](#rollback-to-github-pages).

---

## Before you start

The web app lives at:

```
~/src/decky-proton-pulse-project/proton-pulse-web/
```

All deploy targets require `gh` (GitHub CLI) and a valid session. Confirm before starting:

```bash
gh auth status
```

Make sure you are on the `staging` branch before making changes:

```bash
git checkout staging
```

---

## Step 1: make changes and pre-push

After editing JS or CSS, run:

```bash
make pre-push
```

This runs three things in sequence:

1. **cache-bust** (`make build`) - recomputes `?v=` hashes on all JS/CSS imports based on file content. A changed file gets a new hash, and so does every JS module that imports it, directly or further up the chain (#595). Files with nothing changed below them keep theirs.
2. **Jest tests** (`make coverage`) - unit tests, manifest completeness check, and coverage gate.
3. **Smoke render** (`make smoke`) - headless render check that catches missing imports before they hit CI.

If any step fails, fix it before committing. Do not commit with a failing `make pre-push`.

### Adding a new JS or CSS file

Two extra steps are required when adding a new file:

1. Add it to `gh-pages-manifest.txt`. `publish-cloudflare.sh` only ships the shell files listed there. A missing entry means the import 404s silently on production.
2. Add it to every relevant deploy step in `.github/workflows/update-data.yml`.

The manifest test in Jest catches rule 1 automatically -- `npm test` will fail if a manifest JS file imports something not listed in the manifest.

---

## Step 2: commit and push to staging

```bash
git add <files>
git commit -m "feat: ..."
git push origin staging
```

Commit messages must follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `feat:`, `fix:`, `chore:`, `ci:`, `docs:`, etc.

On push, CI runs automatically:

- **CI** (`ci.yml`) - Jest tests with coverage, Supabase schema/RLS integration tests
- **Sync staging repo** (`sync-staging-main.yml`) - mirrors changes to `proton-pulse-web-staging` repo

Watch CI at: https://github.com/mdeguzis/proton-pulse-web/actions

---

## Step 3: deploy to staging site

**Nothing to run.** The push to `staging` in Step 2 auto-triggers `publish-shell.yml` for any user-facing file change. Within ~1-2 minutes the shell lands on `staging.proton-pulse.com`.

Check the run via the **Deployments** admin tab (`admin.html`) or:

```bash
gh run list --repo mdeguzis/proton-pulse-web --workflow="Publish Shell to Cloudflare Pages" --limit 3
```

Live staging: **https://staging.proton-pulse.com/**

If you need to force a re-deploy without a new commit (e.g. after fixing a CF secret out-of-band):

```bash
make cf-staging      # dispatches publish-shell.yml against staging
```

### Legacy targets

`make gh-staging` was REMOVED on 2026-08-14. It deployed to the retired `mdeguzis.github.io/proton-pulse-web-staging` repo, whose URL now 301-redirects, so the deploy had no visible effect. It survived as a rollback path and became a trap: the name reads like the obvious way to preview staging, so it got run while the reviewer sat waiting on `staging.proton-pulse.com`. Use `make cf-staging`. To roll back to GitHub Pages, dispatch the workflow directly, see [Rollback to GitHub Pages](#rollback-to-github-pages).

---

## Step 4: review on staging

Open the staging site and verify:

- The change you made works as expected
- No regressions on pages you did not touch (home, app, admin if relevant)
- No console errors in browser DevTools

Post the staging run URL and staging preview URL as a comment on the relevant GitHub issue.

**Do not make further commits or trigger another staging deploy until the user confirms the staging looks correct.** One staging deploy per iteration.

---

## Step 5: open a PR and merge to main

**This step must always be performed by a human.** Never merge the PR yourself.

Once staging is confirmed good, open a PR from `staging` to `main`:

```bash
gh pr create --base main --head staging --repo mdeguzis/proton-pulse-web --title "..." --body "..."
```

Branch protection on `main` requires:
- At least 1 approved review
- Passing `test` CI status check

The user reviews the PR, approves it, and merges it. Only after the merge does production get updated.

---

## Step 6: promote to production

**Nothing to run.** The merge into `main` from Step 5 is itself a push that auto-triggers `publish-shell.yml` against main. The shell lands on `www.proton-pulse.com` within ~1-2 minutes.

Check the run via the admin **Deployments** tab or:

```bash
gh run list --repo mdeguzis/proton-pulse-web --workflow="Publish Shell to Cloudflare Pages" --limit 3
```

Live site: **https://www.proton-pulse.com/**

Confirm on the about page that the SHA matches `main`'s tip. Post the run URL as a follow-up comment on the issue and close it.

### When the batch changed pipeline data shapes

The auto shell deploy only ships code. If the promoted batch changed what the pipeline EMITS (search-index keying, new top-level JSON files, new stub dirs -- e.g. the #406 pw_ id migration or a new data source like #410), prod's data is stale until a pipeline run regenerates it, and PCGW/new-source pages sit in a half-state (new frontend, old data). Immediately after the merge:

```bash
make gh-finalize-only   # data-shape change only, probe cache is fine (~30 min)
make gh-run             # or: full pipeline when probe data must refresh too
```

Watch with `make gh-run-watch`. Expect a large one-time R2 delta upload when the change added many files (the #406 rollout added ~56k), then the #392 delta sync returns to seconds-scale.

### Version guard

`scripts/publish-cloudflare.sh` fetches the live `version.json` before deploying and compares COMMIT times on both sides: the live site's `commit_time` field (committer date of the deployed commit, UTC) against our commit's ISO (normalized via `date -d -u`). If our commit is OLDER than the one already live, the deploy is SKIPPED with `exit 0`. This catches the pipeline-with-stale-checkout race where a long finalize run finishes after a fresh shell push and would otherwise overwrite it.

Why commit-vs-commit and not commit-vs-`deployed_at`: a slow pipeline that deploys commit X hours after it landed writes `deployed_at` far past X's commit time, so a NEWER commit Y pushed mid-run lost the old comparison and was refused as "older" (this blocked the #361 confidence fix from reaching staging). `deployed_at` remains in `version.json` for display and as a one-time fallback for deploys that predate `commit_time`.

### Shell deploys preserve the LIVE target's data

On a shell-only push, `publish-shell.yml` has no fresh pipeline output for the top-level data files (`search-index.json`, `nonsteam-images.json`, ...). It re-downloads whatever the LIVE TARGET site currently serves (staging.proton-pulse.com for staging pushes, www for main) and redeploys those files unchanged, sniffing out CF Pages' 200-HTML fallback for missing paths.

It must be the live target, never the `gh-pages` branch: gh-pages holds PROD's last pipeline output, and pulling it during a STAGING shell push silently regressed staging's data to prod state on every push (wiped 4,524 `pgwiki:` search-index rows). Env-specific data stays env-specific. Full decoupling of data flows from gh-pages is tracked in #396.

### Manual force

If you need to dispatch prod manually (e.g. after fixing a CF secret and no new commit is available):

```bash
make cf-prod        # dispatches publish-shell.yml against main
```

### Legacy target

`make gh-pages-only` was REMOVED on 2026-08-14 for the same reason as `gh-staging`. It deployed to the `gh-pages` branch, which GitHub Pages still builds, but DNS for `www.proton-pulse.com` points at CF Pages so that deploy was only reachable at `mdeguzis.github.io/proton-pulse-web/`. Prod shell deploys are automatic on push to `main` via publish-shell.yml; `make cf-prod` forces a re-deploy. To roll back to GitHub Pages, dispatch the workflow directly, see [Rollback to GitHub Pages](#rollback-to-github-pages).

---

## Full pipeline deploy

Use this when game data also needs refreshing (new pipeline features, data format changes, or a scheduled full refresh):

```bash
make gh-run
```

This runs the full data pipeline (Steam catalog fetch, ProtonDB probe, finalize, search index) and then deploys to production. It also requires the staging site to be in sync with `origin/staging`.

---

## Staging deploy paths (pick the smallest one that fits)

Staging has three deploy targets. Pick the smallest one that actually exercises the change so verification stays fast.

```mermaid
flowchart TD
    A[Change on staging] --> B{Touches JS / CSS / HTML only?}
    B -- yes --> C[make cf-staging<br/>~2 min<br/>shell only, staging reads prod data]
    B -- no --> D{Touches finalize.py or<br/>search-index / recent-reports /<br/>stats / most_played shape only?}
    D -- yes --> E[make gh-staging-finalize<br/>~5 min<br/>skip probe + build,<br/>restore prod chunk state,<br/>rerun finalize + stats,<br/>push to staging repo]
    D -- no --> F[make gh-staging-pipeline<br/>~30 min<br/>full pipeline against staging,<br/>push to staging repo]
    C --> G[Verify at staging URL]
    E --> G
    F --> G
    G --> H{Looks right?}
    H -- yes --> I[Open PR staging to main]
    H -- no --> A
```

Rules for picking:

- If the change is UI-only, `gh-staging` is enough. Staging falls back to prod data through `fetchDataWithProdFallback`, so cards render exactly as they will on prod.
- If the change adds or renames a field in a pipeline JSON output (search-index column, recent-reports field, stats bucket), `gh-staging-finalize` regenerates the affected files against prod chunk state. This is the right target for schema-only shape changes.
- Reach for `gh-staging-pipeline` only when the change needs fresh probe data (new backfill logic, changed probe cadence, a new signal source).

The `staging_with_finalize` mode reuses prod's sharded chunk state in R2 (`_state/pipeline-state/`, see [Data-Pipeline](Data-Pipeline)). No probing happens on this path, which is why it lands in about the wall time of a normal finalize step.

---

## CI workflows

| Workflow | Trigger | What it does |
|---|---|---|
| CI (`ci.yml`) | push to main/staging, daily | Jest + coverage, Supabase schema/RLS tests |
| **Publish Shell to Cloudflare Pages (`publish-shell.yml`)** | **push to main/staging (path-filtered), manual dispatch** | **Fast shell-only CF Pages deploy (~1-2 min). Handles the day-to-day "my push is now live" path.** |
| Update ProtonDB Data (`update-data.yml`) | manual dispatch, cron, staging/prod deploy targets | Full data pipeline. Deploys to CF Pages by default (`deploy_target=cloudflare`) via `publish-cloudflare.sh`. `ghpages` option kept as rollback. |
| Deploy Cloudflare Workers (`deploy-worker.yml`) | push to workers/**, manual dispatch | Wrangler deploy of the pp-edge-status worker |
| Deploy Cloudflare Functions (`deploy-functions.yml`) | push to supabase/functions/**, manual dispatch | Deploys Supabase edge functions |
| Cert Monitor (`cert-monitor.yml`) | every 6 hours | Reads the served TLS cert, writes cert-status.json + cert-history.json to `_state/` in the prod R2 bucket (#396); `publish-cloudflare.sh` copies them into every CF Pages deploy |
| Content Moderation (`content-moderation.yml`) | scheduled | Scans submitted reports for banned phrases |
| Sync staging repo (`sync-staging-main.yml`) | push to main/staging, daily | Mirrors branch to the retired staging repo (kept as rollback) |
| pages-build-deployment | automatic on gh-pages push | GitHub Pages build for the retired live site (rollback only) |

`publish-shell.yml` and the finalize job in `update-data.yml` share a concurrency group `cf-pages-<project>` with `cancel-in-progress: false`. Deploys to the same CF Pages project queue behind each other rather than racing.

Badges for all workflows are in the README.

### Supabase schema tests

`tests/supabaseSchema.test.js` runs against the live Supabase Management API using `SUPABASE_URL` and `SUPABASE_TOKEN` secrets. Tests use `describeIfCreds` and skip automatically when credentials are absent (forked PRs). The tests include 2-attempt retry logic with 3s backoff for transient Supabase 5xx responses.

---

## Skipping staging

Staging review may be skipped only for:

- Typo-only README or docs changes
- CI/workflow-only changes with no site impact
- Hotfixes the user has already verified on the live site

For everything else, go through staging.

---

## Deploy speed expectations

Wall clock for Build Site Data by scenario. If a run is 2x past the "typical" band, it's almost certainly stuck (usually the `aws s3 sync` process not responding) -- go straight to "Run stuck in `in_progress` after cancel" below. Historical baseline pulled from production Actions runs 2026-07-20 through 2026-07-23.

| Scenario | Typical | Yellow flag | Red flag / stuck |
|---|---|---|---|
| Daily schedule (small delta) | 20-40 min | 60 min | 90 min |
| `staging_with_finalize` (search-index only) | 25-45 min | 75 min | 100 min |
| `staging_with_finalize` (search-index + big data delta) | 45-70 min | 90 min | 120 min |
| Full `staging_with_pipeline` (probe + build) | 60-90 min | 120 min | 150 min |
| Fresh bucket seed / after R2 key rotation | 90-150 min | 180 min | 210 min |

### Per-step breakdown for a healthy delta run

| Step | Typical | Notes |
|---|---|---|
| Checkout + setup + uv install | 2-3 min | | 
| Checkout gh-pages for chunk state | 3-6 min | Fetches ~187k files; slow but bounded |
| Finalize (Indexes + Coverage) | 8-15 min | Enrichers (PGWiki, anti-cheat, etc.) + writes search-index.json |
| Approve pending reports | 1-2 min | Supabase writes |
| Copy catalog caches | < 1 min | |
| Deploy to Cloudflare (R2 + Pages) | 15-45 min | R2 sync is the variable -- delta size drives it |
| Deploy pipeline output to staging repo | 5-10 min | git push to `proton-pulse-web-staging` gh-pages branch |

### Red flags to watch for

- No new `synced N objects (~M% of ...)` progress line for > 10 min mid-sync -- `aws s3 sync` stalled.
- A step showing `in_progress` for > 2x the typical duration for that scenario -- assume stuck.
- Any `AccessDenied`, `SignatureDoesNotMatch`, `Authentication error 10000`, or `Invalid access token 9109` in the log -- credential problem, not slowness; see failure diagnostics below.
- Consecutive R2 sync passes all completing in ~5 sec each with 0 objects -- likely permission failure that the retry loop cannot fix.

### When to just wait

- Fresh bucket seed OR after R2 key rotation: expect 90-150 min end-to-end. `aws s3 sync` is doing real work uploading the full baseline.
- Full `staging_with_pipeline` on a large ProtonDB delta: 60-90 min is normal.

### When to cancel + redispatch

- Any scenario past its red flag band.
- Any step stuck 20+ min with no new log output (usually `aws s3 sync`).
- Cancel via `gh api -X POST repos/mdeguzis/proton-pulse-web/actions/runs/<id>/force-cancel` (the CLI's `gh run cancel` sometimes will not release the runner when the aws process is unresponsive; the API `force-cancel` endpoint goes deeper). Then redispatch with `make gh-staging-finalize`. A partial R2 sync from the cancelled run persists, so the redispatch delta is smaller.

## Deploy failure diagnostics

Common causes of a failed staging or prod deploy, and what to check first.

### `Authentication error 10000` + `Invalid access token 9109` on Pages deploy

Wrangler probes `/accounts` before every Pages deploy. Fails when `CLOUDFLARE_API_TOKEN` is missing **Account Settings Read**. Add that permission to the token in the Cloudflare dashboard (My Profile -> API Tokens -> Edit -> Add policy). The R2 credentials (`R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY`) are a **completely separate secret** -- rotating those does not affect `CLOUDFLARE_API_TOKEN` and vice versa.

### `preflight failed; not deploying, R2 and Pages are unchanged`

A file headed for Pages is over 25 MiB, or `coverage.html` is in the output without `coverage-rows.json`. The log line above it names the file. Nothing was uploaded, so fix the generator and redispatch. Anything that big belongs in R2, the way the coverage rows are (#592).

### `SignatureDoesNotMatch` on R2 sync

`R2_ACCESS_KEY_ID` or `R2_SECRET_ACCESS_KEY` is stale. Rotate via Cloudflare -> R2 -> Manage R2 API Tokens, then update **both** secrets in GitHub Actions.

### `ServiceUnavailable ... Reduce your concurrent request rate`

R2 per-object rate limit. `scripts/publish-cloudflare.sh` runs with `AWS_MAX_ATTEMPTS=6 AWS_RETRY_MODE=adaptive` + `max_concurrent_requests=4` (issue #379) so this should not recur under normal load. First-sync after a key rotation is the worst case (~187k object baseline). Redispatching finalize is safe -- failed objects retry on the next sync.

### Run stuck in `in_progress` after cancel

If `gh run cancel <id>` leaves the workflow `in_progress` for over 30 min, the runner-side `aws s3 sync` isn't responding to signals. Force-cancel via the GitHub UI: Actions -> the run -> three-dot menu (top-right) -> **Cancel workflow**. That releases the concurrency lock so a redispatched run can start. `gh` has no CLI equivalent.

### Backup workflow shows "skipped" repeatedly

Not a failure. `.github/workflows/backup.yml` runs on `workflow_run: completed` for Build Site Data, then guards the job with `if: github.event.workflow_run.conclusion == 'success'`. When a Build Site Data run fails or is cancelled, the follow-up Backup fires but skips the job. The last successful Backup is a safe recovery point until the next Build Site Data succeeds.

## Emergency overrides

If you need to re-deploy the production shell by hand (e.g. a hotfix that was already verified live):

```bash
make cf-prod
```

The old `pages_only` dispatch this section used to show was retired in #396; it republished to gh-pages, which nothing serves.

Use this sparingly. It bypasses the staging SHA check entirely.

---

## Rollback to GitHub Pages

The GitHub Pages deploy path is preserved as a rollback if Cloudflare Pages goes down or a CF-side regression forces us to revert. Steps:

1. **Dispatch the pipeline with `deploy_target=ghpages`** via workflow_dispatch (Actions -> Update ProtonDB Data -> Run workflow). This deploys shell + data to the `gh-pages` branch of the main repo.
2. **Repoint DNS at Cloudflare** so `www.proton-pulse.com` -> the GitHub Pages IPs (`185.199.108-111.153`) instead of the CF Pages worker route.
3. **Set Cloudflare SSL/TLS mode back to Full (non-strict).** Full (Strict) will 526 against GitHub Pages' Let's Encrypt cert because Cloudflare cannot validate it while proxied.
4. If the GH Pages cert has expired during the CF-only window, follow the retired `GitHub-Pages-Cert-Renewal` walkthrough (kept in the wiki for exactly this scenario).

Reverse the steps to return to CF Pages. Keep the rollback window short -- staying on GH Pages long-term reintroduces the origin-cert saga that motivated the migration.
