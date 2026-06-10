# Architecture

## Overview

Proton Pulse follows the standard Decky Loader plugin structure: a Python backend for system I/O, and a TypeScript/React frontend for scoring, UI, and Steam API calls. The boundary between them is explicit - see [System Design](System-Design) for the rationale.

```
decky-proton-pulse/
|-- main.py                          # Python backend
|-- src/
|   |-- index.tsx                    # Plugin entry point
|   |-- types.ts                     # Shared TypeScript types
|   |-- components/
|   |   |-- Modal.tsx                # Full-screen page container
|   |   |-- ReportCard.tsx           # Individual report display
|   |   \-- tabs/
|   |       |-- ConfigureTab.tsx     # Fetch, score, apply reports
|   |       |-- ManageTab.tsx        # Clear options for active game
|   |       |-- LogsTab.tsx          # Plugin log viewer
|   |       |-- SettingsTab.tsx      # Debug toggle, preferences
|   |       \-- AboutTab.tsx         # Version info
|   |-- lib/
|   |   |-- cache.ts                 # Local data cache (in-memory + localStorage)
|   |   |-- metrics.ts               # Performance metrics collection
|   |   |-- prefetch.ts              # Startup game data prefetch
|   |   |-- protondb.ts              # ProtonDB HTTP fetch wrappers (cache-aware)
|   |   |-- scoring.ts               # Report scoring and bucketing
|   |   |-- settings.ts              # localStorage helpers
|   |   \-- pageState.ts             # Navigation state + CustomEvent
|   \-- patches/
|       |-- gameContextMenu.tsx      # Context menu injection
|       \-- storePageBadge.tsx       # Floating badge on Steam store pages
\-- tests/
    |-- conftest.py
    |-- test_logger.py
    |-- test_system_info.py
    \-- test_plugin.py
```

---

## File Reference

### `main.py`

The Python backend. Runs in a separate process managed by Decky Loader; communicates with the TypeScript frontend via `@decky/api`'s `callable()` RPC mechanism.

**Callables exposed to the frontend:**

| Method | Returns | Purpose |
|---|---|---|
| `get_system_info()` | `dict` | CPU, RAM, GPU name, GPU vendor, driver version, kernel, distro, custom Proton path |
| `set_log_level(level)` | `bool` | Sets Python log level; enables/disables the rotating debug log file |
| `get_log_contents()` | `str` | Last 200 lines of `plugin.log` |
| `is_game_running()` | `bool` | Checks for a running SteamLaunch process via `pgrep` |
| `get_active_store_app_id()` | `int \| None` | Polls CEF DevTools at `localhost:8080/json` for a `store.steampowered.com/app/<id>` target; returns the app ID or `None` |

**System detection helpers** (called once at startup, results cached in `self._system_info`):

- `_read_cpu()` - parses `model name` from `/proc/cpuinfo`
- `_read_ram_gb()` - reads `MemTotal` from `/proc/meminfo`
- `_read_gpu()` - calls `lspci`, looks for VGA/3D controller lines, returns `(name, vendor)`
- `_detect_gpu_vendor(string)` - keyword match: nvidia / amd / intel / other
- `_read_driver_version()` - tries `nvidia-smi` first, falls back to DRM sysfs glob
- `_read_kernel()` - calls `uname -r`
- `_read_distro()` - reads `PRETTY_NAME` from `/etc/os-release`
- `_read_custom_proton()` - scans `~/.steam/root/compatibilitytools.d` for custom Proton installs

**Debug logging:**

When log level is set to DEBUG, `_enable_debug_log()` adds a second `RotatingFileHandler` (20 MB, 3 rotations) to `decky.logger` writing to `plugin-debug.log` in the same log directory. `_disable_debug_log()` removes it. The standard `plugin.log` is always active via Decky's logger.

---

### `src/index.tsx`

Plugin entry point. Called once by Decky Loader when the plugin loads.

**Does three things:**

1. Registers the full-screen route: `routerHook.addRoute('/proton-pulse', ProtonPulsePage)`
2. Injects the context menu item: `patchGameContextMenu(LibraryContextMenu)`
3. Returns the sidebar panel component (`Content`) with a single "Manage Configurations" button

