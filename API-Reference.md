# API Reference

Supabase REST endpoints used by the proton-pulse-web site and the decky-proton-pulse plugin. For plugin-only APIs (Python callables, Steam CEF), see the [decky-proton-pulse wiki](https://github.com/mdeguzis/decky-proton-pulse/wiki/API-Reference).

---

## Supabase REST API

**Base URL:** `https://ilsgdshkaocrmibwdezk.supabase.co/rest/v1`  
**Anon key:** `sb_publishable_3Oqhm4JneafJNQw9BuUaxw_L9qZa-5V` (safe to embed in client)

All requests carry:
```
apikey: <anon key>
Authorization: Bearer <anon key>   (or Bearer <session.access_token> for authenticated web requests)
```

---

### `user_configs` — Pulse native reports (web)

One row per `client_id + app_id`. Source of truth for reports submitted via the web app.

#### GET — fetch reports for a game
```
GET /user_configs
  ?app_id=eq.{appId}
  &select=id,client_id,app_id,title,cpu,gpu,gpu_driver,gpu_vendor,ram,os,kernel,
          proton_version,rating,duration,notes,vram_mb,created_at,source
  &order=created_at.desc
```
Used by: `app.js → fetchNativeReports()`

#### GET — report count (home stat)
```
GET /user_configs?select=count
Headers: Prefer: count=exact
```
Used by: `index.js → loadPulseStats()`

#### POST — submit / upsert report
```
POST /user_configs?on_conflict=client_id,app_id
Headers: Prefer: resolution=merge-duplicates,return=minimal
         Authorization: Bearer {session.access_token}
Body: {
  client_id, app_id, title,
  cpu, gpu, gpu_driver, gpu_vendor, ram, os, kernel,
  proton_version, duration, rating, notes, launch_options,
  enabled_vars, confidence_score, source, vram_mb
}
```
Used by: `app.js → submitReport()` (web, authenticated)  
Used by: `src/lib/userConfigs.ts → submitUserConfig()` (plugin, adds `cpu_cores`, `display_resolution`, `steam_deck_model`)

#### PATCH — user unpublishes / republishes own report (#408)
```
PATCH /user_configs?id=eq.{reportId}
Body: {"is_hidden": true}    # unpublish (hide from public reads)
Body: {"is_hidden": false}   # republish
```
Unpublish never deletes. RLS ("public read non-hidden configs") excludes hidden rows from every public read; the owner still sees them on the profile page, badged Unpublished, with an in-place Publish button. Web reports have no cloud-sync twin, so a DELETE here would be unrecoverable.
Used by: `js/profile/api/configs.js → unpublishReport() / republishReport()`

#### DELETE — user deletes own report (profile page only)
```
DELETE /user_configs
  ?client_id=eq.{clientId}&app_id=eq.{appId}
Headers: x-client-id: {clientId}
```
Used by: `js/profile/api/configs.js → deleteMyReportsEverywhere()`, `src/lib/userConfigs.ts → deleteMyReport()`. The game page no longer offers Delete (#405).

---

### `user_proton_configs` — plugin-synced configs

One row per `voter_id + app_id`. Stores the full `TrackedConfig` JSON blob.

#### GET — home page recent configs
```
GET /user_proton_configs
  ?select=id,voter_id,app_id,app_name,config,updated_at
  &order=updated_at.desc
```
Used by: `app.js → renderHomePage()`

#### GET — search configs
```
GET /user_proton_configs
  ?select=id,voter_id,app_id,app_name,config,updated_at
  &order=updated_at.desc&limit=60
  &or=(app_id.eq.{q},app_name.ilike.*{q}*)   // numeric query
  &app_name=ilike.*{q}*                        // text query
```
Used by: `app.js → fetchMatchingPulseConfigs()`

#### GET — configs for a specific game
```
GET /user_proton_configs
  ?app_id=eq.{appId}
  &select=id,voter_id,app_id,app_name,config,updated_at
  &order=updated_at.desc
```
Used by: `app.js → fetchSupabase()`

#### GET — fetch own configs (plugin)
```
GET /user_proton_configs
  ?select=voter_id,app_id,app_name,config,updated_at
  &voter_id=eq.{voterId}
```
Used by: `src/lib/cloudSync.ts → fetchCloudConfigs()`

#### GET — check cloud backup exists (plugin)
```
GET /user_proton_configs
  ?select=app_id&voter_id=eq.{voterId}&limit=1
Headers: Range: 0-0
```
Used by: `src/lib/cloudSync.ts → checkHasCloudBackup()`

#### POST — push / upsert config (plugin)
```
POST /user_proton_configs?on_conflict=voter_id,app_id
Headers: Prefer: resolution=merge-duplicates,return=minimal
Body: { voter_id, app_id, app_name, config: TrackedConfig, updated_at }
```
Used by: `src/lib/cloudSync.ts → pushConfig()`

#### DELETE — user deletes own config
```
DELETE /user_proton_configs
  ?voter_id=eq.{voterId}&app_id=eq.{cfgAppId}
Headers: x-client-id: {voterId}
```
Used by: `app.js` delete-cfg-btn

---

### `report_votes` — per-user votes on reports/configs

One row per `voter_id + app_id + report_key`.

`report_key` format:
- Reports: `{timestamp}:{gpu.slice(0,20)}:{protonVersion.slice(0,15)}`
- Configs: `cfg:{configId}`

#### GET — fetch user's votes for a game
```
GET /report_votes
  ?voter_id=eq.{voterId}&app_id=eq.{appId}
  &select=report_key,vote
```
Used by: `app.js → fetchUserVotes()`

#### GET — fetch single existing vote (plugin)
```
GET /report_votes
  ?select=vote&voter_id=eq.{voterId}&app_id=eq.{appId}&report_key=eq.{reportKey}
Headers: Accept: application/vnd.pgrst.object+json
```
Used by: `src/lib/voting.ts → fetchExistingVote()`

#### POST — create new vote
```
POST /report_votes?on_conflict=voter_id,app_id,report_key
Headers: Prefer: resolution=merge-duplicates,return=minimal
Body: { voter_id, app_id: string, report_key, vote: 1 | -1 }
```
Used by: `app.js → castVote()`, `src/lib/voting.ts → submitVote()`

#### PATCH — change existing vote
```
PATCH /report_votes
  ?voter_id=eq.{voterId}&app_id=eq.{appId}&report_key=eq.{reportKey}
Headers: Prefer: return=minimal
Body: { vote: 1 | -1 }
```
Used by: `app.js → castVote()`, `src/lib/voting.ts → submitVote()`

---

### `report_vote_totals` — aggregated vote counts (read-only view)

#### GET — vote totals for a game
```
GET /report_vote_totals
  ?app_id=eq.{appId}
  &select=report_key,upvotes,downvotes
```
Used by: `app.js → fetchVotes()`, `src/lib/voting.ts → getVoteTotals()`

---

### `user_plugin_settings` — per-user plugin settings backup

One row per `voter_id + plugin_id`.

#### POST — push settings
```
POST /user_plugin_settings?on_conflict=voter_id,plugin_id
Headers: Prefer: resolution=merge-duplicates,return=minimal
Body: { voter_id, plugin_id: "proton-pulse", payload: LocalDataBackupPayload, updated_at }
```
Used by: `src/lib/cloudSync.ts → pushPluginSettings()`

#### GET — fetch settings
```
GET /user_plugin_settings
  ?select=voter_id,plugin_id,payload,updated_at
  &voter_id=eq.{voterId}&plugin_id=eq.proton-pulse&limit=1
Headers: Range: 0-0
```
Used by: `src/lib/cloudSync.ts → fetchCloudPluginSettings()`

---

### `config_playtime` — per-session playtime tracking (plugin)

#### POST — record session start
```
POST /config_playtime
Headers: Prefer: return=representation
Query: ?select=id
Body: {
  voter_id, app_id, config_key, proton_version, source,
  session_start: ISO8601, duration_minutes: 0
}
```

#### PATCH — update session end
```
PATCH /config_playtime?id=eq.{rowId}
Headers: Prefer: return=minimal
Body: { session_end: ISO8601, duration_minutes: number }
```

#### POST — insert completed session (fallback, no row ID)
```
POST /config_playtime
Headers: Prefer: return=minimal
Body: { voter_id, app_id, config_key, proton_version, source,
        session_start, session_end, duration_minutes }
```

Used by: `src/lib/playtime.ts`

---

### `config_playtime_totals` — aggregated playtime (read-only view)

```
GET /config_playtime_totals
  ?app_id=eq.{appId}
  &select=config_key,total_minutes,session_count,unique_players
```
Used by: `src/lib/playtime.ts → getConfigPlaytimeTotals()`

---

### Edge Function: `steam-callback`

**URL:** `https://ilsgdshkaocrmibwdezk.supabase.co/functions/v1/steam-callback`

Handles the Steam OpenID return leg:
1. Verifies the OpenID assertion against `https://steamcommunity.com/openid/login`
2. Fetches the Steam profile from the Steam Web API
3. Uses the **service role key** (server-side only) to upsert a Supabase Auth user keyed by `steam_{steamId}@steam.protonpulse.local`
4. Returns `access_token` + `refresh_token` in the redirect URL fragment

Auth level: service role (never expose this key client-side).

---

### Edge Function: `flightless-benchmark` (#410)

**URL:** `https://ilsgdshkaocrmibwdezk.supabase.co/functions/v1/flightless-benchmark?id=<benchmarkId>`

CORS proxy for FlightlessSomething's per-benchmark stats endpoint (their REST API sends no `Access-Control-Allow-Origin`, so the browser cannot call it from our origin). Same shape as `protondb-summary`:

- Public (`verify_jwt = false`), read-only, per-IP rate-limited.
- Input is a numeric benchmark id only; the upstream is a fixed endpoint map (no arbitrary URL proxying).
- Responses cached a day (`Cache-Control: max-age=86400`) -- benchmark data is immutable once uploaded.
- Used by: the "Show data & graphs" expansion on `game-stats.html` (fetches per-run FPS stats + LTTB-downsampled series at click time, never during page load).

---

### App id remap: pgwiki -> pw_ (#406)

Migration `20260726120000_migrate_pgwiki_ids_to_pw_hash.sql` remapped every stored `pgwiki:<slug>` app_id to its `pw_<hash>` form across 11 tables (`user_configs`, `user_configs_history`, `report_moderation`, `box_art_overrides`, `boxart_confirmed_ok`, `image_load_errors`, `report_votes`, `game_hides`, `user_report_drafts`, `flagged_reports`, `config_playtime`). The hash function lives in the database as `public.pcgw_slug_to_pw_id(slug text)` (pgcrypto, byte-identical to the Python and JS implementations) so stale-client writes can be re-run through the same UPDATEs.

---

## Edge function: `/functions/v1/search-games` (#434)

Full-text search over the `search_index` Postgres table. Wikipedia's OpenSearch model -- server does FTS + adult/delisted gate + store filter and returns ranked hits with hidden-row counts. Replaces the pre-#434 pattern where every client downloaded `search-index.json` (12MB uncompressed) on every page load.

**Endpoint:** `GET https://ilsgdshkaocrmibwdezk.supabase.co/functions/v1/search-games`

**Query params:**

| Param | Type | Default | Notes |
|---|---|---|---|
| `q` | string | required | 1-120 chars. Whitespace-tokenized and passed to `plainto_tsquery('english', ...)`. Numeric queries take the `app_id` prefix path via a `text_pattern_ops` index. |
| `store` | string | `all` | One of `steam`, `gog`, `epic`, `pgwiki`, `all` |
| `include_delisted` | boolean | `false` | When `false`, delisted rows are omitted and counted in `hiddenDelisted` |
| `include_adult` | boolean | `false` | Same shape for Steam adult-content flag |
| `vr` | string | `any` | VR capability filter (#246). `any` no filter, `vr` any VR title, `only` headset required, `flat` playable on a monitor (hides VR-only). Unknown values fall back to `any` rather than 400ing, so an old client passing junk still gets results. |
| `limit` | integer | `24` | Clamped to `[1, 100]` |

**Response shape:**
```json
{
  "results": [
    {
      "appId": "220",
      "title": "Half-Life 2",
      "tier": "gold",
      "source": "steam",
      "protondbCount": 5,
      "pulseCount": 2,
      "releaseYear": 2004,
      "delisted": false,
      "adult": false,
      "replacedBy": null,
      "steamType": "game",
      "trend": "",
      "vr": null
    }
  ],
  "total": 1,
  "hiddenDelisted": 0,
  "hiddenAdult": 0,
  "query": "half life 2",
  "took_ms": 42
}
```

### Browse mode (#437)

Same endpoint, no query. Lets browse grids page the server instead of slicing the 11.8MB `search-index.json` blob client-side. Add `browse=1`:

| Param | Type | Default | Notes |
|---|---|---|---|
| `browse` | boolean | required | `1` or `true` selects browse mode; `q` is ignored |
| `store` | string | `all` | Same set as search |
| `sort` | string | `popular` | One of `popular` (report count desc), `alpha` (title asc), `year` (release year desc, nulls last) |
| `limit` | integer | `24` | Clamped to `[1, 100]` |
| `offset` | integer | `0` | Page offset. Clamped to `>= 0` |
| `include_delisted` / `include_adult` | boolean | `false` | Same gates as search |
| `vr` | string | `any` | Same VR filter as search |

Response is the same row shape plus `total` (the full match count via PostgREST `Prefer: count=exact` on the `Content-Range` header), `offset`, `limit`, and `"mode": "browse"`. Client wrapper: `browseGames({ store, sort, limit, offset, vr })` in `js/app/api/search-games.js`.

### Batch-by-ids mode (#437)

Shaped rows for a known set of app ids, so features that only need tier/title/counts for specific games (library synth, card enrichment) stop downloading the whole index. No adult/delisted gate -- the caller already holds these ids.

| Param | Type | Default | Notes |
|---|---|---|---|
| `ids` | string | required | Comma-separated app ids. Digits-only filter is the injection guard; capped at 500 per call |

Response: `{ results, total, mode: "batch", took_ms }`. Client wrapper: `getGamesByIds([appId, ...])` returns a `Map` keyed by appId string.

Both modes share the search path's rate limit and `verify_jwt = false`. The consumer migration off the blob (#437) is complete: search, the topbar dropdown, the app home, the landing grid, game pages, lookup and library tier charts, game-stats, confidence, box-art title fallbacks, my-reports fallbacks, the admin API explorer, and the submit page all resolve through this edge fn now. The one remaining runtime reader of the full `search-index.json` is the admin box-art tool (`js/admin/components/boxart.js`), which needs the entire catalog at once to compute which games lack art.

**Auth:** `verify_jwt = false`. Public endpoint. Per-IP rate limit (30 req/min per Deno isolate) protects against a single-source scraper.

**Data source:** `search_index` Postgres table populated at the tail end of `scripts/pipeline/finalize.py` via `sync_search_index()` (see Data-Pipeline.md).

**Backing indexes** (`supabase/migrations/20260730170000_search_index_fts.sql`):
- `search_index_docs_gin` (GIN on `tsvector` covering title + app_id + tier + source with weights A/B/C/C)
- `search_index_appid_prefix_idx` (btree text_pattern_ops for numeric prefix matches)
- `search_index_source_idx` (btree, for store filter)
- Partial indexes on `delisted=true` and `adult=true` for cheap hidden-row counts

**Static fallback:** `search-index.json` still ships with every Cloudflare Pages deploy as the pre-#434 blob, and the pipeline keeps generating it, because the admin box-art tool loads the whole thing to build its "which games have no art" view. No user-facing page fetches it anymore. The app home, landing grid, and every other former consumer moved to the browse and batch modes above (#437). The dead in-app blob loader (`loadSearchIndex` / `searchIndex` / `searchIndexMatches`) was deleted from `js/app/components/search.js` at the same time; the lazy `search-index-steam-extended.json` stub index it lived next to is a separate, smaller file the game page still uses for long-tail lookups.

**Analytics:** every invocation logs a row into `public.search_analytics` (fire-and-forget, non-blocking). Admin RPC `admin_search_analytics(days_back int default 7)` returns aggregated stats (totals, latency percentiles p50/p95/p99, hourly + daily breakdowns, top queries, top zero-hit queries, status split). Retention is 30 days via a probabilistic prune trigger. Renders in the Admin panel under Analytics > Search API.

---

## Table Summary

| Table | GET | POST | PATCH | DELETE | Who |
|---|---|---|---|---|---|
| `user_configs` | ✓ | ✓ | — | ✓ | Web + Plugin |
| `user_proton_configs` | ✓ | ✓ | — | ✓ | Web + Plugin |
| `report_votes` | ✓ | ✓ | ✓ | — | Web + Plugin |
| `report_vote_totals` | ✓ | — | — | — | Web + Plugin |
| `user_plugin_settings` | ✓ | ✓ | — | — | Plugin |
| `config_playtime` | — | ✓ | ✓ | — | Plugin |
| `config_playtime_totals` | ✓ | — | — | — | Plugin |
| `search_index` | ✓ (SELECT only) | — | — | — | Web (via edge fn, service-role writes only) |
| `search_analytics` | — | — | — | — | Admin only (via admin_search_analytics RPC) |

---

## Running Supabase Commands Locally

The Supabase CLI binary does not run on Android/Termux (requires a non-PIE Linux environment). Use the REST API directly via `curl` or the `psql`/`pg_dump` tools installed by `make install-pg`.

**Ad-hoc REST queries:**
```bash
SB="https://ilsgdshkaocrmibwdezk.supabase.co/rest/v1"
KEY="sb_publishable_3Oqhm4JneafJNQw9BuUaxw_L9qZa-5V"

# count reports
curl -s -H "apikey: $KEY" -H "Prefer: count=exact" "$SB/user_configs?select=count"

# fetch configs for a game
curl -s -H "apikey: $KEY" "$SB/user_proton_configs?app_id=eq.1245620&select=app_name,config"
```

**Database backup** (`SUPABASE_DB_URL` from Supabase dashboard → Settings → Database → URI):
```bash
SUPABASE_DB_URL='postgresql://...' make backup-supabase
```

---

