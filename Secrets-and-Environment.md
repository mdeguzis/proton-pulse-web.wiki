# Secrets and Environment

Every secret this project uses, where it lives, what it's for, and how to (re-)provision it. If you spin up a fresh clone, a new maintainer, or rotate a compromised credential, this is the checklist.

Secrets live in three places:

1. **Supabase edge-function secrets** -- read by Deno edge functions via `Deno.env.get(...)`.
2. **GitHub repository secrets on `mdeguzis/proton-pulse-web`** -- read by GitHub Actions workflows via `secrets.NAME`.
3. **GitHub repository secrets on `mdeguzis/proton-pulse-web-staging`** -- one PAT so the main-repo workflow can push shell files there.

Nothing sensitive is ever stored in the codebase or in memory. If you find a value hardcoded, treat it as a bug and rotate.

---

## Supabase edge-function secrets

Managed via the Supabase CLI or dashboard. The project ref is `ilsgdshkaocrmibwdezk`.

Set with:

```bash
supabase secrets set NAME=value --project-ref ilsgdshkaocrmibwdezk
```

List with:

```bash
supabase secrets list --project-ref ilsgdshkaocrmibwdezk
```

| Secret | Where to get it | Used by |
|---|---|---|
| `STEAM_API_KEY` | https://steamcommunity.com/dev/apikey (domain: `proton-pulse.com`) | `steam-callback` (OpenID login), `sync-steam-library` (owned games sync), `steam-library-lookup` (admin API Explorer) |
| `SGDB_API_KEY` | https://www.steamgriddb.com/profile/preferences/api | `image-refetch` (SteamGridDB box-art fallback) |
| `SITE_URL` | `https://www.proton-pulse.com` | `steam-callback` (OAuth redirect target) |
| `STAGING_URL` | `https://mdeguzis.github.io/proton-pulse-web-staging` | `steam-callback` (staging redirect when linked via `?staging=1`) |
| `SUPABASE_URL` | Built-in -- injected automatically by the Supabase runtime | Every edge fn |
| `SUPABASE_ANON_KEY` | Built-in -- injected automatically | Every edge fn using `createRequestAuthClient` |
| `SUPABASE_SERVICE_ROLE_KEY` | Built-in -- injected automatically | `image-refetch` (bucket writes), `steam-callback` (user creation) |

Rule: reuse an existing secret name before inventing a new one. When adding an edge fn that needs the Steam Web API key, read `STEAM_API_KEY` -- not `STEAM_WEB_API_KEY`, not `STEAMWORKS_KEY`. The list above is the canonical vocabulary.

---

## GitHub Actions secrets on `mdeguzis/proton-pulse-web`

Set at https://github.com/mdeguzis/proton-pulse-web/settings/secrets/actions or with:

```bash
gh secret set NAME --repo mdeguzis/proton-pulse-web
```

### Deploy + data pipeline (`update-data.yml`, `gh-pages` publishing)

