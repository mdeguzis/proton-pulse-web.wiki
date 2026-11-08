# Data Pipeline

CI/CD architecture for the [proton-pulse-data](https://github.com/mdeguzis/proton-pulse-data) GitHub Pages mirror. This pipeline runs daily via GitHub Actions and produces the per-game report files the plugin consumes.

## Pipeline Stages

The `update-data.yml` workflow has three main stages:

```
Stage 1: build          Stage 2: probe-chunks        Stage 3: finalize
-----------------       ---------------------        ------------------
Process official     -> Probe ProtonDB summaries  -> Backfill probe
  ProtonDB dump           in parallel chunks           discoveries
Manifest backfill       (resumable, cache-backed)    Merge Pulse Reports
Compute probe plan                                   Build indexes
                                                     Coverage report
                                                     Deploy to gh-pages
```

### Dispatch modes

The same three jobs run in different subsets depending on which mode fired the dispatch. This is what lets `staging_with_finalize` do a schema-shape verification in ~5 min instead of ~30.

```mermaid
flowchart LR
    subgraph B[Stage 1: build]
        B1[dump processing +<br/>backfill + chunk plan]
    end
    subgraph P[Stage 2: probe-chunks]
        P1[ProtonDB probe<br/>parallel chunks<br/>persist to gh-pages]
    end
    subgraph F[Stage 3: finalize]
        F1[restore chunk state<br/>from gh-pages] --> F2[probe backfill]
        F2 --> F3[finalize.py<br/>build indexes]
        F3 --> F4[stats + hardware]
        F4 --> F5{deploy target}
        F5 -- default --> F6[push to origin/gh-pages<br/>prod]
        F5 -- staging_with_pipeline<br/>or staging_with_finalize --> F7[push to staging repo<br/>gh-pages]
    end
    Full[gh-run<br/>full pipeline] --> B --> P --> F
    Resume[gh-resume<br/>rescue partial] --> B
    Finalize[gh-finalize-only] --> F
    StagingShell[gh-staging<br/>shell only] -.-> Shell[staging-preview job<br/>no data write]
    StagingFull[gh-staging-pipeline] --> B
    StagingFast[gh-staging-finalize] --> F
    style Full fill:#1e3a5f,color:#fff
    style StagingFast fill:#0f5132,color:#fff
    style StagingFull fill:#664d03,color:#fff
    style Resume fill:#155e75,color:#fff
    style Finalize fill:#155e75,color:#fff
    style StagingShell fill:#495057,color:#fff
```

The finalize job branches on the deploy target: prod runs by default, the staging repo receives the push when either `staging_with_pipeline` or `staging_with_finalize` is on. This is a hard mutual exclusion in the workflow gates, tested by `tests/test_staging_workflow_gates.py`. Missing either check is the exact bug that once force-pushed prod's frontend over a staging preview.

### Stage 1 -- `build`

1. **Process Official Reports** -- Parses the [bdefore/protondb-data](https://github.com/bdefore/protondb-data) monthly dump into `data/{appId}/{year}.json` year-bucket files.
2. **Manifest Backfill** -- Apps listed in `config/live_backfill_app_ids.json` that are missing from the dump are fetched from ProtonDB's live detailed report endpoint.
3. **Build Probe Chunk Plan** -- Computes which Steam app IDs still need a ProtonDB summary probe, splits them into chunks for parallel execution, and outputs the chunk matrix.

Outputs: `probe-input` artifact (data files + `pipeline-state.json`) and the chunk matrix for Stage 2.

### Stage 2 -- `probe-chunks`

Runs the ProtonDB summary probe in sequential chunks (`max-parallel: 1`). Each chunk:

- Restores the pipeline cache (`.cache/protondb-summary-probe-cache.json`)
- **Idempotent skip check** (`scripts/probe-idempotent-check.sh`, #171 Phase 4) -- hashes the current cache file and compares against this chunk's stored `input_sha` in the manifest. Match = state hasn't drifted since the chunk last completed in this plan, so probe would find nothing new. No cache, no manifest or an unreadable manifest all mean the probe runs. Emits `skip=true` and the probe step gates itself off. Warm reruns become near-instant.
- Probes a slice of app IDs against ProtonDB's summary API (skipped if idempotent check fired)
- Saves the updated cache under a fresh cache key
- **Persists a durable snapshot** (`scripts/persist-chunk-state.sh`) to `_state/pipeline-state/chunks/chunk-NN.json.gz` in the env's R2 bucket, then adds a `manifest.json` entry (status, `app_count`, `input_sha`, `completed_at`, `run_id`, `run_attempt`). Only after a successful probe. It used to run under `if: always()`, which recorded a failed probe as completed, so a resume skipped it. A manifest it cannot read stops the job instead of being overwritten. Skipped when the idempotent check fired (nothing to persist).

Skipped entirely when `chunk_count == 0` (all apps already cached).

### Durable chunk state (#171)

Chunk state lives in R2 state (#396), in each env's data bucket: `proton-pulse-data` for prod, `proton-pulse-data-staging` for staging pipeline runs. It used to be commits to `gh-pages/.pipeline-state/`, which staging runs shared with prod. Writes go through `scripts/r2-state.sh` with step-scoped keys. Reads go keyless over the data host through `scripts/public-state-get.sh`, which exits 3 for a 404 and 1 for any other failure.

```
_state/pipeline-state/
  manifest.json           { plan_run_id, planned, updated_at, chunks: {"01": {status, app_count, input_sha, completed_at, run_id, run_attempt}, ...} }
  chunks/
    chunk-01.json.gz      full probe cache after chunk 01 ran
    chunk-02.json.gz      full probe cache after chunk 02 ran (contains chunk 01's data too)
    ...
```

A normal run's plan step replaces the manifest with an empty one for its own plan (`plan_run_id`, `planned`). Entries used to pile up forever, so all 30 chunks read as completed from earlier nights: `make gh-resume` subtracted every one and ran nothing, and the missing-chunk check could never fire. Resume keeps the manifest the interrupted run left. An empty plan leaves it alone so `finalize_only` still has the last chunks. Two overlapping runs in the same env can lose an entry in the manifest's read and write; finalize then names the missing chunk and stops.

Each snapshot is the FULL cache state after that chunk, not a delta, so recovery only needs the highest-numbered file. The nightly also attaches the probe cache to the `nightly-backup` release as `protondb-probe-cache.json.gz`, so a copy stays off Cloudflare. Finalize (Stage 3) verifies the manifest against `expected_matrix` (the full plan) and aborts loud with `chunk NN missing since T` if a gap is found -- surfaces runner-starvation incidents at the right layer instead of silently finalizing on stale data.

### Stage 3 -- `finalize`

1. **Restore chunk state from R2** (`scripts/restore-chunk-state.sh`) -- Reads `_state/pipeline-state/manifest.json` over the data host (prod's for `staging_with_finalize`, staging's own for `staging_with_pipeline`), verifies every chunk in `expected_matrix` (the full plan from Stage 1) is present and completed, then gunzips the highest-numbered snapshot into `.cache/protondb-summary-probe-cache.json`. Aborts loud with `chunk NN missing since T` if a gap is found so runner-starvation incidents surface here instead of finalizing on stale data. See #171 Phase 2.
2. **Backfill Probe Discoveries** -- Apps the probe found on ProtonDB but missing from local data get their live detailed reports fetched and written to year-bucket files.
3. **Merge Pulse Reports** -- Pulls user-submitted configs from Supabase (`user_configs` table) and merges them into the same year-bucket files alongside ProtonDB data. See [Pulse Report Merge](#pulse-report-merge) below.
4. **Finalize** -- Builds `index.json`, `latest.json`, coverage report, search index, and data-index page. Tail step syncs `search-index.json` into the Supabase `search_index` Postgres table (#434) so the API-backed search endpoint has fresh data.
5. **Fetch plugin-sourced data files** (`scripts/fetch-plugin-data.sh`) -- Pulls `form-schema.json` and `scoring-info.json` from decky-proton-pulse `main` into `/tmp/protondb-output/`. The run fails if either fetch fails or the body is not valid JSON. Before #546 nothing put them there, so every nightly Cloudflare deploy shipped prod without them and the submit form broke on the HTML fallback.
6. **Deploy** -- `scripts/publish-cloudflare.sh` syncs `data/` to R2 and deploys the shell to Cloudflare Pages. The orphan `gh-pages` push only runs when `deploy_target` is not `cloudflare` (rollback path).

### Search index sync (#434)

`scripts/pipeline/sync_search_index.py` runs at the very end of finalize.py. It reads the freshly-generated `search-index.json`, coerces each row into the Postgres shape (see `supabase/migrations/20260730170000_search_index_fts.sql`), and batched-upserts it into `search_index` via PostgREST with `Prefer: resolution=merge-duplicates`.

Behavior:
- **Non-blocking:** if `SUPABASE_SERVICE_KEY` is unset, or the sync fails on network/auth, the pipeline logs and continues. Static `search-index.json` still deploys as the fallback.
- **Batched:** 500 rows per POST (tunable via `SEARCH_INDEX_SYNC_BATCH`). Full sync of ~100k rows takes ~30 seconds.
- **Stale delete:** after upsert, the sync lists every app_id and source in the table and diffs against the live set from `search-index.json`. Anything the pipeline dropped gets DELETEd in batches of 200. The listing pages by app_id (`order=app_id.asc`, `app_id=gt.<last>`) because PostgREST caps every response at max_rows = 1000. Before #578 it made one `limit=200000` request, got 1000 rows back, and almost never found anything to delete, so dropped rows (admin hides included) stayed searchable.
- **Delete guards:** nothing is deleted when the live index has fewer than 10,000 rows. A source with 100 or more rows in Postgres and none in the live index is treated as an upstream outage, and its rows are kept and logged at ERROR. Every run logs the stale count by source, including 0.
- **Row shape:** only search-relevant columns (12 total). Extras like `pgw_os`, `pgw_engine`, `ac_status`, `ac_vendors` stay out of FTS since search does not match on them.
- **Source of truth:** the static JSON is authoritative; the DB is a mirror. No two-way sync; the pipeline is the only writer (RLS enforces service-role only for INSERT/UPDATE/DELETE).

The API endpoint (`supabase/functions/search-games/`) reads from this table. See [API-Reference.md](API-Reference.md#edge-function-functionsv1search-games-434) for the endpoint contract.

## ProtonDB decouple (#474)

Proton Pulse only counts and displays Pulse-sourced reports. ProtonDB archive rows still land on disk (the ingestion pipeline is untouched) but they do not contribute to any user-facing surface. This decision keeps the project's identity tied to its own submissions instead of Pulse-on-top-of-ProtonDB.

What is filtered:

- `finalize.py:_compute_game_summary` skips rows where `source != "pulse"` before scoring, counting, and trend computation. A game with only ProtonDB rows returns `tier="pending"` and both counts as 0.
- `finalize.py:generate_recent_reports` walks every year file and only picks the latest timestamp from Pulse rows. A ProtonDB-only game never appears in Recent Reports.
- `stats.py:compute_stats` skips ProtonDB rows before every counter increments. `by_source`, `by_year_source`, and all cross-tabs come out Pulse-only.
- `js/app/api/protondb.js:fetchCdn` drops non-`pulse` rows from the per-game report JSON before the game page renders anything. Even stale ProtonDB rows in `data/{app}/latest.json` do not surface as report cards.

What stays on:

- ProtonDB ingestion (`process.py`, `backfill.py`, probe-chunks) still runs on every pipeline. The dead rows accumulate but cost nothing at runtime. This is the "keep infrastructure in place" contract.
- The live "Check ProtonDB" button on the game page still works. It calls `fetchProtonDbLive` (not `fetchCdn`), which proxies through the `protondb-summary` Supabase edge function. User-triggered lookups are not affected.
- Supabase edge functions and every static JSON file the pipeline produces retain their shapes. `search-index.json` still has the `protondbCount` slot, always populated as `0`.

### How to revert if we change our mind

The whole decouple is four small filters. To turn ProtonDB data back on, remove or invert each one:

1. `scripts/pipeline/finalize.py::_compute_game_summary` -- restore the `if source == "pulse": pulse_count += 1 else: protondb_count += 1` branch so ProtonDB rows count again and contribute to scoring.
2. `scripts/pipeline/finalize.py::generate_recent_reports` -- drop the inner `if source != "pulse": continue` and go back to reading `latest_ts` from all rows in the newest year file.
3. `scripts/pipeline/stats.py::compute_stats` -- drop the `pulse_rows = [...]` filter at the top of the outer loop and read `reports` directly.
4. `js/app/api/protondb.js::fetchCdn` -- drop the `rows.filter(...)` and return the raw array.

Every filter is marked with `# Decoupled from ProtonDB (#474)` / `// Decoupled from ProtonDB (#474)`, so `grep -rn "Decoupled from ProtonDB"` finds the four sites instantly. A follow-up revert issue is tracked separately so this stays reversible in one focused commit.

No migration or backfill is required to revert. The archive rows are already on disk and would immediately reappear in tiers, counts, and cards the next time the pipeline finalizes.

## Pulse Report Merge

Pulse Reports are the plugin's own data: hardware-tagged configs submitted via the Decky UI or the web form. They live in Supabase (`user_configs` table) and were historically fetched live by the web UI. As of [proton-pulse-data#TBD](https://github.com/mdeguzis/proton-pulse-data), the pipeline snapshots them into the same static JSON files that hold ProtonDB reports, so consumers (plugin, web, third-party scripts) only need to read one place.

### Where it runs

`scripts/pipeline/pulse.py` -- called from `finalize_output()` right after `generate_latest_files()` and before app indexes are built, so latest/index files pick up the freshly merged Pulse records.

### How records are tagged

Every report in a year file now carries a `source` field so consumers can filter cleanly:

| source       | Origin                          | Schema                                |
|--------------|---------------------------------|---------------------------------------|
| `"protondb"` | ProtonDB archive or live fetch  | Base shape: `cpu`, `gpu`, `protonVersion`, `rating`, `notes`, `timestamp`, ... |
| `"pulse"`    | Supabase `user_configs` row     | Base shape **plus** `launchOptions`, `formResponses`, `configKey`, `gameOwned`, `vramMb`, `durationMinutes`, `pulseId`, `submissionSource` |

Pulse records preserve the granular submission origin in `submissionSource` (e.g. `"user"` for the Decky plugin, `"web-linux"` for the web form), so the broader `source: "pulse"` tag never loses that information.

### Dedup behavior

The Supabase row id is stored on each Pulse record as `pulseId`. On every pipeline run, existing pulse records in the year file with a `pulseId` matching an incoming row are **replaced**, not duplicated. This means users editing their submissions in Supabase have those edits reflected in the static snapshot on the next pipeline run.

ProtonDB records continue to dedupe by `timestamp` (handled in `process.py`, unchanged).

### Bucketing

Pulse rows are bucketed by year using `created_at`. A submission from 2025-03-14 lands in `data/{appId}/2025.json`. Years are extracted from the ISO timestamp via `datetime.fromisoformat()` in UTC.

### From report to search rating

A Pulse report can land on a game that has no ProtonDB data at all. That game starts life as an extended Steam stub (`No Rating`, zero counts). The rating fills in on the next pipeline run through a fixed chain of steps in `finalize_output()`:

1. `merge_pulse_into_data_dir()` runs first and creates `data/{appId}/{year}.json` from the Supabase row, even if the app had no directory before.
2. `derive_index_keys_from_disk()` walks `data/` and picks up that new directory, so the generators see the app this run instead of only the apps reprocessed from ProtonDB.
3. `generate_search_index()` calls `_compute_game_summary()`, which averages the per-report scores (a single PLATINUM report scores 1.0, mapping to the platinum tier) and emits the app into the primary `search-index.json` with `pulseCount` set.
4. Because the app is now in the primary index, `generate_extended_steam_index` skips it, so the old `No Rating` stub drops out and the frontend dedup shows the real tier.

So a freshly submitted report shows `No Rating` until the next "Build Site Data" run, then appears with its computed tier. No manual step is involved. The tier math matches the [Scoring Algorithm](Scoring-Algorithm) page.

### Backfill safety

The merge function backfills `source: "protondb"` on any legacy untagged ProtonDB records it encounters in the same file. So after one full pipeline run, every record in every year file is self-describing.

### Failure mode

If Supabase is unreachable (network, rate limit, schema mismatch), the function logs the error and returns without touching the year files. ProtonDB data still ships as normal.

### Credentials

Defaults to the production Supabase project's anon publishable key, which is read-only by RLS policy. Forks / staging can override via env:

```bash
SUPABASE_URL=https://<project>.supabase.co/rest/v1 \
SUPABASE_ANON_KEY=<your_anon_key> \
make gh-run
```

## Pipeline Cache

The `.cache/` directory is persisted across runs via GitHub Actions `actions/cache`. It stores:

- `protondb-summary-probe-cache.json` -- Which apps have been probed and their summary results
- Steam title cache -- Resolved game titles to avoid repeated Steam Store API calls

Each stage saves its cache under a unique key (`build`, `chunk-N`, `final`) so they don't collide.

The finalize probe caches also live here, under `.cache/probe-caches/` (#258): `game-images-cache.json`, `game-images-skip.json`, `nonsteam-images-cache.json`, `release-years-cache.json`, `app-id-validation-cache.json`, `steam-type-cache.json` and `sgdb-covers-cache.json`. `scripts/probe-cache-sync.sh restore` copies them into the output dir right after the Actions cache is restored, and `save` copies them back before it is saved. A missing or corrupt file is skipped in either direction and logged.

These caches used to round-trip through the `gh-pages` branch. The Cloudflare deploy (#362) never writes back to `gh-pages`, so from 2026-08-23 every run started from that day's snapshot, found every entry past its TTL, used its whole probe cap re-checking them and threw the results away. The `gh-pages` copy is still used as the seed when the Actions cache has been evicted (7 days without a run).

`steam-type-cache.json` was hit hardest. It was never seeded at the start of finalize, only merged in at the gh-pages deploy by `preserve-steam-type-cache.sh`, so on the Cloudflare path every run started empty and fetched the same first 200 app ids. By 2026-10-15 only 187 of 33,309 Steam rows in `search-index.json` had a `steamType` (column 11). It is now seeded from `gh-pages` like the other caches and carried forward in the Actions cache.

`sgdb-covers-cache.json` had never been persisted at all, so the SGDB phase probed the same alphabetically-first 100 Epic ids every night and shipped the same 15 covers. Persisting it alone would still stall: in sorted order the first ~3,000 ids go stale after 30 days and win the 100-probe cap again every night. `generate_sgdb_covers` now probes never-tried ids (and 429 give-ups) before stale refreshes, so it works through all 15,384 candidates in about 155 nights before refreshing.

## Shared HTTP client (#411)

`scripts/pipeline/http_client.py` is the one place pipeline code should make HTTP requests. Callers pass a URL, and the host decides how it's treated through a profile in `PROFILES`:

- Pacing per host, shared by every module in the process. Finalize runs several Steam enrichers back to back, and they used to pace themselves separately: `release_years` at 0.3s and `steam_type` at 2.0s against the same appdetails endpoint. The faster one tripped Steam's throttle for all of them.
- Retries with exponential backoff and jitter on 429, 5xx and transport errors, honoring `Retry-After`.
- Statuses that count as failures but aren't retried. Steam answers a throttled client with 403, and retrying only deepens the ban.
- A circuit breaker per host. After `breaker_limit` consecutive failures the host fails fast with `CircuitOpenError` for `breaker_cooldown` seconds, then lets one trial request through.
- One error type, `HttpError`, whose message carries the method, the URL with secret query values masked, the reason, attempts and elapsed time.
- `get_json()` raises `ResponseFormatError` on an HTML body or invalid JSON instead of returning something empty.
- A summary line per host (requests, retries, failures, breaker trips, status counts), logged in finalize after the Steam type step.

The Steam store profile (`store.steampowered.com`) uses 2.0s spacing, one retry, 403 as a failure and a breaker at 8 failures with a 300s cooldown.

Migrated so far: `release_years` and `steam_type`. Everything else still uses its own urllib code and moves over as it's touched.

Pacing doesn't help when Steam refuses the runner outright. On 2026-11-02 every `store.steampowered.com/api/appdetails` request from the Actions runner came back 403 on the first try, while the same URL returned 200 from a home connection with every User-Agent we use. The night before it was 429s. Shared runner IPs get blocked on that endpoint, and no header change fixes it. `api.steampowered.com` kept working in the same run, so release years now come from the finalize GetItems sweep (`include_release`), and `appdetails` is only a fallback for ids the sweep didn't answer (#411). `steam_type` already got its types that way (#261). Tests get a fresh client with sleeping disabled from an autouse fixture in `tests/conftest.py`, so breaker state never leaks between tests.

## Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `PROTONDB_PROBE_LIMIT` | `5000` | Max apps to probe per chunk |
| `PROTONDB_PROBE_BACKFILL_LIMIT` | `0` (unlimited) | Max apps to backfill from probe discoveries |
| `PROTONDB_PROBE_LOG_EVERY` | `100` | Log progress every N apps during probe |

## Dispatch modes

`update-data.yml` exposes several `workflow_dispatch` inputs so a manual run can target a specific slice of the pipeline. Regular scheduled runs use all defaults and run the full stack.

| Input | Make target | What it does |
|---|---|---|
| (none, defaults) | `make gh-run` | Full pipeline. Build -> probe-chunks -> finalize, deploys to prod. |
| `pages_only=true` | `make gh-pages-only` | Skips the pipeline entirely, republishes only the HTML/JS/CSS shell + static assets against current gh-pages data. Used after a UI-only change is confirmed on staging. |
| `staging_only=true` | `make gh-staging` | Deploys shell files to the staging repo (`proton-pulse-web-staging`). No pipeline run, no prod push. |
| `staging_with_pipeline=true` | `make gh-staging-pipeline` | Full pipeline but deploys data + shell to the staging repo instead of prod. Slow (30+ min). Use when a pipeline-data change needs end-to-end verification before promotion (#117). |
| `backfill_app_ids=<comma list>` | `make gh-backfill-apps ...` | Fetches specific app IDs into a small backfill artifact, publishes them. Skips the full pipeline. |
| `coverage_backfill_issue_type=...` | `make gh-coverage-backfill ...` | Runs the coverage-issue backfill script for one class of missing data (no-titles / bad-app-id / no-protondb-data). |
| `resume=true` | `make gh-resume` | Reads the R2 chunk manifest (`_state/pipeline-state/manifest.json`), subtracts completed chunks from the chunk matrix, and re-runs only the missing ones. Rescue path after a partial run (e.g. chunk 8 stalled while 1-7 + 9-10 completed -> new dispatch runs just `[08]`). Finalize verifies the full `expected_matrix` afterwards (#171 Phase 3). |
| `finalize_only=true` | `make gh-finalize-only` | Skips build + probe-chunks entirely, re-runs only finalize against whatever chunk state is currently in R2 (`_state/pipeline-state/`). Use after a finalize-side bug fix when the probe cache is fine (#171 Phase 3). |

Only one non-default mode should be set per dispatch. The gates in the workflow enforce this: e.g. `resume` and `finalize_only` are mutually exclusive with `staging_only`, `staging_with_pipeline`, `backfill_app_ids`, and `coverage_backfill_issue_type`.

## Resolved: probe-backfill Re-fetching All Apps

### Original symptom

The "Backfill Probe Discoveries" step in `finalize` took 4+ hours every run, re-fetching ~29,600 apps even when nothing had changed.

### Root cause

`backfill_probe_discoveries()` in `scripts/pipeline/backfill.py` determined what needed backfilling by scanning `data_output_path` (`/tmp/protondb-output/data`), which is rebuilt fresh each run from the `probe-input` artifact. That artifact only contains apps from the official dump + manifest backfill (~8K apps). The ~21K apps that were probe-backfilled in previous runs only existed on the deployed `gh-pages` branch and never made it into the artifact.

So every run, all ~21K probe-discovered apps appeared "missing" and got re-fetched one by one (2-3 HTTP requests each).

### Fix

Two-part fix, both landed:

**Python side** (`scripts/pipeline/backfill.py`):
- `backfill_probe_discoveries()` takes an `already_known_app_ids` set and unions it into the on-disk scan
- `run_probe_backfill()` passes `indexed_app_ids | backfill_app_ids` from pipeline state

**Workflow side** (`.github/workflows/update-data.yml`, finalize job):
- Checkout `gh-pages` with `fetch-depth: 1` into `gh-pages-data/`
- `cp -rn gh-pages-data/data/. /tmp/protondb-output/data/` before "Backfill Probe Discoveries" runs
- `-rn` (no-clobber) preserves the artifact's fresh files; gh-pages only fills historical gaps

The workflow piece is the load-bearing change. The Python side was already in place, but `data_output_path.iterdir()` only saw the artifact's small set until gh-pages data was merged in.

**Update (#396):** the base no longer comes from gh-pages. Nothing has written gh-pages' `data/` since the Cloudflare move (last change 2026-09-20), so every nightly after that rebuilt from a seven-week-old copy, and games first probed after September looked missing every night. Each successful Cloudflare deploy now pushes `data/` as one archive, `_state/data-snapshot.tar.zst`, into the bucket it deployed to. The next finalize pulls prod's copy over the public data host and extracts it with `--skip-old-files`, so the fresh artifact still wins on overlap (`scripts/data-snapshot.sh`). If there's no snapshot, or it's corrupt or unreachable, it falls back to gh-pages' `data/`. With neither it fails rather than build on an empty base. Push refuses a `data/` that has fewer than 90% of the app directories the run started from, so one bad night can't shrink the next night's base. The seven cache copies that used to follow the merge were removed too: the Actions probe-cache restore overwrote each of them straight afterwards.

### Impact

Probe-backfill drops from ~4 hours to seconds on no-change runs. The full pipeline now finishes in under 15 minutes when there's nothing new to fetch from ProtonDB.

### Original evidence

From run [24434781792](https://github.com/mdeguzis/proton-pulse-data/actions/runs/24434781792) (2026-04-15):

```
03:27:12 [probe-backfill] Backfilling 29,619 probe-discovered app(s)
03:27:12 [probe-backfill] (1/29619) Title for 10: 'Counter-Strike' via provided-catalog
...
07:46:08 [probe-backfill] Summary: attempted 29,619 app(s), succeeded 29,591, missed 28
```

4 hours 19 minutes to re-fetch apps that were already successfully backfilled in the previous run.

## Static Output Files

The pipeline writes these files to `/tmp/protondb-output/` during Stage 3 (`finalize`). Post-#362 the per-game `data/{appId}/` tree is synced to the Cloudflare R2 bucket `proton-pulse-data` (served at `data.proton-pulse.com`), while the small top-level JSON files below ship with the Cloudflare Pages shell. The `gh-pages` branch is retained only as the rollback path. See [Per-game report buckets](#per-game-report-buckets-dataappid) for what lives inside each `data/{appId}/` directory.

| File | Script | Purpose |
|---|---|---|
| `data/{appId}/` | `finalize.py` | Per-game ProtonDB + Pulse report bucket. See [Per-game report buckets](#per-game-report-buckets-dataappid) below for the file-by-file breakdown. |
| `search-index.json` | `finalize.py` | `[appId, title, tier, protondbCount, pulseCount, appType, releaseYear, delisted, adult, trend, replacedBy, steamType, acStatus, acVendors, pgwOs, pgwEngine, vr]` rows. `appId` prefix picks the store type (`steam` bare digits, `gog:`, `epic:`, `pw_` for PCGamingWiki since #406 -- see [Store APIs and Images](Store-APIs-and-Images) canonical-id reference). `appType` (col 5) mirrors the prefix as one of `steam` / `gog` / `epic` / `pgwiki`. Columns are populated by dedicated enrichers -- col 10 by `game_images.py`, col 11 by `steam_type.py`, cols 12 + 13 by `anti_cheat.py`, cols 14 + 15 by `pcgamingwiki.py`, col 16 by `vrdb.py`. Any row can be shorter than 17 columns if the corresponding enricher had no data for that appid. |
| `search-index-steam-extended.json` | `finalize.py` | Long-tail Steam catalog stubs not in the primary index (no ProtonDB gate). Lazy-loaded by the grouped search page only. See [Extended Steam Index](#extended-steam-index) |
| `recent-reports.json` | `finalize.py` | Top 100 games sorted by most recent report timestamp |
| `most_played.json` | `most_played.py` | Steam's current top charts with ProtonDB tier, rated + unrated + catalog-only buckets |
| `steam-catalog.json` | `most_played.py` | `{ appId: name }` for Steam chart games with no ProtonDB data (see below) |
| `game-images.json` | `game_images.py` | `{ appId: url }` for games where the standard CDN header URL 404s (hashed paths) |
| `game-images-cache.json` | `game_images.py` | Unified probe cache tracking status + probed date per app ID |
| `release-years-cache.json` | `release_years.py` | `{ appId: year }` cache for Steam apps whose titles collide with another game's. Years come from the finalize GetItems sweep (`release.steam_release_date`, read as a Pacific-time year, which is the date the store page shows), and the sweep overwrites a cached year when they differ. That fixes years cached while a game was still in early access, such as Craftomation 101, cached as 2024 when the store page says 2026. A game the sweep answers with no date ("To be announced", "Coming soon") isn't cached, so a later night picks the date up. Only ids the sweep didn't answer go to `appdetails`, capped at 200 a run (#411). Carried between runs in the Actions cache (#258). |
| `anti-cheat.json` | `anti_cheat.py` | `{ steamAppId: { status, vendors[] } }` mirror of AreWeAntiCheatYet (CC-BY). Consumed by the plugin, the game-page metadata modal (#242), the anti-cheat line under the game-page rating, and the AC chip on cards for `broken`/`denied` games (#556). The home filter panel has an Anti-cheat chip group (#242): Works on Linux (`supported`/`running`), Blocked (`broken`/`denied`), No verdict (`planned` or vendor-only) and Not listed (no entry, including every non-Steam game). Picking any of the first three without Not listed browses the anti-cheat catalog via `getGamesByIds` instead of narrowing the top-55 chart. Home, search and the index page load it before rendering cards; `renderGameCard` reads it through `antiCheatForAppSync`. Statuses lowercased to `supported`/`running`/`broken`/`denied`/`planned`. The appdetails vendor scan (status null, "Uses anti-cheat") is off by default via `ANTI_CHEAT_APPDETAILS_PROBE_CAP=0` until finalize wall-clock allows it (#258). |
| `native-linux.json` | `steam_platforms.py` | `{ generated_at, source, checked, unknown, native: [steamAppId, ...] }`. Which Steam games ship a native Linux build (#241), from Steam's public `IStoreBrowseService/GetItems` with `include_platforms` (native means `platforms.steamos_linux` is true). 200 ids per request, about 170 requests and 2 minutes for the whole index; storefront `appdetails?filters=basic` leaves platforms out, so the type cache couldn't be reused. A batch that fails after retries leaves its games unknown, never native. If Steam answers for nothing the file is still written with `checked: 0` and an `error`. The home filter panel's Native Linux group (All / Exclude native) reads it through `js/app/lib/native-linux.js`, which rejects a missing, HTML or `checked: 0` file and hides the group instead of filtering nothing. First run on 2026-10-28: 4,821 native of 32,791 checked, 541 unknown. |
| `proton-env-support.json` | plugin repo (`fetch-plugin-data.sh`) | Which `PROTON_*` launch-option switches and other env vars each Proton build reads (GE, CachyOS, Valve stable and Experimental), with the upstream repo, tag and sha256 for each. Generated in decky-proton-pulse by `scripts/extract-proton-env-support.py`, refreshed by its daily `proton-env-support.yml` workflow, which opens a PR when a newer release appears (#564). The pipeline fetches it from the plugin's `main` like `form-schema.json`, but as an optional file: if it is missing or not JSON the deploy warns and skips it instead of failing, because it only lives on plugin `dev` until the next plugin release. Nothing on the site reads it yet. |
| `anti-cheat-cache.json` | `anti_cheat.py` | Same data plus `fetched_at` timestamp so the enricher can rate-limit itself to the upstream freshness window (12h TTL). Falls back to the on-disk cache when the upstream is unreachable so a bad network run never wipes the enrichment. |
| `vrdb.json` | `vrdb.py` | `{ generated_at, source, site, license, ratings, games: { steamAppId: { title, reports, runtimes: { runtime: { count, best, worst } }, devices[], latest } } }` from [VRDB](https://github.com/Respuit/VRDB) (MIT), the community VR-on-Linux database behind db.vronlinux.org (#246). Their scale is 1-5 where **lower is better** (1 = Perfect, 5 = Crashes or won't start), the inverse of a Pulse tier. DISPLAY-ONLY: never feeds confidence or tier math -- it is a different methodology on a different sample, rendered as its own attributed panel on the game page. Roughly 300 of their 6079 tracked games carry reports. |
| `vr-index.json` | `vrdb.py` | `{ steamAppId: "supported" | "only" }` for every game flagged VR (#246). Written by the same enricher that fills search-index col 16. The search API returns `vr` per row, so this file exists only for the home page, whose rows come from `most_played.json` / `recent-reports.json` and carry no VR field. |
| `pcgamingwiki.json` | `pcgamingwiki.py` | `{ steamAppId: { os[], engine } }` distilled from the PCGamingWiki Cargo API (#377 slice 1). `os` is a lowercased list from `windows`, `os x`, `linux`, `dos`; `engine` is the first entry from PGWiki's `Engines_used` field. Content is CC BY-NC-SA 3.0 -- any user-facing surface must credit PCGamingWiki. |
| `pcgamingwiki-cache.json` | `pcgamingwiki.py` | Same data plus `fetched_at` timestamp for a weekly TTL. Falls back to the on-disk cache when PGWiki is unreachable. `PCGAMINGWIKI_FORCE_REFRESH=1` env var bypasses the TTL. |
| `pcgwiki-catalog.json` | `pcgamingwiki_catalog.py` | `{ "pw_<hash>": { name, slug, engine, developers[], publishers[], release_year, os[], wiki_url, cover_url, steam_app_id, gog_id } }` for EVERY PCGamingWiki game with a Windows build (#406 dropped the old no-Steam/no-GOG filter -- physical-copy owners report against the PCGW entry even when a digital twin exists; the Steam/GOG ids ride along as cross-refs). Merged into `search-index.json` as stub rows; legacy `pgwiki:` rows are purged on merge. DOS-only entries excluded. ~52k entries. |
| `pcgwiki-catalog-cache.json` | `pcgamingwiki_catalog.py` | Same catalog plus `fetched_at` timestamp for a weekly TTL. Lives in `.cache/`, so the Actions cache carries it between runs. On-disk fallback when PGWiki is unreachable. When Cargo fails and this cache is empty, the catalog is rebuilt from the `source=pgwiki` rows in Postgres `search_index` (#578): each title must hash back to its `pw_` id, and a delisted row's `replaced_by` supplies the Steam appid. Engine, companies, cover and gog_id come back empty. A rebuilt cache carries `recovered_from: "search_index"` and `fetched_at: 0`, so every run still tries Cargo first. |
| `pcgw-id-map.json` | `pcgamingwiki_catalog.py` | `{ "pw_<hash>": "<slug>" }` reverse map for the #406 hash ids. Consumed by redirect tooling and the Supabase remap migration; the frontend router does NOT need it (it hashes slugs client-side). |
| `flightless-benchmarks.json` | `flightless_benchmarks.py` | `{ "<appId>": { count, search_url, benchmarks[] } }` -- FlightlessSomething MangoHud benchmarks title-matched to our catalog (#410). Auto-match bar: exact normalized title or >= 0.90 leading-slice similarity, with token-presence + sequel guards. A title on several storefronts attaches to all of them. Games absent from our index get `mango_<hash>` stub keys (map-only). DISPLAY-ONLY: never feeds confidence or tier math (MangoHud does not say whether Proton was in play). The stats page section always renders: matched games get the benchmark table with on-demand graphs, unmatched games get a no-benchmarks-found note with the formatted FlightlessSomething search link so users can check or upload their own capture. |
| `flightless-review-queue.json` | `flightless_benchmarks.py` | Near-miss matches (similarity 0.5 to 0.9) awaiting manual assignment in the future admin panel. Manual overrides always beat the auto-matcher. |
| `flightless-benchmarks-cache.json` | `flightless_benchmarks.py` | Raw benchmark sweep plus `fetched_at` (daily-ish TTL). On-disk fallback when FlightlessSomething is unreachable. |
| `stats.json` | `stats.py` | Aggregate counts for the /stats page |
| `form-schema.json` | `fetch-plugin-data.sh` | Copied as-is from the plugin repo (`src/data/form-schema.json` on `main`). Feeds the submit form OS dropdown, GPU vendors and Proton versions. A change to the plugin copy reaches the site on the next pipeline run or shell deploy. |
| `scoring-info.json` | `fetch-plugin-data.sh` | Copied as-is from the plugin repo. WEIGHTS mirror the confidence breakdown page reads at runtime. |

### Per-game report buckets (`data/{appId}/`)

Every game with report data gets a directory under `data/`, keyed by its canonical id (`data/10/` for Steam app 10, `data/gog:1207658930/`, etc.). This is the bulk of the deploy: a sample of ~40k prod objects showed **~5.2 files per game**, so the full tree is roughly 187k files across ~36k game directories. The whole `data/{appId}/` tree syncs to the R2 bucket `proton-pulse-data` and is served at `data.proton-pulse.com`.

Inside each directory:

| File | Written by | What it is | Synced to R2? |
|---|---|---|---|
| `{YYYY}.json` | `process.py` (report merge) | An array of report objects for that calendar year -- the actual compatibility reports (`cpu`, `gpu`, `gpuDriver`, `kernel`, `os`, `protonVersion`, `ram`, `rating`, `timestamp`, `title`, `notes`, `source`, `duration`, ...). A game has one file per year it has reports for. **~43% of all synced files** (avg ~2 year files per game); this is the real data, everything else is derived from it. | Yes |
| `latest.json` | `finalize.py` `generate_latest_files()` | A byte-for-byte copy of the newest year bucket, so the frontend fetches one predictable file for the default view instead of first reading `index.json` to find the latest year. One per game. ~19% of files. | Yes |
| `index.json` | `finalize.py` `generate_app_indexes()` | A JSON array of the year strings the game has data for, e.g. `["2020","2021","2022","2023","2024","2025","2026"]`. Tells the frontend which year buckets exist so it can offer a year selector. One per game. ~19% of files. | Yes |
| `metadata.json` | `process.py` / `backfill.py` `update_app_metadata()` + finalize enrichers | Provenance flags (`official_dump`, `protondb_live`), plus for non-Steam games a `store` block (genres, developers, publishers, os, store_link from the GOG/Epic catalog sidecars, #400) and `has_flightlessmango_status` true/false (#410) so the game page can gate its benchmarks section without fetching the full map. Byte-identical rewrites are skipped so the #392 delta sync ignores untouched apps. One per game. ~19% of files. | Yes |
| `index.html` | `finalize.py` `generate_app_indexes()` | A standalone static HTML page listing the game's year files, for direct browsing / SEO. Generated locally but **excluded from the R2 sync** (`aws s3 sync ... --exclude "*.html"`), so it is deliberately NOT in the bucket. This is why a bucket sample shows 0% `.html`. | No |
| `votes.json` | (legacy / reserved) | Not written by the current pipeline. The finalize year-bucket globber excludes the name defensively, but no stage emits it, so it is effectively absent (0% in the sample). Left documented so a stray file is not mistaken for live data. | n/a |

Practical consequence for the deploy: the sync is ~187k mostly-tiny JSON files, and only a small fraction change on any given run (a game only changes when it gets a new report or a backfill touches it). The content-hash delta sync below is what keeps that from costing hours per deploy.

### R2 content-hash delta sync (#392)

`aws s3 sync` compares mtime, and the pipeline rewrites every file each run, so before #392 every deploy re-uploaded 50-80k byte-identical objects (30 min to 3.4 h at R2's effective per-object throughput). The delta sync restores the git-like content compare GitHub Pages gave for free:

1. `finalize` ends by writing `data-manifest.json`: full sha256 of every file under `data/` (`scripts/pipeline/data_manifest.py`; `.html` excluded to mirror the sync excludes). Runs last, same invariant as `data-versions.json`.
2. `scripts/publish-cloudflare.sh` (when `R2_DELTA_SYNC=1`) pulls the previous deploy's manifest from `r2://<bucket>/_meta/data-manifest.json` and diffs via `scripts/pipeline/manifest_delta.py` (stdlib only, exit 3 = bootstrap).
3. Only added/changed files are hardlink-staged and synced. Deletions are logged, never propagated (matches the historical no-`--delete` sync).
4. Post-sync integrity verify: GET a sample (every upload capped at 100, plus 100 unchanged keys) and compare sha256 against the manifest. Any mismatch fails the deploy before the manifest publish.
5. The new manifest publishes LAST (plus a dated audit copy under `_meta/manifests/`), so the bucket's manifest always describes objects that are actually there. A failed sync or verify leaves the old manifest in place; the next run re-diffs and re-uploads -- self-healing, never silently corrupt.

Controls and behavior:

- `R2_DELTA_SYNC` repo **variable** (not secret) gates the path: unset/`0` = full sync (pre-#392 behavior), `1` = delta. Rollout and rollback are a settings flip, no commit.
- Bootstrap: no previous manifest in the bucket -> full sync + first manifest publish. Each bucket (staging/prod, split in #380) keeps its own manifest.
- Determinism tripwire: if >50% of the tree "changed", the log warns that some generator started embedding run-specific bytes.
- Measured on staging (2026-07-24): bootstrap full sync of 186,921 files took 12,094 s; the next delta run uploaded 20 files in 97 s with `skipped_identical=154540` and 0 verify mismatches.

Real-world timeframes (what to expect per deploy type):

| Event | Files uploaded | Wall clock | When it happens |
|---|---|---|---|
| Bootstrap (first delta-mode deploy per bucket) | full tree (~187k) | staging 12,094 s (~3.4 h); prod 14,690 s (~4 h) | Once per bucket, ever -- or after deleting `_meta/data-manifest.json` to force a rebuild |
| Steady-state delta | tens of files | ~1-4 min (dominated by manifest pull + hash diff, not upload) | Every normal pipeline run: only games with new reports change |
| Growth event (a feature adds many files) | thousands to tens of thousands | ~40 min per ~35k files at R2's effective per-object write throughput | One-time per feature: #402 stub init added 34,160 files (42 min); #406 pw_ re-key + expanded PCGW catalog added 56,293 (44 min) |

R2's practical per-object write ceiling (~13-15 objects/s sustained with `AWS_RETRY_MODE=adaptive`) is the whole story of these timings -- upload count, not byte volume, sets the wall clock. After a growth event the very next run is back to seconds-scale deltas. The uploader runs with `AWS_MAX_ATTEMPTS=10` + adaptive retry so R2's roughly 1/s per-object throttle backs off with jitter instead of failing the deploy (#379).

### Non-Steam cover probe retry (#392 follow-up)

`nonsteam_images_probe.py` HEAD-checks every GOG/Epic cover URL before it ships in `nonsteam-images.json`. A transient CDN failure used to poison a working cover for a month (the `missing` status shared the 30-day OK TTL and the frontend map drops `missing` entries). Failed probes now retry after `MISSING_RETRY_DAYS = 3` and jump the backlog queue so the per-run probe cap can never starve them.

### PCGamingWiki API access

Per `PCGamingWiki:API` and PCGW staff guidance (Discord, 2026-07-24):

- **Auth**: MediaWiki bot password created under the owner's SSO account at `Special:BotPasswords`, **Basic rights only** (cargoquery reads need nothing else). Secrets `PCGAMINGWIKI_BOT_USER` (`ProfessorKaos64@proton-pulse` form) + `PCGAMINGWIKI_BOT_PASS`. Anonymous reads are also allowed and remain the fallback when the login fails.
- **Rate limit**: hard 30 requests/minute per IP (429 + 60 s IP block past it), regardless of auth. `CARGO_DELAY_SEC = 2.1` paces under it; a 429 waits out the 65 s cooldown once, then falls back to the disk cache.
- **User-Agent** must carry contact info (`proton-pulse-web/pipeline (https://www.proton-pulse.com; mdeguzis@gmail.com) python-urllib`) -- generic UAs get 403 banned.
- **Cover images** (`images.pcgamingwiki.com`) hotlink-block by Referer but allow referrer-less requests, so every frontend image loader sets `referrerpolicy="no-referrer"`. Server-side probes to that host are separately bot-fingerprint-blocked and always 403 -- browser `<img>` loads are the only trustworthy check, which is why the admin Set URL flow validates in-browser and the `image-refetch` edge fn exempts that host from its server-side HEAD.

### Steam Catalog Stub Pages

Some games appear in Steam's most-played charts but have no ProtonDB reports and no entry in `search-index.json`. Without a name source, the site previously skipped them entirely.

The pipeline now runs a catalog-only pass at the end of `build_most_played()`:

1. Any Steam chart game not in `search-index.json` is looked up in the cached Steam game catalog (`.cache/steam-game-catalog.json`, populated by the `steam-catalog` CLI step using `STEAM_API_KEY`).
2. Matched games are appended to `most_played.json` with `rating: "catalog"` and zero report counts.
3. `steam-catalog.json` is written alongside: a minimal `{ appId: name }` map of just these catalog-only games.

The frontend uses `steam-catalog.json` in two ways:
- Home page: `rating: "catalog"` entries are included in the "Not rated yet" toggle bucket alongside `rating: "pending"` games.
- Game page: when no reports exist and the search-index has no entry, `steam-catalog.json` is fetched as a title fallback so a proper stub page is shown (with a submit CTA) instead of the generic "not in our mirror" error.

`game_images.py` treats all IDs in `steam-catalog.json` as hot, meaning their header images are always probed on each run instead of waiting for the backlog queue.

### Extended Steam Index

The primary `search-index.json` includes Steam catalog stubs only for apps that ProtonDB knows about (its curated `compatibility_report_with_games.json` signal plus our probe cache). That gate keeps the file small but hides real Steam games that have ProtonDB reports yet are not in the curated signal. Issue #134 hit this with "Thank You For Your Application" (app 2881370).

To close that gap, `generate_extended_steam_index` writes a companion file at the end of finalize: every Steam catalog entry that is not already in the primary index, with no ProtonDB gate. Same row shape as the primary so the frontend can reuse the same render helper.

The frontend loads it lazily. The grouped search results page (`renderSearchPage`, hit by pressing Enter on a query) calls `loadExtendedSteamIndex()` alongside `loadSearchIndex()` and merges matches deduped by `appId`. The instant dropdown (`onSearchInput`) stays primary-only so typing never triggers a multi-megabyte fetch.

Header images for these stubs are handled by the backlog drain, not an upfront fetch. Most extended apps render fine because the frontend card tries the standard Steam CDN `header.jpg` path client-side first, with no pipeline involvement. Only the minority whose standard path 404s need a hashed URL stored in `game-images.json`. `game_images.py` reads `search-index-steam-extended.json` and appends its uncached IDs to the tail of the backlog (`_extended_steam_ids`), behind apps that have real reports. The same `PROBE_CAP` per run bounds the work, so the long tail trickles in over many runs rather than probing 140k IDs at once and tripping Steam rate limits. Until an extended app gets probed, a hashed-path game shows no image (for example app 3761210).

## Automated Backups

The `backup.yml` workflow backs up Supabase data and a site snapshot to [proton-pulse-data-backup](https://github.com/mdeguzis/proton-pulse-data-backup).

### When it runs

| Trigger | Frequency | Commit label |
|---|---|---|
| Cron schedule | Every Sunday at 04:00 UTC | `backup (scheduled): YYYY-MM-DD` |
| After "Update ProtonDB Data" succeeds | Every successful CI run | `backup (post-deploy): YYYY-MM-DD` |
| Manual (workflow_dispatch) | On demand | `backup (manual): YYYY-MM-DD` |

### What is backed up

| Archive | Contents | PII handling |
|---|---|---|
| `backup-YYYY-MM-DD-schema.tar.gz` | SQL DDL for all public tables, RLS policies | None |
| `backup-YYYY-MM-DD-user_configs.tar.gz` | All visible game compatibility reports | client_id + proton_pulse_user_id HMAC-pseudonymized; notes sanitized |
| `backup-YYYY-MM-DD-author_avatars.tar.gz` | Steam avatar cache | steam_id excluded; proton_pulse_user_id HMAC-pseudonymized |
| `backup-YYYY-MM-DD-site.tar.gz` | Snapshot of deployed gh-pages HTML/JS/CSS | None |

Auth data (auth.users, admins, banned_users, claimed_client_ids) is never exported.

### Backup log

Every run appends one line to `backups.jsonl` at the root of the backup repo. Each entry contains:

```json
{
  "ts": "2026-06-22T16:00:00.000Z",
  "date": "2026-06-22",
  "trigger": "scheduled",
  "run_id": "12345678",
  "run_url": "https://github.com/mdeguzis/proton-pulse-web/actions/runs/12345678",
  "source_sha": "abc1234",
  "source_url": "https://github.com/mdeguzis/proton-pulse-web/commit/abc1234",
  "files": [
    { "name": "backup-2026-06-22-schema.tar.gz", "size_bytes": 8192, "row_count": null },
    { "name": "backup-2026-06-22-user_configs.tar.gz", "size_bytes": 204800, "row_count": 1234 }
  ]
}
```

### How to trigger a manual backup

In the proton-pulse-web repo, go to Actions > Backup > Run workflow. Choose the backup type (default: all).

### How to restore

See [RESTORE.md in claude-configs](https://github.com/mdeguzis/claude-configs/blob/main/RESTORE.md) for the full team handoff and restore guide.

## Relationship to Other Wiki Pages

- [[ProtonDB Data Resolution]] -- Documents the plugin-side lookup strategy (mirror -> live-detailed -> live-summary) that consumes the data this pipeline produces.
- [[Architecture]] -- The `src/lib/protondb.ts` section covers how the plugin reads from the GitHub Pages mirror endpoints.
- [[Supabase Voting]] -- Describes the `user_configs` Supabase table that the Pulse merge step reads from.
