# proton-pulse-web wiki

Documentation for the [proton-pulse-web](https://github.com/mdeguzis/proton-pulse-web) repo and the website at [proton-pulse.com](https://www.proton-pulse.com/).

For the Decky Loader plugin (architecture, system design, developer guide), see the [decky-proton-pulse wiki](https://github.com/mdeguzis/decky-proton-pulse/wiki).

## Get involved

New contributor? Start here:

1. Read the [Developer Guide](Developer-Guide) for local setup and the pre-push gate.
2. Read the [Web Deploy Workflow](Web-Deploy-Workflow) for how feature branches flow through `staging` before hitting production.
3. **Open PRs against `staging`, not `main`.** `main` is production only, and every user-facing change is verified on the staging site before promotion.
4. Push to `staging` to preview at https://staging.proton-pulse.com (auto-deploys via `publish-shell.yml`). The About page shows the deployed version + short SHA so you can confirm the build.
5. Look through the [open issues](https://github.com/mdeguzis/proton-pulse-web/issues) for something to pick up, or file one describing what you want to do.

## Pages

- [Restore Runbook](Restore-Runbook) - if the current maintainer walks away tomorrow, this is the page a stranger reads to bring the whole stack back up on their own account and infra
- [Developer Guide](Developer-Guide) - local setup, pre-push gate, staging workflow, all Makefile targets
- [Secrets and Environment](Secrets-and-Environment) - every secret this project reads (Supabase edge fns, GitHub Actions, Discord webhooks), where each lives, and how to rotate
- [Workflow Dispatch Inputs](Workflow-Dispatch-Inputs) - standardized `app_ids` / `issue_id` / `dry_run` inputs across every pipeline workflow, plus the back-comment paper trail
- [Security Guardrails](Security-Guardrails) - passive safety nets: attachment scanner that hash-lookups + hides + labels suspicious uploads on issues + PR comments
- [Web Deploy Workflow](Web-Deploy-Workflow) - end-to-end release flow: feature branches, staging, and production; branching and issue rules
- [Caching and Cache Busting](Caching-and-Cache-Busting) - how `?v=` content hashes invalidate browser and CDN caches, the service worker image cache (cache-first + stale-while-revalidate) with its admin hit-rate analytics, and how to verify a deploy
- [Data Pipeline](Data-Pipeline) - GitHub Actions CI/CD pipeline that builds and deploys game data
- [Store APIs and Images](Store-APIs-and-Images) - Steam / GOG / Epic API endpoints, header image URL chains, content descriptors for the adult filter, and the store URL parser
- [Steam Depot Data](Steam-Depot-Data) - how SteamDB gets per-OS depot dates, what PICS actually returns, and our staged plan to replicate it (steamcmd nightly -> manifest_id history -> persistent PICS listener). Consult before any depot / version / manifest work
- [Delisted Detection](Delisted-Detection) - multi-signal detection of Steam apps that have been pulled from the store
- [Steam Library and Drafts](Steam-Library-and-Drafts) - signed-in user features: Steam library sync, verified-owner attestation, cloud report drafts, replaced-appid detection
- [API Reference](API-Reference) - Supabase REST endpoints and query shapes used by the site and plugin
- [Supabase Voting](Supabase-Voting) - voting table schemas, RLS, and TrackedConfig fields
- [Steam Auth Flow](Steam-Auth-Flow) - Steam sign-in flow used by the static site
- [User Policies](User-Policies) - canonical lifecycle rules: 30-day edit window, unpublish vs delete, anonymization, approval re-review
- [Content Moderation](Content-Moderation) - automated moderation pipeline, admin roles, and flagged report handling
- [Report Notes Formatting](Report-Notes-Formatting) - inline macros (spoiler tags) supported in report notes
- [What Works? modal](What-Works-Modal) - per-game modal that aggregates common fixes, Proton versions, and launch options from the loaded reports (client-side, no pipeline)
- [Design Palette](Design-Palette) - color palette, typography, and UI component reference
- [Site Design Principles](Site-Design-Principles) - layout/grouping rules: cards, subheads, highlight banners
- [Admin Analytics Tab](Admin-Analytics-Tab) - site traffic analytics: the `site_events` tracker contract, the `admin_analytics` RPC, bot + traffic-source identification, staging exclusion and page normalization, and Cloudflare Web Analytics
- [Admin Logging Tab](Admin-Logging-Tab) - in-browser ring buffer of every frontend log + ppTrack call, filterable in `/admin.html`; the mobile debugging workflow that replaces remote devtools
- [Admin Deployments Tab](Admin-Deployments-Tab) - last 15 deploy runs across the four deploy workflows in one view; answers "is my push live yet?" without cross-referencing `gh run list`
