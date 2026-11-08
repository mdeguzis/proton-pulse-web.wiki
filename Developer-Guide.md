# Developer Guide

How to build, test, and deploy the proton-pulse-web site locally and via GitHub Actions.

## Prerequisites

- Node.js + pnpm (`npm install -g pnpm`)
- `gh` CLI authenticated (`gh auth login`)
- `shellcheck` for shell linting (`pkg install shellcheck` on Termux, `apt install shellcheck` on Debian/Ubuntu)
- Python + `uv` for the data pipeline scripts

## Local setup

```bash
git clone git@github.com:mdeguzis/proton-pulse-web.git
cd proton-pulse-web
make install      # install node deps (vite + jest) via pnpm
make setup        # bootstrap Python deps via uv
```

Pull runtime data files needed for local rendering:

```bash
make sync-runtime   # copies scoring-info.json and form-schema.json from the plugin repo (or GitHub)
```

## Local dev server

```bash
make serve
```

Opens a Vite dev server at `http://localhost:5173` with CSS hot-module reload. Every `.html` in the repo root is served as its own route.

## Pre-push gate

Run this before every commit that touches JS or CSS:

```bash
make pre-push
```

This runs in order:
1. `make build` -- updates `?v=HASH` cache-bust query strings on all JS imports and HTML asset refs
2. `make test-js` -- Jest unit tests + manifest completeness check
3. `make smoke` -- headless Firefox render-path smoke test against a local staged copy

Individual targets are available if you only need one step:

```bash
make build      # cache-bust only
make test-js    # Jest only
make smoke      # smoke only
make smoke-live # same smoke harness pointed at https://www.proton-pulse.com
```

## Adding a new JS or CSS file

Two extra steps are required or the file will 404 on the live site:

1. Add the path to `gh-pages-manifest.txt` (the deploy job only copies listed files).
2. Add it to every relevant deploy step in `.github/workflows/update-data.yml`.

The manifest test (`tests/manifest.test.js`) enforces rule 1 automatically -- `make test-js` will fail if a manifest JS file imports something not listed.

---

## Deployment lifecycle

### Overview

```
local changes
    |
make pre-push        (cache-bust + Jest + Python tests + smoke)
    |
git commit + push to staging
    |
publish-shell.yml deploys the shell to https://staging.proton-pulse.com
    |
PR staging into main, reviewed and merged
    |
publish-shell.yml deploys the shell to https://www.proton-pulse.com
```

Every push to `staging` or `main` that touches a user-facing file runs `publish-shell.yml` on its own. `make cf-staging` and `make cf-prod` re-dispatch it by hand. See [Web-Deploy-Workflow](Web-Deploy-Workflow) for the details.

### Full pipeline + deploy

For changes that need fresh game data (new pipeline features, data format changes):

```bash
make gh-run
```

Runs the full 3-stage pipeline (build, probe-chunks, finalize), then syncs data to R2 and deploys to Cloudflare Pages. `make gh-staging-pipeline` and `make gh-staging-finalize` do the same against staging, and `make gh-resume` / `make gh-finalize-only` are the rescue paths (see [Data-Pipeline](Data-Pipeline)).

### Watch active runs

```bash
make gh-run-watch                              # watch all workflows
make gh-run-watch WATCH_ALL_WORKFLOWS=false    # watch update-data.yml only
make gh-run-watch WATCH_INTERVAL=5             # refresh every 5s (default: 10s)
```

Polls until all active runs finish, then exits.

---

## Triggering workflows manually via GitHub UI

Go to: `https://github.com/mdeguzis/proton-pulse-web/actions/workflows/update-data.yml`

Click **Run workflow**. Leave every input at its default to run the full daily pipeline. The other modes are `staging_with_pipeline`, `staging_with_finalize`, `resume` and `finalize_only`, listed in [Data-Pipeline](Data-Pipeline).

The `pages_only`, `staging_only`, `backfill_app_ids` and `coverage_backfill_*` inputs were retired in #396. They deployed to gh-pages or the old staging repo, which nothing reads since the Cloudflare move. To pull in a game the dump is missing, add its id to `config/live_backfill_app_ids.json`; the nightly's backfill step picks it up.

---

## Makefile target reference

| Target | Description |
|---|---|
| `make build` | Update `?v=HASH` cache-bust strings in HTML and JS imports |
| `make test-js` | Run Jest unit tests and manifest completeness check |
| `make pre-push` | Full pre-push gate: build + coverage + test-py + smoke |
| `make smoke` | Render-path smoke test against a local staged copy |
| `make smoke-live` | Same smoke harness pointed at the production URL |
| `make serve` | Vite dev server with CSS HMR at http://localhost:5173 |
| `make install` | Install node deps via pnpm |
| `make setup` | Bootstrap Python deps and install pg_dump |
| `make test` | Run linting + Python test suite |
| `make lint` | Run pyright + pylint + shellcheck |
| `make test-py` | Run Python test suite via uv |
| `make cf-staging` | Re-dispatch the shell deploy to staging.proton-pulse.com |
| `make cf-prod` | Re-dispatch the shell deploy to www.proton-pulse.com |
| `make gh-run` | Trigger full data pipeline + production deploy |
| `make gh-staging-pipeline` | Full pipeline, deployed to staging |
| `make gh-staging-finalize` | Finalize only against prod chunk state, deployed to staging |
| `make gh-resume` | Re-run only the chunks the last run did not finish |
| `make gh-finalize-only` | Re-run finalize against the current chunk state |
| `make gh-run-watch` | Poll active workflow runs until they finish |
| `make gh-check` | Verify gh CLI is installed and authenticated |
| `make backup-supabase` | Dump Supabase DB via pg_dump |
| `make fetch-steam-catalog` | Fetch and cache Steam app IDs |

---

## Secrets and environment

Every secret this project reads -- Supabase edge-function secrets, GitHub Actions secrets, Discord webhooks -- is enumerated on the [[Secrets-and-Environment]] page. Consult it before adding a new secret so we can reuse existing names, and consult it during rotation so no location is missed.

---

## Reverting the ProtonDB decouple (#474)

The site treats only `source == "pulse"` rows as real. ProtonDB archive rows still ingest but never surface. If we ever decide to fold them back in, the whole change is four small filters, all marked with `Decoupled from ProtonDB (#474)`:

```bash
grep -rn "Decoupled from ProtonDB" scripts/pipeline/ js/
```

That finds every filter site. See the [[Data-Pipeline#protondb-decouple-474]] section for the exact code to remove at each location, plus the "no migration needed" note (archive rows are already on disk).

Follow-up issue tracks the revert path so it stays visible: search open issues for "revert" + "ProtonDB" in `mdeguzis/proton-pulse-web`.