The sidebar button sets `pageState.initialPage = 'manage'` and calls `Router.Navigate('/proton-pulse')`. Context menu navigation (with a specific `appId`) goes through `pageState` and `dispatchNavigate` - see `pageState.ts`.

Cleanup in `onDismount` removes the route and unpatches the context menu.

---

### `src/lib/pageState.ts`

Solves the problem of Steam's router keeping `ProtonPulsePage` mounted between visits, which freezes `useState` initial values.

**Two mechanisms:**

- `pageState` - mutable singleton, read only during the initial mount of `ProtonPulsePage`
- `dispatchNavigate(payload)` - fires `window.CustomEvent('proton-pulse:navigate', { detail })`, which the mounted component listens for to update React state directly

Any code that navigates to `/proton-pulse` (the sidebar button, the context menu) must write to `pageState` first (for cold mount) and call `dispatchNavigate` (for warm re-entry).

---

### `src/patches/storePageBadge.tsx`

Detects when the user is browsing a Steam store game page and injects a floating Proton Pulse icon button into the Steam header bar. Clicking it navigates directly to that game's manage view inside the plugin.

**CEF multi-frame architecture:**

Steam runs multiple CEF targets simultaneously:

| Target | Role |
|--------|------|
| `SharedJSContext` | The Decky plugin execution context. Its `document.body` IS the visible Steam UI (it is the top-level window - `window.top === window`). This is where the badge is injected. |
| `Steam Big Picture Mode` | The visual render surface for the library/game page UI. |
| `store.steampowered.com/app/...` | A separate CEF target that appears when the user opens a store page via `SteamClient.URL.ExecuteSteamURL('steam://store/<appId>')`. |

Because `SharedJSContext` and BPM share the same DOM, injecting into `document.body` from the plugin context makes the badge appear in the visible Steam UI.

**Why the badge cannot use React:**

Decky uses React 19.1.1 (SP_REACTDOM). In React 19, `createRoot` was moved to `react-dom/client` and is not exposed on `SP_REACTDOM`. The badge is therefore rendered as plain DOM elements with no React dependency.

**Why detection uses a backend callable:**

The plugin frontend cannot fetch `http://localhost:8080/json` directly - Steam's web view blocks localhost access from the CEF JS context. Instead, the frontend calls `callable<[], number | null>('get_active_store_app_id')`, which runs in the Python backend (outside CEF), polls the DevTools endpoint, and returns the app ID.

**Runtime flow:**

1. `setupStorePageBadge()` is called from `index.tsx` on plugin load.
2. A `setInterval` polls `get_active_store_app_id()` every 1500ms.
3. If an app ID is returned, the badge becomes visible; if `null`, it is hidden.
4. Clicking the badge calls `dispatchNavigate({ tab: 'manage-game', appId })` and `Navigation.Navigate('/proton-pulse')`.
5. `teardownStorePageBadge()` clears the interval and removes the DOM node on plugin unload.

**Setting:** The badge respects the `showStorePageBadge` localStorage setting (default: enabled). Users can toggle it from the Settings tab.

---

### `src/patches/gameContextMenu.tsx`

Injects a "ProtonDB Config" item into Steam's game library context menu. Follows the same approach as decky-steamgriddb.

**How it works:**

1. `LibraryContextMenu` is located at module load time using `fakeRenderComponent` + `findModuleByExport`
2. `patchGameContextMenu()` uses `afterPatch` to wrap `LibraryContextMenu.prototype.render`
3. Inside the patch, a nested `afterPatch` on the rendered component's `type.prototype.render` inserts the `MenuItem`
4. `shouldComponentUpdate` is also patched to remove duplicate items on re-renders
5. The `appId` is read from `component._owner.pendingProps.overview.appid` (primary) or a `findInTree` walk (fallback for Oct 2025+ Steam client)

When "ProtonDB Config" is selected, it writes `pageState`, calls `dispatchNavigate`, then calls `Navigation.Navigate('/proton-pulse')`.

---

### `src/components/Modal.tsx` - `ProtonPulsePage`

The full-screen page registered at `/proton-pulse`. Wraps everything in a `SidebarNavigation` from `@decky/ui`.

**State managed here:**

- `activePage` - which sidebar tab is shown
- `appId` / `appName` - the game currently in context (can be null)
- `sysInfo` - fetched once on mount via `get_system_info` callable

