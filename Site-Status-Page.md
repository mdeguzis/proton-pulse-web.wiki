# Site Status Page

The **Site status** page at `/status.html` shows the live health of every Supabase edge function this site uses. It also carries an announcement feed pulled from GitHub issues labeled `incident`, and a small colored dot in the topbar summarizes the overall state so a reader knows something is off before they even click through.

Filed as issue [#254](https://github.com/mdeguzis/proton-pulse-web/issues/254). This page documents the moving parts so future changes can be made safely.

## Where everything lives

| Thing | Path |
|---|---|
| Page shell | `status.html` |
| Frontend logic | `js/status/main.js` |
| Frontend styles | `css/status/status.css` |
| Health-check script | `scripts/check-edge-fn-health.sh` |
| Cron workflow | `.github/workflows/edge-fn-health.yml` |
| Discord incident notifier | `.github/workflows/discord-incidents.yml` |
| Data file (on gh-pages) | `edge-status.json` |
| Topbar dot markup + fetch | `js/lib/topbar.js` (`wireStatusDot`) |
| Topbar dot styles | `css/shared/topbar.css` |

## How the health check works

1. The **Edge Function Health** workflow runs on cron every 15 minutes (`.github/workflows/edge-fn-health.yml`). It can also be dispatched manually.
2. It checks out the current `gh-pages` branch and the source repo, then calls `scripts/check-edge-fn-health.sh`.
3. The script pings every Supabase edge function under `supabase/functions/` with an OPTIONS request. This is the CORS preflight, which every deployed function should answer quickly regardless of auth state.
4. For each function it records: response HTTP status, response latency in ms, an ISO timestamp, and a derived status (`operational` / `degraded` / `down`).
5. The script writes the result to `gh-pages/edge-status.json` alongside an `overall` aggregate.
6. The workflow stages the file, checks for changes, commits, and pushes to `gh-pages` if anything is different.

The script requires two secrets:

- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`

Both are already used by other workflows. If the workflow needs to move to a different Supabase project, update the repo secrets, not this file.

### HTTP code mapping

| HTTP code | Derived state | Rationale |
|---|---|---|
| 200, 204 | operational | Function answered the preflight normally. |
| 401, 403 | operational | Function is up and responded fast, it just rejected the anonymous probe based on its auth policy. Real signed-in traffic goes through. This is intentional for `steam-callback` and any function that requires a session. |
| 5xx | down | Server-side error, function crashed or Supabase misbehaving. |
| 000 (curl connection failure) | down | Never got a response, DNS or network. |
| everything else | degraded | Not clearly good or bad, worth eyeballing. |

`overall` is the worst of the individual states: any `down` makes overall `down`; else any `degraded` makes overall `degraded`; else `operational`.

## Tracked edge functions

The list is hard-coded in `scripts/check-edge-fn-health.sh` as `FNS=( ... )`. When adding a new edge function under `supabase/functions/`, add its name to that array so the health page picks it up. The order in the array is the order the cards render in.

Current set:

- `image-refetch`
- `plugin-link-complete`
- `plugin-link-remove`
- `plugin-link-start`
- `plugin-link-status`
- `plugin-link-unlink`
- `plugin-links-list`
- `protondb-summary`
- `steam-appdetails`
- `steam-callback`
- `steam-depot-info`
- `steam-explore`
- `steam-library-lookup`
- `steam-news`
- `sync-steam-library`
- `user-system-upload`

Each function's source: `supabase/functions/<name>/index.ts`.

## Frontend behavior

`js/status/main.js` boots on page load and does two things in parallel:

1. **Service list**: fetches `edge-status.json` via `dataUrl()` and renders one clickable card per service. Auto-refreshes every 60 seconds via `setInterval` so a reader who leaves the tab open sees fresh state without reloading.
2. **Announcements**: fetches the public GitHub issues API for the repo, filtered to `label=incident&state=all`, unauthenticated. Renders open incidents first (yellow left border), then resolved ones (muted). Also auto-refreshes every 5 minutes.

Clicking a service card opens a modal (see `openServiceModal` in `main.js`). The modal has:

- An explainer at the top that varies by HTTP code. `explainerFor(svc)` is the switch that picks the right copy for the code.
- A definition list of the raw fields.
- A `<pre>` block with the full raw JSON blob for the service.

The modal closes on the X button, an outside click, or Escape.

## Topbar dot

Every page loads `topbar.js`, which injects the Status nav link and calls `wireStatusDot`. That helper:

1. Reads a sessionStorage cache under `pp-edge-status`. If less than 60 seconds old, applies the cached color and skips the network.
2. Otherwise `fetch('edge-status.json', { cache: 'no-store' })`, reads `overall`, and applies it to every `.topbar-status-dot` on the page.
3. Writes the new state to sessionStorage with a fresh timestamp.

The dot uses `data-state="operational|degraded|down|unknown"` to pick its color. See the `.topbar-status-dot[data-state=...]` rules in `css/shared/topbar.css`.

## Discord incident notifications

`.github/workflows/discord-incidents.yml` fires on the `issues` event when an issue labeled `incident` is opened, closed, reopened, labeled, or unlabeled. It filters in the `if:` clause so non-incident issues exit early without spinning up a runner.

Posts to the `DISCORD_WEBHOOK_ANNOUNCE` webhook with a short plain-text message + URL. If the secret is not set the workflow logs a message and exits 0 without posting.

Message format:

```
[INCIDENT] New announcement: #123
The title of the issue
https://github.com/mdeguzis/proton-pulse-web/issues/123
_by mdeguzis_
```

Actions covered: `opened`, `labeled` (added incident label), `closed`, `reopened`, `unlabeled` (incident label removed).

## Announcements: how to file one

To raise an incident from the site's status page, click the **Report an issue** button in the Announcements block. It deep-links to a new issue with the `incident` label already applied.

Directly:

```bash
gh issue create --repo mdeguzis/proton-pulse-web \
  --label incident \
  --title "Incident: <what>" \
  --body "<summary and impact>"
```

When the incident is resolved, close the issue. The status page and Discord announcement will both reflect the resolved state on their next refresh.

## Adding a new service to track

1. Add the function name to the `FNS=()` array in `scripts/check-edge-fn-health.sh`.
2. If the function has a custom preflight requirement, test locally: `SUPABASE_URL=... SUPABASE_ANON_KEY=... bash scripts/check-edge-fn-health.sh /tmp/out.json && cat /tmp/out.json`.
3. Commit + push. The next scheduled run will start reporting on it.

## Troubleshooting

**Status page shows "Could not load status data":**

- `edge-status.json` is missing from gh-pages. Confirm the last Edge Function Health run finished with `overall` present. If it's the very first run, the workflow may have skipped the push if the diff logic did not stage the new file.

**One function is always "degraded":**

- Check the HTTP code in the detail modal. If it's 401 or 403, it should be operational, not degraded. Confirm the case statement in the script covers that code.

**Topbar dot never turns green:**

- SessionStorage cache may be sticky. Open devtools, delete the `pp-edge-status` key, reload. If that fixes it, look for a stale write pattern in `wireStatusDot`.

**Discord notification did not fire on an incident:**

- Confirm the issue actually carries the `incident` label at the moment the event fired. Label additions to existing issues fire with `action: labeled`, which the workflow handles.
- Confirm `DISCORD_WEBHOOK_ANNOUNCE` is set in the repo secrets.

## Related docs

- [Web Deploy Workflow](Web-Deploy-Workflow.md) - how staging vs prod diverge for data files
- [Secrets and Environment](Secrets-and-Environment.md) - what each secret unlocks
- [API Reference](API-Reference.md) - Supabase edge function contracts
