# Admin Analytics Tab

Traffic and usage analytics for the site, under Admin > Analytics. Data flows from a client-side tracker into the `site_events` table and is aggregated by the `admin_analytics` RPC. Search API activity is a separate section (see `admin_search_analytics` in API-Reference.md).

## Tracker: `js/lib/analytics.js`

A plain `<script>` IIFE loaded on every page, exposing `window.ppTrack(eventType, metadata)`. It POSTs to `site_events` through the anon key (open insert policy). Event types emitted: `page_view`, `game_view`, `auth_success`, `auth_failure`, `report_submit`, `search_query`, `search_result_click`, `sw_cache`, `error_event`, `log`.

Every event carries a base metadata block:

| Field | Meaning |
|---|---|
| `device` | `deck` / `mobile` / `desktop` / `other`, from a UA sniff |
| `bot` | `true` when the visitor looks automated: `navigator.webdriver`, a missing UA, or a UA matching the crawler regex (#436). Client-side JS only sees bots that execute scripts, so this is a floor, not a full bot count |
| `host` | `location.host`, so the RPC can tell prod from the Cloudflare Pages staging domain (#436) |

`page_view` additionally carries traffic-source fields (#436):

| Field | Meaning |
|---|---|
| `referrer` | External referring host only (same-origin dropped, leading `www.` stripped). Never the full URL |
| `utm` | `{ source, medium, campaign }` parsed from `utm_*` query params, capped at 80 chars each |

Identity: signed-in events attach `proton_pulse_user_id` + the access token; anonymous events attach a stable `client_id` (the same `proton-pulse:web-client-id` used by report/vote submits), so a visitor is counted once whether signed in or not.

## RPC: `admin_analytics(days_back int default 30)`

`security definer`, admin only (`revoke from anon; grant execute to authenticated`), `set search_path = public`. Builds one filtered + normalized temp set, then aggregates. Returns `{ daily, top_pages, top_games, event_types, top_referrers, top_sources, totals }`.

Accuracy behaviors baked into the temp set (#436):

- Staging exclusion. Staging and prod share one Supabase project (#264). Rows are dropped when the page path starts with `/proton-pulse-web-staging/` (old GitHub Pages staging) or `metadata.host = 'staging.proton-pulse.com'` (Cloudflare Pages staging). Legacy prod rows predate the host tag and have a null host, so they are kept.
- Page normalization. `norm_page` strips the staging prefix, strips `.html`, and collapses a trailing `/index` to `/`, so `/`, `/index.html` and clean URLs count as one page in Top Pages.

Totals include a human vs bot split: `human_visitors`, `bot_visitors`, `bot_events` alongside `unique_visitors` and `authed_users`. `top_referrers` and `top_sources` come from the `page_view` referrer + utm fields.

Migration: `supabase/migrations/20260731140000_analytics_bots_sources_accuracy.sql`. It is a backward-compatible `create or replace function`.

## Cloudflare Web Analytics

For server-side bot/referrer truth that also catches crawlers which never run JavaScript, the Cloudflare Pages project has Web Analytics enabled. The beacon (`static.cloudflareinsights.com/beacon.min.js`, posting to `cloudflareinsights.com`) is auto-injected on the Pages domain and is allowed in every page CSP (#436, see Security-Guardrails.md). Those numbers live in the Cloudflare dashboard, not this tab.

## Pipeline Data Cache section

The tab also probes the pipeline JSON files (`search-index.json`, `stats.json`, ...) for freshness. The probe is host-aware (#436): it GETs each file (Cloudflare Pages omits `Content-Length` on HEAD), reads `ETag`, and measures the body size when `Content-Length` is absent. Because Cloudflare Pages sends no `Last-Modified` and `max-age=0`, Age shows "revalidates" there and the bar chart falls back to plotting file size instead of the age-vs-TTL view GitHub Pages supports.