**Navigation event listener** (in `useEffect`): listens for `'proton-pulse:navigate'` CustomEvents and updates all three state values.

**Pages array:**

| Identifier | Title | Visible |
|---|---|---|
| `manage-game` | Manage This Game | Only when `appId` is set |
| *(separator)* | | Only when `appId` is set |
| `manage` | Manage Configurations | Always |
| `logs` | Logs | Always |
| `settings` | Settings | Always |
| `about` | About | Always |

"Manage This Game" uses `visible: false` (not removed from the array) when there's no game context, so its component state is preserved without remounting.

---

### `src/components/tabs/ConfigureTab.tsx`

The main workflow tab. Shown when a game is selected via the context menu.

**Lifecycle:**

1. On `appId` change, fetches `ProtonDBReport[]` via `getProtonDBReports(appId)` (`fetchNoCors`)
2. Each report is passed through `scoreReport(report, sysInfo)` to produce a `ScoredReport`
3. `bucketByGpuTier(scoredReports)` splits into nvidia / amd / other buckets, each sorted by score descending
4. GPU filter tabs let the user switch buckets; default tab matches the local GPU vendor
5. Selecting a `ReportCard` enables the Apply button
6. **Apply**: calls `SteamClient.Apps.SetAppLaunchOptions(appId, launchString)` directly - no Python round-trip
7. **Clear**: calls `SteamClient.Apps.SetAppLaunchOptions(appId, '')` to wipe options

The game-running guard checks `SteamClient.GameSessions.GetRunningApps()` before applying; if any game is running, it shows a toast and aborts.

---

### `src/components/tabs/ManageTab.tsx`

Shown when reaching the plugin via the sidebar (no game in context), or when a game is selected but the user navigates to this tab.

- With `appId`: shows the game name and a "Clear Launch Options" button
- Without `appId`: shows instructions to use the context menu

---

### `src/components/tabs/SettingsTab.tsx`

Two toggles, both persisted to `localStorage` via `settings.ts`:

- **Debug Logs** - calls `set_log_level('DEBUG' | 'INFO')` callable, which enables/disables the Python debug log file
- **Show Badge** - stored in settings, not yet wired to a badge component (Phase 2)

---

### `src/components/tabs/LogsTab.tsx`

Polls `get_log_contents()` callable on an interval and renders the log output. Useful for diagnosing issues without SSH access to the device.

---

### `src/lib/protondb.ts`

Primary ProtonDB data-source logic and diagnostics.

Main responsibilities:

- `getProtonDBSummary(appId)` -> `ProtonDBSummary | null`
- `getProtonDBReports(appId)` -> `CdnReport[]`
- `getProtonDBReportsWithDiagnostics(appId)` -> `{ reports, diagnostics }`
Lookup order for reports:

1. Proton Pulse mirror
   - `data/{appId}/index.json`
   - `data/{appId}/{year}.json`
2. ProtonDB live detailed reports
   - fetch `/data/counts.json`
   - compute ProtonDB's hashed live report path
   - fetch `/data/reports/all-devices/app/{hash}.json`
3. ProtonDB live summary
   - `/api/v1/reports/summaries/{appId}.json`

This means the plugin is now:

- mirror-first for speed and stable normalization
- live-detailed second when the mirror misses
- live-summary last as proof-of-existence when cards still cannot be built

`fetchNoCors` routes the HTTP request through Decky's backend WebSocket, bypassing CORS and the missing `aiohttp` constraint.

For the operational details, current known cases, and logging interpretation, see [[ProtonDB Data Resolution]].

---

### `src/lib/voting.ts`

Supabase-backed report voting.

Main responsibilities:

- fetch aggregate vote totals from `report_vote_totals`
- fetch the current user's existing vote from `report_votes`
- submit first-time votes
- patch an existing vote when the user switches between upvote and downvote

The client uses a public Supabase publishable key. Security comes from Supabase grants and RLS, not from hiding the key in the frontend. See [[Supabase Voting]] for the live schema and setup.

---

### `src/lib/scoring.ts`

Pure functions, no I/O:

- `scoreReport(report, sysInfo)` -> `ScoredReport` - computes a numeric score using rating, recency, custom Proton bonus, and GPU vendor match multiplier
- `bucketByGpuTier(scoredReports)` -> `TieredReports` - splits into `{ nvidia, amd, other }`, each sorted descending by score

