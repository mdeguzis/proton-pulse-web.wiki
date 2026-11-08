# What Works? modal (per-game aggregation)

Per-game summary that answers "what actually helps for THIS game" in one click, without leaving the game page.

Triggered by the prominent **What Works?** button in the game-page header-actions row, next to Submit Report. The button opens a modal that renders three ranked sections from the reports the page already has loaded. All aggregation is pure client-side. No extra network round-trip, no pipeline step.

Source: [#440](https://github.com/mdeguzis/proton-pulse-web/issues/440). Implementation: [`js/app/lib/what-works.js`](https://github.com/mdeguzis/proton-pulse-web/blob/main/js/app/lib/what-works.js) and the modal helper in [`js/app/components/game-page.js`](https://github.com/mdeguzis/proton-pulse-web/blob/main/js/app/components/game-page.js).

## Sections

Each section shows a row per entry: label, count, a colored bar showing the share of matches that came from gold or platinum reports, and the ratio as a percent.

### 1. Fixes mentioned in notes

Curated seed list of ~30 terms worth surfacing when they show up in the free-text `notes` field. Kept flat and simple; grown from what shows up in real data rather than exhaustive up front.

Current seed list (`CURATED_NOTE_TERMS` in `what-works.js`):

- Proton-GE, Proton Experimental
- MangoHud, GameMode
- DXVK, DXVK_ASYNC, DXVK_HUD, dxvk-nvapi
- VKD3D, NVAPI, FSR, DLSS, Reflex, VRR, HDR
- dgVoodoo2, Wine staging, Lutris, Bottles, gamescope
- nvidia driver, mesa, fsync, esync
- winetricks, dotnet, vcredist, media foundation
- EAC, BattlEye

Each entry is `[displayName, regex]`. Regex uses case-insensitive word boundaries where possible, so "MangoHud", "mangohud", and "MANGOHUD" all count together.

To add a term: append to `CURATED_NOTE_TERMS` and add a positive test in `tests/whatWorks.test.js`.

### 2. Proton versions that worked

Raw proton versions are normalized to stable buckets so noisy variants fold together. Examples:

| Raw | Normalized |
|-----|-----------|
| `GE-Proton8-32` | `GE-Proton 8.32` |
| `Proton-GE 8.32` | `GE-Proton 8.32` |
| `Glorious Eggroll` (no version) | `GE-Proton` |
| `Proton Experimental` | `Proton Experimental` |
| `Proton 9.0-4` | `Proton 9.0` |
| `Default` / `Valve` | `Proton (default)` |
| `8.0-5` | `Proton 8.0` |

The `positive_ratio` bar shows the share of reports on that bucket whose rating was gold or platinum. This is the "does this version actually work?" signal.

### 3. Launch options that worked

Tokens from the `launchOptions` field, but ONLY from reports with a silver-or-better rating. Borked reports do not contribute — their launch options are evidence of a workaround that did not fix the game, so counting them would inflate frequency without signal.

Tokenizer keeps:

- `NAME=value` env vars (quotes normalized off): `MANGOHUD=1`, `DXVK_ASYNC=1`, `PROTON_USE_WINED3D=1`
- Known wrapper commands (lowercased): `gamemoderun`, `mangohud`, `gamescope`, `obs-vkcapture`, `obs-glcapture`, `primusrun`, `optirun`, `env`
- Long CLI flags: `-novid`, `-fullscreen`, `--novid`, `+set foo bar`

Drops: `%command%`, shell operators (`--`, `|`, `&&`), single-letter flags (`-w`, `-h`), and bare numeric values.

Tokens are deduped per-report — one report only counts once per token, even if the launch string repeats it.

## Positive definition

- **Positive** (drives `positive_ratio`): `gold` or `platinum`. Silver is common on Linux native ports where scoring is inflated and produces noisy signal, so the correlation number is held to gold+.
- **Launch-option evidence**: `silver`, `gold`, or `platinum`. Silver is loose enough to catch "worked with tweaks" reports whose launch options are worth surfacing.

Constants: `POSITIVE_RATINGS` and `LAUNCH_OPT_RATINGS` in `js/app/lib/what-works.js`.

## Data source

The modal reads the same merged reports array the game page assembles for its own tier calculation:

```js
const reports = mergeReportsById(cdn, nativeReports);
```

Merge dedupes on `pulseId` / `reportId` so a report that exists in both the CDN mirror and Supabase counts once. See [`mergeReportsById`](https://github.com/mdeguzis/proton-pulse-web/blob/main/js/app/utils.js) and [#423](https://github.com/mdeguzis/proton-pulse-web/pull/423) for the merge rationale.

## Testing

- **Unit**: `tests/whatWorks.test.js` covers the term matcher, proton normalizer, launch-option tokenizer, and every aggregator rule (sort order, positive-only ratio, silver-and-up launch evidence, dedupe within a single report, empty and non-array input tolerance).
- **Source-shape regression**: `tests/gamePageWhatWorks.test.js` pins the button and modal wiring in `game-page.js`, the CSS classes for the button and modal chrome, and the manifest entry that ships the module to Cloudflare Pages.

## Deploy

The module is a normal ESM under `js/app/lib/` so it flows through the standard staging path:

1. Added to `gh-pages-manifest.txt`.
2. Cache-bust runs in `make build` and stamps the import in `game-page.js` with a `?v=<hash>` query.
3. `make cf-staging` deploys the shell (including the new `.js`) to `staging.proton-pulse.com` via `publish-shell.yml`.
4. Verified against a well-covered game page (e.g. `#/app/620` Portal 2 or `#/app/292030` Witcher 3).
5. Staging to main via a reviewed PR; publish-shell.yml deploys prod on merge.

## Related pages

- [Scoring Algorithm](Scoring-Algorithm) — how the tier / confidence numbers the modal filters by are computed
- [Report Notes Formatting](Report-Notes-Formatting) — the free-text field the "fixes in notes" section mines
- [Design Palette](Design-Palette) — color primitives used by the `.ww-bar-fill` gradient and the outlined-pill CTA
