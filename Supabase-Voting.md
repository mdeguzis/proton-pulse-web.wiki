# Supabase Schema

This page documents the current Supabase tables used by Proton Pulse.

---

## Tables

### `public.user_configs`

Pulse-native compatibility reports submitted via the **web app**. One report per user per game (enforced by unique constraint on `client_id + app_id`).

> Migration: `supabase/migrations/20260410_create_user_configs.sql`

| Column | Type | Notes |
|---|---|---|
| `id` | `bigint` (identity PK) | Auto-incrementing report ID |
| `client_id` | `text` | Anonymous browser client ID (hashed) |
| `app_id` | `text` | Steam App ID |
| `title` | `text` | Game title |
| `cpu` | `text` | CPU model string |
| `gpu` | `text` | GPU model string |
| `gpu_driver` | `text` | GPU driver version |
| `gpu_vendor` | `text` | `nvidia` / `amd` / `intel` / `other` |
| `ram` | `text` | e.g. `16 GB` |
| `os` | `text` | Constrained enum (see below) |
| `kernel` | `text` | Kernel version string |
| `proton_version` | `text` | e.g. `Proton 9.0-4`, `GE-Proton9-15` |
| `duration` | `text` | Play duration; default `unreported` |
| `rating` | `text` | `platinum` / `gold` / `silver` / `bronze` / `borked` |
| `notes` | `text` | Free-text notes |
| `launch_options` | `text` | Steam launch options string |
| `enabled_vars` | `jsonb` | Map of enabled environment variables |
| `confidence_score` | `smallint` | 0–200; null if not computed |
| `source` | `text` | `proton-pulse` (web) or `web-linux` / `web-windows` / `web-macos` / `web-steamdeck` |
| `created_at` | `timestamptz` | Insert time |

**Check constraints:** `rating`, `os`, `proton_version` (regex), `ram` (regex), `gpu_vendor`, `source`, `confidence_score` range.

**Unique constraint:** `(client_id, app_id)` — one report per browser per game.

---

### `public.user_proton_configs`

Proton configs saved and synced by the **Decky Plugin**. One config per `voter_id + app_id`, upserted on conflict.

| Column | Type | Notes |
|---|---|---|
| `id` | `bigint` (BIGSERIAL) | Auto-incrementing config ID |
| `voter_id` | `text` | Anonymous plugin voter ID (hashed device ID) |
| `app_id` | `integer` | Steam App ID |
| `app_name` | `text` | Game title at sync time |
| `config` | `jsonb` | Full `TrackedConfig` blob (see below) |
| `updated_at` | `timestamptz` | Last upsert time |

**Primary key:** `(voter_id, app_id)`

#### `config` JSON blob (`TrackedConfig`)

Defined in `src/lib/trackedConfigs.ts`:

| Field | Type | Notes |
|---|---|---|
| `appId` | `number` | Steam App ID |
| `appName` | `string` | Game title |
| `profileName` | `string` | Config profile name (empty = unnamed) |
| `protonVersion` | `string` | Applied Proton version |
| `launchOptions` | `string` | Steam launch options |
| `enabledVars` | `Record<string, string>` | Enabled env vars |
| `appliedAt` | `number` | Unix timestamp of last apply |
| `source` | `string` | `protondb` / `protondb-local` / `user` |
| `isEdited` | `boolean?` | `true` if a ProtonDB config was modified |
| `cpu` | `string?` | CPU at apply time |
| `gpu` | `string?` | GPU at apply time |
| `gpuVendor` | `string?` | `nvidia` / `amd` / `intel` / `other` |
| `gpuDriver` | `string?` | GPU driver at apply time |
| `ram` | `string?` | RAM at apply time |
| `os` | `string?` | OS at apply time |
| `kernel` | `string?` | Kernel at apply time |
| `isNonSteam` | `boolean?` | `true` for non-Steam games |

---

### `public.user_plugin_settings`

Per-user plugin settings synced by the Decky Plugin (bookmarks, preferences, etc.).

> SQL: `docs/dev/user_plugin_settings.sql`

| Column | Type | Notes |
|---|---|---|
| `voter_id` | `text` | Anonymous plugin voter ID |
| `plugin_id` | `text` | Default `proton-pulse` |
| `payload` | `jsonb` | `LocalDataBackupPayload` blob |
| `updated_at` | `timestamptz` | Last upsert time |

**Primary key:** `(voter_id, plugin_id)`

---

### `public.report_moderation`

Suppression list for ProtonDB mirror reports an admin has acted on. Pulse reports use `user_configs.is_hidden`, but ProtonDB reports come from the static mirror and have no database row, so we record the moderation here and the game page filters them out at render time.

> Migration: `supabase/migrations/20260618040000_report_moderation.sql`

| Column | Type | Notes |
|---|---|---|
| `id` | `bigint` (identity PK) | |
| `flag_id` | `bigint` | FK to `flagged_reports(id)`, `ON DELETE SET NULL` |
| `app_id` | `text` | Steam App ID |
| `report_key` | `text` | `timestamp:gpu(20):protonVersion(15)`, matches the key the game page computes |
| `source` | `text` | Report source (e.g. `protondb`) |
| `action` | `text` | `shadowban` or `deleted` (both hide it; kept for audit) |
| `reason` | `text` | Optional |
| `moderated_by` | `uuid` | |
| `flagged_at` | `timestamptz` | Original flag time, for ordering |
| `moderated_at` | `timestamptz` | Default `now()` |

**Unique:** `(app_id, report_key, source)`

---

## Functions

### `public.submit_flag(...)`

SECURITY DEFINER upsert used by the site to flag a report. `flagged_reports` has a unique constraint on `(app_id, report_key)`, so a plain insert 409s on re-flag. This function inserts or, on conflict, re-opens the existing flag (`status = 'open'`, fresh `flagged_at`). Granted to `anon` and `authenticated`.

> Migration: `supabase/migrations/20260618050000_submit_flag_reopen.sql`

---

## Grants & RLS

All tables use the Supabase publishable (anon) key — no server-side secret is ever embedded in the plugin or web app.

### `user_configs`
- `anon`, `authenticated`: `SELECT`, `INSERT`
- RLS enabled; SELECT is `public read non-hidden configs` (`is_hidden = false OR owner`) plus `moderators read all configs` for admins with `manage_reports`. There are no open `USING (true)` read policies, so `is_hidden` genuinely hides a row.
- Moderation writes are permission-scoped: `manage_reports update configs` (UPDATE) and `delete_reports delete configs` (DELETE), via `current_user_has_permission(...)`

### `report_moderation`
- `anon`, `authenticated`: `SELECT` (so the game page can filter suppressed reports)
- Admins (`EXISTS` in `public.admins`): full `INSERT`/`UPDATE`/`DELETE`

### `user_proton_configs`
- `anon`, `authenticated`: `SELECT`, `INSERT`, `UPDATE`
- Upserted via `Prefer: resolution=merge-duplicates` on `voter_id,app_id`

### `user_plugin_settings`
- `anon`, `authenticated`: `SELECT`, `INSERT`, `UPDATE`
- DELETE explicitly denied by RLS policy

---

## Identity Model

Both the plugin and anonymous web submissions use a **hashed anonymous ID** stored in `localStorage` / Decky settings. No personally-identifying information is stored. Steam-authenticated web users are identified by their Supabase `auth.uid()` (stored as `voter_id` / `client_id` after login).
