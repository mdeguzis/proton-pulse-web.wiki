# proton-pulse-web wiki

Documentation for the [proton-pulse-web](https://github.com/mdeguzis/proton-pulse-web) repo and the website at [proton-pulse.com](https://www.proton-pulse.com/).

For the Decky Loader plugin (architecture, system design, developer guide), see the [decky-proton-pulse wiki](https://github.com/mdeguzis/decky-proton-pulse/wiki).

## Pages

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
- [Content Moderation](Content-Moderation) - automated moderation pipeline, admin roles, and flagged report handling
- [Report Notes Formatting](Report-Notes-Formatting) - inline macros (spoiler tags) supported in report notes
- [Design Palette](Design-Palette) - color palette, typography, and UI component reference
- [Site Design Principles](Site-Design-Principles) - layout/grouping rules: cards, subheads, highlight banners
