# Restore Runbook

If the current maintainer walked away tomorrow, this is the page a stranger reads to bring Proton Pulse back up on their own account, keys, and infrastructure. Filed as [#265](https://github.com/mdeguzis/proton-pulse-web/issues/265).

Read this top to bottom before touching anything. The steps are ordered because Phase 3 (data import) depends on Phase 2 (fresh Supabase project) which depends on Phase 1 (inventory + accounts).

## Phase 0 - what will you need

Accounts:

- GitHub account with `gh` CLI installed and authenticated.
- Supabase account (free tier is enough to start).
- Cloudflare account with the `proton-pulse.com` domain transferred to it (or a new domain if the old one is gone).
- Discord account with admin access to a server for webhooks + announcements.
- Optional: Steam API key, SteamGridDB API key, OpenAI API key, VirusTotal API key. All can be obtained fresh for free.

Tools:

- `gh`, `git`, `jq`, `curl`, `psql`, `python3`, `uv`, `pnpm`, `supabase` CLI.

## What is irreplaceable

Only Supabase holds data nobody can regenerate: reports, votes, cloud configs, playtime, plugin links, user systems, admin decisions and the accounts themselves. It is backed up nightly and encrypted (3.0). Everything on R2 is derived. The ~187k per-game files are built by the pipeline from Supabase, ProtonDB and Steam, and a full pipeline run rebuilds them. The costly derived piece is the ProtonDB probe cache, because rebuilding it cold means re-probing every game into Steam and ProtonDB rate limits. Its working copy is in R2 state (`_state/pipeline-state/`, #171, #396), and every nightly also attaches it to the `nightly-backup` release as `protondb-probe-cache.json.gz`, so a copy stays on GitHub, off Cloudflare. The `nightly-backup` release asset is a copy of the per-game `data/` tree, also off Cloudflare (#393).

So a restore puts the database back first (3.0), then lets the pipeline regenerate the rest, using the R2 snapshot (3.3a) only to skip the wait (#384).

## Phase 1 - what exists

### Git repos

| Repo | Contains | Public |
|---|---|---|
| `mdeguzis/proton-pulse-web` | Main app source, edge fn source, pipeline scripts, CI workflows | Yes |
| `mdeguzis/proton-pulse-web-staging` | Retired GitHub Pages staging. Nothing pushes to it since #396; not needed for a restore | Yes |
| `mdeguzis/proton-pulse-web.wiki` | Public wiki (this page lives here) | Yes |
| `mdeguzis/proton-pulse-data-backup` | Weekly + build-triggered exports of user_configs and author_avatars (owner ids HMAC-pseudonymized), the schema, and a gh-pages snapshot. Not a restorable database backup; see 3.0 | Yes |
| `mdeguzis/decky-proton-pulse` | Companion Decky plugin source | Yes |
| `mdeguzis/decky-proton-pulse.wiki` | Plugin wiki | Yes |
| `mdeguzis/condenser-proton-pulse` | Condenser port of the plugin | Yes |
| `mdeguzis/claude-configs` | Private repo of Claude memory + rule backups | Private |

### Live infrastructure

- Domain: `proton-pulse.com` (through Cloudflare).
- Site: `https://www.proton-pulse.com` served directly from Cloudflare Pages project `proton-pulse-web` (post-#362).
- Staging: `https://staging.proton-pulse.com` served from Cloudflare Pages project `proton-pulse-web-staging`.
- Per-game data (prod): R2 bucket `proton-pulse-data` bound to `https://data.proton-pulse.com` (public GET, CORS open).
- Per-game data (staging): R2 bucket `proton-pulse-data-staging` bound to `https://staging-data.proton-pulse.com` (post-#380 -- staging can no longer overwrite prod).
- Backups: R2 bucket `proton-pulse-data-backups`. Holds the encrypted nightly database backup under `db/` (#580). Its old public domain `https://backups.proton-pulse.com` still serves a July 2026 data snapshot from the retired #381 job and should be detached; the backup job refuses to leave a database copy where that domain can serve it. Per-game data snapshots moved to the `nightly-backup` GitHub release in #393.
- Edge worker: `pp-edge-status` on Cloudflare Workers, powers the status page probe.
- Secrets involved in all of the above (the two-token Cloudflare split, R2 scope): see the Cloudflare Pages + R2 section of [[Secrets-and-Environment]].
- Supabase project: **`ilsgdshkaocrmibwdezk`** (URL `https://ilsgdshkaocrmibwdezk.supabase.co`).
- Discord server: check pinned invite `https://discord.gg/3XskyBRswp`. See [Site Status Page](Site-Status-Page) for the incident + announcement webhooks.
- The `gh-pages` branch is retired (#396). No workflow reads or writes it and there is no GitHub Pages rollback. The `mdeguzis/proton-pulse-web-staging` repo is retired and not part of any path.

### Security scanner + moderation infrastructure

Non-obvious pieces that live in `.github/workflows/` and need to keep working after a restore:

| File | Purpose | Where it fails visibly |
|---|---|---|
| `.github/workflows/semgrep.yml` | Static analysis (TypeScript, OWASP, security-audit rulepacks) on every push + PR | PR checks show `semgrep/ci` red |
| `.github/workflows/sbom.yml` | Syft SBOM + Grype vulnerability scan, uploads CycloneDX artifact | PR checks show `sbom + grype` red |
| `.grype.yaml` | Ignore rules: drop `go-module` + `github-action` findings (vendored inside the `supabase` npm CLI, not our runtime) | Removing this file re-floods Grype with 300+ false positives |
| `.github/workflows/restore-drill-reminder.yml` | Quarterly cron opens the drill checklist issue | No drill issue on 1st of Jan/Apr/Jul/Oct |
| `.github/workflows/security-monitor.yml` + `.github/scripts/security-monitor.mjs` | Hourly Supabase log check: auth spikes, 5xx rates, RLS denials, aggregate + per-IP 429s | New issues stop appearing when a real event lands |
| `.github/workflows/backup-r2-snapshot.yml` + `scripts/backup-r2-snapshot.sh` | Daily 05:00 UTC tarball of `proton-pulse-data` -> `proton-pulse-data-backups` bucket. Populates `latest.tar.gz` + `snapshots/YYYY-MM-DD.tar.gz` (#381). | No new `latest.tar.gz` visible at `https://backups.proton-pulse.com/latest.tar.gz` |
| `scripts/restore-r2-from-snapshot.sh` | Companion restore helper. Not a workflow -- run locally or in an ad-hoc job. See Phase 3.3a. |

Content moderation lives in a sibling repo:

| File | Purpose |
|---|---|
| `proton-pulse-data/.github/workflows/content-moderation.yml` | Every 4h + daily deep scan, calls the script below |
| `proton-pulse-data/.github/scripts/moderate-content.mjs` | Two-layer scan (wordlist + OpenAI) on `user_configs`, plus aux scans on `user_proton_configs.app_name`, `user_systems.label`, `user_systems.sysinfo_text`, `flagged_reports.reason_text`. Aux hits open GH issues labeled `content-moderation-review` + `security` (rate-limited to 10 issues per run) |

The `content-moderation-review` label must exist in the target repo (`mdeguzis/proton-pulse-web`) or issue creation will 422. Recreate with:

```bash
gh label create content-moderation-review --repo mdeguzis/proton-pulse-web \
  --color d73a4a --description "Aux moderation scan flagged a row -- admin triage needed"
```

### Edge functions (all under `supabase/functions/<name>/index.ts`)

- `image-refetch`
- `plugin-link-complete`, `plugin-link-remove`, `plugin-link-start`, `plugin-link-status`, `plugin-link-unlink`, `plugin-links-list`
- `protondb-summary`
- `public-steam-profile` (anonymous, powers `/lookup` -- reads Steam profile URL / SteamID + owned games via Steam Web API using `STEAM_API_KEY`)
- `steam-appdetails`, `steam-callback`, `steam-depot-info`, `steam-explore`, `steam-library-lookup`, `steam-news`
- `sync-steam-library`
- `sync-steam-wishlist`
- `user-system-upload`

### GitHub Actions secrets (in `mdeguzis/proton-pulse-web`)

The full secret-by-secret table (name, where to get the value, which repo/settings location it goes in, and what consumes it) lives on one canonical page so it can't drift out of sync. Do not duplicate it here:

**[[Secrets-and-Environment]]** -- every secret across all three locations:

- Supabase edge-function secrets (`STEAM_API_KEY`, `SGDB_API_KEY`, `SITE_URL`, ...).
- GitHub Actions secrets on `mdeguzis/proton-pulse-web`, grouped by use: deploy + pipeline, **Cloudflare Pages + R2** (`CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`), CI + backups, and Discord webhooks.

Read the Cloudflare Pages + R2 section carefully: the `cfat_` API token (`CLOUDFLARE_API_TOKEN`, for `wrangler pages deploy`) and the R2 S3 key pair (`R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY`, for `aws s3 sync`) are two different credentials and are not interchangeable. The R2 token must be scoped to all three buckets. The daily R2 Canary workflow verifies this.

`scripts/restore.py`'s `REQUIRED_SECRETS` is the machine-checked list -- `tests/test_restore.py` fails if a workflow uses a secret the list does not carry, so trust the script over any hand-written list here. Additions worth calling out:

- `PCGAMINGWIKI_BOT_USER` / `PCGAMINGWIKI_BOT_PASS` (#387): recreate at `https://www.pcgamingwiki.com/wiki/Special:BotPasswords` while signed in to the owner's SSO account. Bot name `proton-pulse`, **Basic rights only**, default IP ranges. The login name is the full `ProfessorKaos64@proton-pulse` form; the password is the generated token, not the account password.
- `VT_API_KEY` (#378 + attachment scanner): from `https://www.virustotal.com/gui/my-apikey`. Enables the moderation URL-reputation layer and issue-attachment scanning; both degrade gracefully without it.
- `DISCORD_ANNOUNCE_WEBHOOK`, `SEMGREP_APP_TOKEN`, `CLOUDFLARE_*`, `R2_*`: were used by workflows but missing from the tracked list until 2026-07-23; now enforced by the test.

## Phase 2 - rebuild from zero

Assume you have the code repo cloned and the backup repo cloned side by side.

### 2.1 Fresh Supabase project

1. In the Supabase console, create a new project. Region should match latency needs (US East is what we used).
2. Note the project ref (from the URL). It replaces `ilsgdshkaocrmibwdezk` everywhere below.
3. Copy the anon key, service role key, project URL. These become the new secrets.
4. Run every migration under `supabase/migrations/` in order via the Management API:

```bash
source ~/.supabase
export SUPABASE_PROJECT_REF=<new-ref>
for f in supabase/migrations/*.sql; do
  echo "applying $f"
  SQL=$(cat "$f")
  curl -s -X POST "https://api.supabase.com/v1/projects/${SUPABASE_PROJECT_REF}/database/query" \
    -H "Authorization: Bearer $SUPABASE_TOKEN" \
    -H "Content-Type: application/json" \
    -d "{\"query\": $(echo "$SQL" | python3 -c 'import json,sys; print(json.dumps(sys.stdin.read()))')}"
done
```

5. Deploy every edge function:

```bash
export SUPABASE_ACCESS_TOKEN=$SUPABASE_TOKEN
for fn in supabase/functions/*/; do
  slug=$(basename "$fn")
  [ "$slug" = "_shared" ] && continue
  supabase functions deploy "$slug" --project-ref "$SUPABASE_PROJECT_REF"
done
```

6. In Supabase console -> Edge Functions -> Secrets, add: `STEAM_API_KEY`, `SGDB_API_KEY`, `OPENAI_API_KEY`. See [Secrets and Environment](Secrets-and-Environment) for the current names each fn expects.

### 2.2 Fresh GitHub secrets

Populate every secret from the Phase 1 table into `mdeguzis/proton-pulse-web` -> Settings -> Secrets and variables -> Actions. Also copy `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, and `OPENAI_API_KEY` into `mdeguzis/proton-pulse-data` -> Settings -> Secrets so the content moderation workflow can run.

Recreate the `content-moderation-review` label in `mdeguzis/proton-pulse-web` (see the Security scanner + moderation infrastructure section above for the `gh label create` command). Without the label, the aux moderation scanner cannot open issues.

### 2.3 Domain + DNS + Pages (Cloudflare Pages, post-#362)

1. Ensure `proton-pulse.com` is on Cloudflare.
2. Create two Cloudflare Pages projects in the CF dashboard:
   - `proton-pulse-web-staging` (custom domain: `staging.proton-pulse.com`)
   - `proton-pulse-web` (custom domain: `www.proton-pulse.com`)
3. Create **three** R2 buckets and bind a custom domain to each (CORS: allow GET from any origin on all three):
   - `proton-pulse-data`          -> `data.proton-pulse.com`          (prod live data)
   - `proton-pulse-data-staging`  -> `staging-data.proton-pulse.com`  (staging live data, #380)
   - `proton-pulse-data-backups`  -> `backups.proton-pulse.com`       (tarball snapshots, #381)
4. In the Cloudflare API Tokens dashboard, create a token with these permissions:
   - Cloudflare Pages: Edit (both accounts)
   - Workers Scripts: Write + Read (entire account)
   - Account Settings: Read (wrangler probes `/accounts` before every deploy; without this the deploy fails with error code 9109)
   - R2 Storage Bucket Item: Write on **all three buckets** (or "all buckets" scope)
5. Add the token as GitHub Actions secret `CLOUDFLARE_API_TOKEN`. Also add `CLOUDFLARE_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` (R2 credentials come from the CF R2 dashboard, NOT the API token). The R2 access key needs read on `proton-pulse-data` + write on all three buckets so the backup workflow can read prod and write to the backups bucket.
6. Add the Supabase edge fn secret `STAGING_URL=https://staging.proton-pulse.com` so Steam OAuth callbacks from staging land back on staging instead of prod. `SITE_URL` stays as `https://www.proton-pulse.com` (see the `project_supabase_site_url.md` memory).
7. Update the CF Worker `pp-edge-status`'s `ALLOWED_ORIGINS` array in `workers/edge-status/index.js` if any origin has changed; deploy via `make deploy-worker`.
8. First push to `main` triggers `publish-shell.yml`, which deploys the shell to CF Pages.

### 2.3.1 Rollback path (GitHub Pages): retired

There is none since #396. See [Rollback to GitHub Pages (retired)](Web-Deploy-Workflow#rollback-to-github-pages-retired) for what bringing it back would take.

Two state files no longer have a gh-pages fallback, so a fresh bucket needs them restored before the first nightly:
- `_state/data-snapshot.tar.zst`: without it finalize stops with "refusing to build on an empty base". Rebuild it from the `nightly-backup` release: extract the data tarball, then `bash scripts/data-snapshot.sh push <dir>` with the R2 env set.
- `_state/cert-history.json`: without it cert-monitor stops rather than start a new series. Restore a saved copy with `bash scripts/r2-state.sh put`, or dispatch once with `CERT_HISTORY_START_FRESH=1` to accept a new history.

### 2.4 Rebuild pipeline state

The initial CF Pages deploy needs data. Dispatch the full pipeline (deploys to CF Pages by default post-#362):

```bash
gh workflow run update-data.yml --repo mdeguzis/proton-pulse-web
gh run watch --repo mdeguzis/proton-pulse-web
```

For the R2 bucket, the first pipeline run syncs all ~187k per-game data files. Wall time ~30 min for the sync alone (~90-120 min after a fresh R2 key rotation because aws s3 sync uploads the full baseline; steady-state delta is a few hundred objects).

If R2 syncs but Pages deploy fails with `Authentication error 10000` + `Invalid access token 9109`, the CF token is missing **Account Settings Read**. See Phase 1 secret table.

If R2 sync itself fails on `ServiceUnavailable ... Reduce your concurrent request rate for the same object`, you hit R2's per-object rate limit. `scripts/publish-cloudflare.sh` runs with `AWS_MAX_ATTEMPTS=6 AWS_RETRY_MODE=adaptive` + `default.s3.max_concurrent_requests=4` (issue #379) so a fresh key + adaptive backoff should ride through it. If it happens anyway, redispatching finalize is usually enough -- the failed objects retry on the next sync.

### 2.4.1 Force-cancelling a stuck deploy

If a Build Site Data run stays in `in_progress` for over 30 min AFTER a `gh run cancel`, the runner-side `aws s3 sync` isn't responding to SIGTERM. Force-cancel via the GitHub UI: Actions -> the run -> three-dot menu (top-right) -> **Cancel workflow**. That releases the concurrency lock so a redispatched run can start. `gh` CLI has no equivalent force-cancel today.

## Phase 3 - data import

### 3.0 Database restore from the encrypted backup (#580)

This is the backup that brings the database back. `backup-db.yml` runs nightly at 04:30 UTC. It dumps every table in `public` (except `search_index`, which finalize rebuilds) plus `auth.users` and `auth.identities` through the Management API. The dump is encrypted to an age public key and stored as `db/db-<timestamp>.tar.gz.age` in the `proton-pulse-data-backups` R2 bucket, with `db/latest.tar.gz.age` pointing at the newest. The job keeps 30 days, and never fewer than the newest 7.

CI only has the public key (repo variable `BACKUP_AGE_RECIPIENT`). The private key is held offline by the owner. Without it nobody can read these backups, including whoever restores them, so a handoff has to include it.

1. Apply every migration to the new project (2.1 step 4).
2. Download the backup with the R2 credentials:

```bash
aws s3 cp s3://proton-pulse-data-backups/db/latest.tar.gz.age . \
  --endpoint-url "https://${CLOUDFLARE_ACCOUNT_ID}.r2.cloudflarestorage.com"
```

3. Load it. The script checks every table file against the manifest hash before writing anything, loads with triggers and foreign keys off (`session_replication_role = replica`), moves the sequences past the restored ids, and compares row counts at the end. It refuses the prod project ref unless you pass `--allow-prod`.

```bash
SUPABASE_TOKEN=... python3 -m scripts.restore_db --project-ref <new-ref> \
  --backup latest.tar.gz.age --identity ~/.proton-pulse-backup-age.key
```

After a restore everyone signs in again (sessions are not backed up). Avatar image files are not in this backup; `author_avatars` rows are.

The older exports in `mdeguzis/proton-pulse-data-backup` (3.1 and 3.2) hash `client_id` and `proton_pulse_user_id` with `BACKUP_HMAC_SECRET`, so they can't reconnect reports to their owners. Use them only if the encrypted backup is unavailable.

The backup repo has three artifact families under `latest/`:

| File | Contents | Restore path |
|---|---|---|
| `latest-schema.tar.gz` | pg_dump of the schema (tables, RLS, functions, triggers) | Not needed if Phase 2.1 migrations were applied cleanly. Use for drift check only |
| `latest-user_configs.tar.gz` | JSON dump of user_configs (Pulse reports) | `psql \copy` back into Supabase |
| `latest-author_avatars.tar.gz` | Storage bucket dump | Upload via `supabase storage upload` |

### 3.1 user_configs import

```bash
tar xzf latest-user_configs.tar.gz
# yields user_configs.jsonl
export PGPASSWORD=<db-password>
psql -h db.<PROJECT_REF>.supabase.co -U postgres -d postgres \
  -c "\copy user_configs FROM 'user_configs.jsonl' WITH (FORMAT csv)"
```

Adjust FORMAT + column list based on what the dump actually contains -- inspect the first row before running.

### 3.2 author_avatars import

```bash
tar xzf latest-author_avatars.tar.gz
supabase storage cp --project-ref "$SUPABASE_PROJECT_REF" \
  --recursive ./author_avatars/ supabase://author-avatars/
```

### 3.3a Fast restore from R2 tarball snapshot (#381)

Preferred restore path in the CF Pages era. `proton-pulse-data-backups` holds a nightly `snapshots/YYYY-MM-DD.tar.gz` + a `latest.tar.gz` pointer.

**Prod recovery:**

```bash
export CLOUDFLARE_ACCOUNT_ID=...
export R2_ACCESS_KEY_ID=...
export R2_SECRET_ACCESS_KEY=...
TARGET_BUCKET=proton-pulse-data \
  scripts/restore-r2-from-snapshot.sh
```

Runs ~5 min instead of the ~2h full pipeline. `PRUNE=1` forces mirror-exact restore (deletes objects in target that are absent in the snapshot).

**Point-in-time recovery:**

```bash
TARGET_BUCKET=proton-pulse-data \
  SNAPSHOT_NAME=snapshots/2026-07-21.tar.gz \
  scripts/restore-r2-from-snapshot.sh
```

Bounded by the retention window on the backups bucket (default 30d via R2 Object Lifecycle).

**Staging bucket seed** (fresh + empty staging bucket):

```bash
# Defaults target proton-pulse-data-staging + latest.tar.gz
scripts/restore-r2-from-snapshot.sh
```

Same ~5 min. Replaces the old 30-90 min first-sync of a fresh staging bucket.

The nightly R2 snapshot workflow described here was retired in #393. Per-game data is now tarred at the end of each pipeline run and attached to the rolling `nightly-backup` GitHub release (`scripts/backup-to-release.sh`), and `scripts/restore-r2-from-snapshot.sh` pulls from that release. The commands above are the same.

### 3.3b GitHub Pages rollback

The `gh-pages` branch itself is the rollback copy. It is kept, frozen at the pre-#362 layout, and section 2.3.1 switches GitHub Pages back on from it. Nothing needs restoring first.

`backup.yml` used to tar that branch into `latest-site.tar.gz` every run. It only ever held the top-level HTML, JS, CSS and images, and since the cutover it re-saved the same frozen copy, so it was dropped (#31). Older releases in the backup repo still carry it. For the site shell at any deployed version, check out that SHA from this repo. For per-game data, use 3.3a.

## Phase 4 - wiki restore

Each wiki repo is its own git remote. To restore:

```bash
git clone git@github.com:<yourorg>/proton-pulse-web.wiki.git
# copy .md files from an old backup or from a fork
cd proton-pulse-web.wiki
git add -A
git commit -m "Restore wiki"
git push
```

Same pattern for `decky-proton-pulse.wiki.git`.

## Phase 5 - verification checklist

Before declaring recovery done, verify each of these:

- [ ] `/about.html` shows the version and short SHA you expected.
- [ ] `/data/570/index.json` returns a real ProtonDB report list.
- [ ] Steam sign-in from `/profile.html` completes and lands on the profile page.
- [ ] `/admin.html` recognises the seed admin uuid you inserted into the `admins` table.
- [ ] File a test issue with the `incident` label -> Discord `#announcements` receives a message.
- [ ] `/status.html` loads and shows every edge function green.
- [ ] Submit a dummy report through the plugin or `/submit.html`, approve it in admin, confirm it shows up on the game page.
- [ ] Open any PR -- CI shows `semgrep/ci` and `sbom + grype` green.
- [ ] SBOM artifact appears on the PR run: Actions -> the sbom+grype job -> Artifacts panel has `sbom-cyclonedx` + `grype-sarif`.
- [ ] Content moderation workflow (`proton-pulse-data`) runs on schedule and its summary shows all four aux tables were scanned (0 hits acceptable, the count row is what matters).
- [ ] `content-moderation-review` label exists in `mdeguzis/proton-pulse-web` (`gh label list --repo mdeguzis/proton-pulse-web | grep content-moderation-review`).

## Phase 6 - ownership handoff

If the domain, Supabase project, Cloudflare zone, and Discord server are being transferred (not recreated), do all of these:

1. Discord: Server Settings -> Members -> transfer ownership. Requires 2FA on the new account.
2. Supabase: console -> Organization -> add new owner -> demote current owner. Free tier only allows one owner per org, so may require moving the project to a new org.
3. Cloudflare: DNS zone -> Members -> add new member as Administrator, verify DNS still resolves, then remove the old member.
4. Domain: registrar transfer (auth code + 5-day window).
5. GitHub: repo settings -> Manage access -> add new maintainer, wait for accept, then transfer ownership under Settings -> Danger Zone.
6. Cycle every PAT that the previous maintainer's account issued: `SUPABASE_TOKEN`, `BACKUP_REPO_TOKEN`, `GITHUB_TOKEN` shows up as `GITHUB_TOKEN` in Actions so that's free.

## Zero-downtime secret rotation

Rotating any long-lived secret should be a two-write:

1. Add the new value under a temporary secret name (e.g. `SUPABASE_TOKEN_NEW`).
2. Deploy code that reads both `SUPABASE_TOKEN` and `SUPABASE_TOKEN_NEW`, preferring the new one.
3. Trigger every workflow that uses the secret and confirm.
4. Rename `SUPABASE_TOKEN_NEW` -> `SUPABASE_TOKEN`, remove the compat code, redeploy.

## Related pages

- [Web Deploy Workflow](Web-Deploy-Workflow) - normal staging + prod flow
- [Secrets and Environment](Secrets-and-Environment) - detailed secret-by-secret notes
- [Data Pipeline](Data-Pipeline) - what the CI pipeline actually does
- [Site Status Page](Site-Status-Page) - live health of every edge fn
- [Security Guardrails](Security-Guardrails) - what every scanner is for + how to add a new one
- [Content Moderation](Content-Moderation) - primary + aux scan tables and the review flow