See [Scoring Algorithm](Scoring-Algorithm) for weight values and rationale. See [System Design](System-Design) for the scoring table.

### `src/lib/gameStats/_synced/` (shared with webui)

Per-game aggregate stats (confidence factors, trend, working status, version distribution, monthly buckets) live in **`proton-pulse-data/lib/scoring/`** in the webui repo and are synced into the plugin via `make sync-scoring`. Same math drives both the plugin's Analysis tab and the webui's `game-stats.html` page so they never disagree.

Canonical source: `proton-pulse-data/lib/scoring/gameStats.js`

Plugin sync flow:

1. `make sync-scoring` (in plugin repo) copies `../proton-pulse-data/lib/scoring/*.js` into `src/lib/gameStats/_synced/`
2. Generates a `sha256sum` header at the top of `_synced/index.ts` so CI can verify the synced copy matches the upstream
3. TypeScript shims in `src/lib/gameStats/index.ts` re-export the synced JS with plugin types (`CdnReport`, `ScoredReport`, `UserConfigRow`) layered on top. An ambient `.d.ts` at `_synced/gameStats.d.ts` keeps `tsc` happy without making the synced .js file itself typed
4. `scripts/check-scoring-sync.mjs` runs in CI and fails the build if the hash drifts

Both projects MUST edit the canonical file in `proton-pulse-data/lib/scoring/`. Editing `_synced/` directly will be wiped on the next `make sync-scoring` AND fail the staleness check immediately via `scripts/check-scoring-sync.mjs` (wired into the plugin's `pnpm build` and `make build`).

Public API (from `lib/scoring/gameStats.js`):

- `computeGameStats(allReports, configs)` -> confidence factors, trend, version stats, settings tips, monthly chart data
- `computeMonthlyReports(allReports)` -> 60-month buckets for the trend chart
- `computeWorkingStatus(allReports, now)` -> `{ status, recentlyBroken, lastPositiveAge, stale }`
- `computeFreshness(allReports, now)` -> freshness factor [0, 1] weighted by report age
- `computeSettingsTips(allReports, configs)` -> tip text + supporting evidence count

---

### `src/lib/settings.ts`

Two generic helpers over `localStorage`:

- `getSetting<T>(key, defaultValue)` - returns parsed JSON or `defaultValue` on miss/error
- `setSetting<T>(key, value)` - stores as JSON under the `proton-pulse:` prefix

Used by `SettingsTab` to persist UI preferences without a Python round-trip.

---

### `src/types.ts`

Single source of truth for all shared TypeScript types:

- `SystemInfo` - shape returned by `get_system_info` callable
- `CdnReport`, `ProtonDBSummary` - normalized report card shape and summary API shape
- `ScoredReport` - `CdnReport` extended with `score`, `gpuTier`, `recencyDays`
- `TieredReports` - bucketed output from `bucketByGpuTier`
- `GpuVendor`, `GpuTier`, `ProtonRating` - discriminated unions used across the codebase

---

## Ownership Summary

| Concern | File | Why |
|---|---|---|
| System spec detection | `main.py` | Needs `/proc`, `lspci`, `uname` |
| ProtonDB HTTP fetching | `src/lib/protondb.ts` | `fetchNoCors` bypasses CORS; `aiohttp` not available |
| Report scoring | `src/lib/scoring.ts` | Pure function - testable without Steam runtime |
| Apply launch options | `src/components/tabs/ConfigureTab.tsx` | `SteamClient` API is CEF JS only |
| Navigation state | `src/lib/pageState.ts` | Bridges cold mount and warm re-entry |
| Context menu injection | `src/patches/gameContextMenu.tsx` | Runtime patch on Steam's internal React tree |
| Store page badge | `src/patches/storePageBadge.tsx` + `main.py` | Frontend injects plain DOM; Python polls CEF DevTools for store app ID |
| Library grid badges | `src/patches/libraryGridBadges.ts` | DOM scan + MutationObserver on BPM document; session-level tier cache |
| Settings persistence | `src/lib/settings.ts` | UI prefs don't need Python round-trips |
| Log access | `main.py` + `src/components/tabs/LogsTab.tsx` | Disk I/O in Python, display in React |