| Secret | Purpose | Notes |
|---|---|---|
| `STAGING_DEPLOY_TOKEN` | Push shell files to `mdeguzis/proton-pulse-web-staging` from the main-repo workflow | Fine-grained PAT scoped to `proton-pulse-web-staging`, Contents: Read and write |
| `SUPABASE_URL` | REST base URL used by pipeline scripts to fetch Pulse rows | Same value as the edge-fn built-in |
| `SUPABASE_ANON_KEY` | Anon key for the pipeline's Supabase reads | Same value as the edge-fn built-in |
| `SUPABASE_SERVICE_ROLE_KEY` | Service-role key for pipeline writes (e.g. `data-versions.json` bookkeeping) | Sensitive -- rotate immediately if leaked |
| `SUPABASE_TOKEN` | Personal access token for the Management API: deploy-functions pushes edge fn code with it, migrations run through it, and `backup-db.yml` dumps the database with it (#580) | From https://supabase.com/dashboard/account/tokens, no expiry |

The Supabase Canary workflow (`supabase-canary.yml`, daily at 08:00 UTC, also `make supabase-canary`) proves these keep working: the anon key reads and a bogus key gets 401, an anon RPC answers, the service-role key reads `admins` rows that anon is filtered out of, and `SUPABASE_TOKEN` reads the project as ACTIVE_HEALTHY while a bogus token gets 401 (#383). A failure posts to #builds through Discord CI Status.
| `STEAM_API_KEY` | Some pipeline steps hit `api.steampowered.com` directly (e.g. Steam catalog fetches) | Same value as the Supabase secret; keep in sync |
| `SGDB_API_KEY` | Nightly box-art enrichment | Same value as the Supabase secret |
| `OPENAI_API_KEY` | `content-moderation.yml` runs a moderation pass on flagged phrases | Optional -- workflow degrades to rule-based when unset |
| `VT_API_KEY` | `scan-issue-attachments.yml` hash-lookups suspicious attachments against VirusTotal (#228, see [[Security-Guardrails]]) | Optional -- free tier gives 500 lookups/day. Register at https://www.virustotal.com/gui/join-us. When unset, the scanner still applies extension-only policy |

### Cloudflare Pages + R2 (post-#362 hosting)

The site shell is deployed to Cloudflare Pages and the ~187k per-game data files live in Cloudflare R2 (served at `data.proton-pulse.com`). There are **two different Cloudflare credentials and they are not interchangeable** -- confusing them wastes hours, so this is spelled out:

- The **`cfat_...` API token** (`CLOUDFLARE_API_TOKEN`) is used by `wrangler` (Pages deploys, plus any wrangler-side Workers/R2 ops). It is NOT what the bulk data sync uses.
- The **R2 S3 access key + secret** (`R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY`) are the S3-style credentials `aws s3 sync` uses to push the ~187k data files. Rotating these does NOT rotate `CLOUDFLARE_API_TOKEN`, and rotating the API token does NOT rotate these -- they are wholly separate credentials at separate sources.

| Secret | Where to get it | Used by |
|---|---|---|
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare dashboard, account home (right sidebar on any Pages or Workers page) or R2 overview. This is the account ID, not a token. | Builds the R2 S3 endpoint `https://<id>.r2.cloudflarestorage.com` in `scripts/publish-cloudflare.sh`, `scripts/r2-canary.sh`, `scripts/backup-r2-snapshot.sh`, `scripts/restore-r2-from-snapshot.sh` |
| `CLOUDFLARE_API_TOKEN` | Cloudflare dashboard, My Profile, API Tokens -- a `cfat_...` token. Permissions: Cloudflare Pages: Edit, Workers Scripts: Write, R2 Bucket Item: Write on `proton-pulse-data`, and **Account Settings: Read**. The Account Settings: Read is non-obvious but required -- wrangler probes `/accounts` before every deploy, and without it the deploy fails with code 9109 "Invalid access token". | `wrangler pages deploy` (the Pages shell deploy step in `update-data.yml`). NOT the bulk data sync. |
| `R2_ACCESS_KEY_ID` | Cloudflare dashboard, R2, Manage R2 API Tokens -- create a token with Object Read and Write on ALL buckets. Completely separate from `CLOUDFLARE_API_TOKEN`: this is an S3-style access key ID, not the API token. | `aws s3 sync` in `publish-cloudflare.sh`, `r2-canary.sh`, backup + restore scripts |
| `R2_SECRET_ACCESS_KEY` | Shown once when the R2 API token above is created -- store it immediately | Pairs with `R2_ACCESS_KEY_ID` |

Scope gotcha (the #380 bucket split): the R2 API token must cover **all three** buckets -- `proton-pulse-data`, `proton-pulse-data-staging`, `proton-pulse-data-backups`. A token scoped to a subset returns `AccessDenied` on `ListObjectsV2` for the buckets it can't see, which surfaces ~40 min into a real sync rather than up front. The daily **R2 Canary** workflow (`r2-canary.yml` -> `scripts/r2-canary.sh`) exists to catch exactly this in seconds: it does put/list/get/delete against every bucket and fails to #builds if any op is denied. Run it on demand after any R2 key roll or bucket change: `gh workflow run r2-canary.yml --repo mdeguzis/proton-pulse-web` (or `make r2-canary` locally, which sources `~/.cloudflare`).

### CI + backups

| Secret | Purpose | Notes |
|---|---|---|
| `CODECOV_TOKEN` | Upload Jest + pytest coverage from `ci.yml` to Codecov | Not required for CI to pass -- coverage upload is best-effort |
| `BACKUP_REPO_TOKEN` | `backup.yml` uses this to push its exports to `mdeguzis/proton-pulse-data-backup` (a public repo; ids are pseudonymized) | Fine-grained PAT on the backup repo, Contents: RW |
| `BACKUP_HMAC_SECRET` | Key `backup.yml` uses to pseudonymize `client_id` and `proton_pulse_user_id` in its public export. It does not sign anything | Any random 32+ byte string |
| `BACKUP_AGE_RECIPIENT` (repo **variable**, not a secret) | Public age key `backup-db.yml` encrypts the nightly database backup to (#580). The matching private key is kept offline by the owner and is the only way to read a backup | `age-keygen -o key.txt`, then `age-keygen -y key.txt` |

### Discord webhooks

Discord webhook URLs are treated as secrets so we can rotate them without editing workflows. Each of these is the full webhook URL, including the token portion.

| Secret | Channel purpose |
|---|---|
| `DISCORD_WEBHOOK_BUILDS` | CI success / failure notifications |
| `DISCORD_WEBHOOK_ISSUES` | New issue + issue-comment mentions |
| `DISCORD_WEBHOOK_PULL_REQUESTS` | PR opened / merged pings |
| `DISCORD_WEBHOOK_RELEASES` | Release-published announcements |
| `DISCORD_WEBHOOK_BACKUPS` | Nightly backup success + digest |

If a webhook is leaked, revoke it in the Discord server settings and set the new URL under the same secret name. The workflows don't need to change.

Each `discord-*.yml` workflow posts with `curl -sS --fail-with-body --retry 3`, so a deleted or rotated webhook fails the run, and the log shows Discord's reason (usually `Unknown Webhook`). Before #584 they used a bare `curl -s`. A dead webhook got a 404 and the run still passed, which is how the releases webhook stayed dead for three months. `tests/discordWorkflows.test.js` keeps every webhook call strict.

### Canaries

Every secret has a daily check that it still works, so a rotated or deleted one shows up the next morning instead of in the middle of a deploy (#383, #384). Each failure posts to #builds through Discord CI Status, and GitHub emails the owner about any failed scheduled run.

| Workflow | Daily (UTC) | Covers |
|---|---|---|
| `r2-canary.yml` | 07:00 | `R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` put, list, get and delete on all three buckets |
| `supabase-canary.yml` | 08:00 | anon key, service-role key (must read rows RLS hides from anon), `SUPABASE_TOKEN` |
| `secrets-canary.yml` | 08:30 | `CLOUDFLARE_API_TOKEN` (reads the Pages project), every Discord webhook (a GET, nothing is posted), `STEAM_API_KEY`, `SGDB_API_KEY`, `STAGING_DEPLOY_TOKEN` and `BACKUP_REPO_TOKEN` (read their repos), plus `OPENAI_API_KEY` and `VT_API_KEY` when set |

In CI the secrets canary runs with `REQUIRE_ALL=1`, so a missing required secret fails it. The GitHub PAT checks prove the token is alive and can read its repo; write access can't be checked without writing. Run any of them locally with `make r2-canary`, `make supabase-canary` or `make secrets-canary`. Local runs skip whatever isn't in your environment.

A new secret ships with a line in one of these scripts.

### Built-in

`GITHUB_TOKEN` is injected automatically by GitHub Actions -- do not set it manually. It's scoped to the repo it runs in.

---

## GitHub Actions secrets on `mdeguzis/proton-pulse-web-staging`

The staging repo has no workflows of its own -- everything is pushed to `gh-pages` from the main-repo workflow using `STAGING_DEPLOY_TOKEN`. No secrets need to be set on the staging repo itself.

---

## Local development

The site + pipeline are designed to work without any local secrets:

- `make serve` reads only public data from the production origin.
- `make test-js` and `make test-py` don't need network.
- `make pre-push` runs a headless smoke test against a local staged copy -- no secrets.

If you want to run a pipeline step that hits Supabase or Steam directly (rare), export the same env vars the workflow uses:

```bash
export SUPABASE_URL=https://ilsgdshkaocrmibwdezk.supabase.co
export SUPABASE_ANON_KEY=<from dashboard>
export STEAM_API_KEY=<from dashboard>
```

`.env` files are gitignored so a stray file cannot leak into a commit.

---

## Rotation checklist

When rotating a shared secret (Steam / SGDB / OpenAI / Supabase service role):

1. Generate the new value at the source (Steam dev page, SGDB profile, Supabase dashboard).
2. Set the new value under the **same secret name** in every location listed above:
   - Supabase edge-function secrets (if applicable).
   - `mdeguzis/proton-pulse-web` repo secrets (if applicable).
3. Redeploy the edge functions if the secret is server-side (`git push` a no-op change touching any `supabase/functions/**` file, or trigger `deploy-functions.yml` via workflow_dispatch).
4. Trigger `update-data.yml` with `staging_only=true` to confirm the pipeline still runs cleanly.
5. Revoke the old value at the source once you confirm nothing depends on it.

---

## Related pages

- [[Web-Deploy-Workflow]] -- staging + prod deploy mechanics
- [[Data-Pipeline]] -- what the pipeline reads / writes
- [[Steam-Auth-Flow]] -- how `STEAM_API_KEY` is used during login
- [[Store-APIs-and-Images]] -- how `SGDB_API_KEY` is used by `image-refetch`
