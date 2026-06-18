# Caching and Cache Busting

How the site stops browsers and the GitHub Pages CDN from serving stale CSS and JS, and how to work with it day to day.

## Why it exists

The site ships raw ES modules and CSS with no bundler. Browsers and the Pages CDN cache those files by URL, and they hold onto them. Without a cache key, a deploy that changes a file can leave visitors on the old version until their cache expires on its own. The fix is to put a content hash in the query string of every asset reference, so a changed file looks like a brand new URL and gets refetched.

## How it works

`scripts/cache-bust.sh` rewrites two kinds of references. It runs from `make build`, and `make pre-push` calls it first.

1. Relative ES module imports inside JS files, for example `import { x } from './foo.js?v=ab12cd34'`
2. `src` and `href` references to local `css/` and `js/` files inside every `*.html`

The `?v=` value is the first 8 hex digits of the md5 of the referenced file. Change the file, the hash changes, every reference to it changes, and the browser and CDN treat it as a new URL.

### Transitive invalidation

A JS file's content includes the `?v=` of its own imports. So when a leaf module changes, its hash changes, which changes the content of every file that imports it, which changes those files' hashes, and so on up the import graph. One edit to a shared helper busts the cache for the whole chain that depends on it, not just the helper.

### Known limitation: circular imports

The transitive scheme only settles to stable hashes when imports form a directed acyclic graph. The `js/app/` tree currently has circular imports (`router.js` and the component renderers import each other), so the hashes never reach a fixed point and `make build` re-churns those files on every run. This is tracked in [issue #36](https://github.com/mdeguzis/proton-pulse-web/issues/36). Until it is fixed, expect `js/app/*` `?v=` strings to appear as spurious diffs after `make pre-push`. Commit only the asset files you actually changed.

## When it runs

- `make build` runs cache-bust on its own.
- `make pre-push` runs it first, before Jest and the smoke test.
- The deploy workflow does not regenerate hashes. It ships whatever is committed. Run `make build` (or `make pre-push`) and commit the result before deploying, or the live site references the wrong hashes.

## GitHub Pages CDN cache

After a correct deploy, the Pages CDN still holds the previous copy of a file at its edge for a short window, usually seconds to a couple of minutes. Two things follow from that:

- A file you just deployed can briefly still serve the old content. That is normal propagation, not a failed deploy.
- To confirm what actually shipped, bypass the edge cache with a throwaway query string:

```bash
curl -s "https://mdeguzis.github.io/proton-pulse-web-staging/admin.html?cb=$(date +%s)"
```

The server ignores the `?cb=` value, but the CDN sees an uncached URL and serves the freshly deployed file.

## Mobile Android browser caching

Android Chrome (and other mobile browsers) sometimes cache HTML pages aggressively, ignoring CDN TTLs. The result is the browser loads a stale HTML file that references old `?v=` hashes, so none of the new JS or CSS is picked up even after a successful deploy. The about page shows the correct version (it fetches `version.json` at runtime, bypassing the HTML cache), but the rest of the UI stays on the old build.

The fix applied as of 2026-06-18: every HTML page now includes three meta tags immediately after `<meta charset="utf-8">`:

```html
<meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate">
<meta http-equiv="Pragma" content="no-cache">
<meta http-equiv="Expires" content="0">
```

These tell the browser the HTML must always be revalidated against the server. JS and CSS are unaffected -- they are still cached normally via their `?v=` hashes and only refetched when the hash changes.

If a user on mobile reports seeing an old version after a confirmed deploy:
1. Ask them to check the about page for the expected version and commit SHA.
2. If the about page shows the right version but the UI is wrong, it is a page-level HTML cache. A hard reload (long-press refresh in Chrome, or clear site data for the domain) will fix it.
3. The no-cache meta tags should prevent recurrence for deploys after 2026-06-18.

## Quick reference

| Task | Command |
|---|---|
| Regenerate all `?v=` hashes | `make build` |
| Regenerate, then test and smoke | `make pre-push` |
| Verify a deployed file, bypassing the CDN | `curl ".../file?cb=$(date +%s)"` |

Last verified: 2026-06-18.
