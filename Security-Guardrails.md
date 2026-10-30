# Security Guardrails

Passive safety nets in this repo. Everything on this page is automated so the security posture doesn't depend on any human noticing an event in time.

## Vulnerability disclosure policy (#313)

The full policy lives in [`SECURITY.md`](https://github.com/mdeguzis/proton-pulse-web/blob/main/SECURITY.md) at the repo root.

Highlights:

- Preferred report channel is a [private GitHub security advisory](https://github.com/mdeguzis/proton-pulse-web/security/advisories/new). Email fallback is `mdeguzis@gmail.com`.
- Response SLA: acknowledge within 72 hours, initial assessment within one week.
- Coordinated disclosure default: 90 days, negotiable.
- Safe-harbor language for good-faith research.
- The same policy mirrors to [`decky-proton-pulse/SECURITY.md`](https://github.com/mdeguzis/decky-proton-pulse/blob/main/SECURITY.md) so researchers land in one place regardless of which repo they were poking at.

Pinning tests live in [`tests/securityMd.test.js`](https://github.com/mdeguzis/proton-pulse-web/blob/main/tests/securityMd.test.js) so a future edit that drops scope, SLA, or safe-harbor language fails CI.

## Semgrep SAST (#316)

Runs on every push + pull request against `main` / `staging`, plus a weekly cron. Uses three rulepacks:

- `p/typescript` -- TS-specific issues (unsafe `any` casts, unhandled rejects, tainted-flow through the Steam Web API proxies).
- `p/owasp-top-ten` -- XSS sinks, SQLi patterns, SSRF, auth bypass, cookie flag misuse.
- `p/security-audit` -- hardcoded credentials, weak crypto.

Complements CodeQL: CodeQL only fully analyzes our JS, so Semgrep is the SAST coverage for the Deno TypeScript inside `supabase/functions/`. New ERROR-severity finding = merge blocked. False positives get a scoped `# nosemgrep: rule-id` ignore comment with a written justification.

Workflow: [`.github/workflows/semgrep.yml`](https://github.com/mdeguzis/proton-pulse-web/blob/main/.github/workflows/semgrep.yml).

## SBOM + Grype vulnerability scan (#317)

Every push generates a CycloneDX SBOM via Syft and scans it against NVD + GitHub Security Advisories via Grype. Complements `npm audit` (which only covers the npm advisory DB) by adding coverage for bundled / transitive / CDN-loaded dependencies.

- Fails the build on any high or critical finding (same policy as `npm audit`).
- SBOM uploaded as a workflow artifact; retained 90 days for post-hoc "what did we ship?" audits.
- GitHub consumes CycloneDX SBOMs natively via the dependency graph, so this also feeds Dependabot with richer signal.

Workflow: [`.github/workflows/sbom.yml`](https://github.com/mdeguzis/proton-pulse-web/blob/main/.github/workflows/sbom.yml).

## Per-IP rate-limit abuse alerts (#320)

The aggregate 429 check in `security-monitor.mjs` catches site-wide storms but misses one persistent attacker who trips the limit repeatedly from the same source. A per-IP variant runs in the same hourly pass, groups last-hour 429s by client IP, and files a `security`-labeled issue if any single IP crosses `RATE_LIMIT_ABUSE_THRESHOLD` (currently 50 trips/hour).

The existing `discord-issues.yml` workflow picks up new issues automatically, so no separate Discord webhook is needed for the alert to land in the security channel. When the alert fires, the issue body lists the top 10 offenders with their trip counts so the response is a WAF or DNS-provider block, not a code change.

Script: [`.github/scripts/security-monitor.mjs`](https://github.com/mdeguzis/proton-pulse-web/blob/main/.github/scripts/security-monitor.mjs).

## Quarterly backup restore drill (#322)

Backups are signed and pushed to `mdeguzis/proton-pulse-data-backup` on every schema change (see [Restore-Runbook](Restore-Runbook)). Backups that have never been restored are hope, not recovery. A scheduled workflow files a fresh drill-checklist issue every 90 days (1st of Jan / Apr / Jul / Oct) so the restore path stays proven against a scratch Supabase project. Closing the issue records the drill outcome.

Workflow: [`.github/workflows/restore-drill-reminder.yml`](https://github.com/mdeguzis/proton-pulse-web/blob/main/.github/workflows/restore-drill-reminder.yml).

## CSP connect-src whitelist (per page)

Every HTML page ships a meta `Content-Security-Policy` tag. Adding a new remote origin (script, connect-src, img-src) requires updating the tag on the pages that call it. Current non-obvious entries:

| Page | connect-src origin | Why |
|---|---|---|
| `status.html` | `https://www.githubstatus.com` | vendor status card polls GitHub Pages + Actions component health |
| `status.html` | `https://www.cloudflarestatus.com` | vendor status card polls Cloudflare Workers, KV, CDN, DNS health |
| `status.html` | `https://pp-edge-status.mdeguzis.workers.dev` | Cloudflare Worker that caches edge-fn health signal |
| all pages | `https://ilsgdshkaocrmibwdezk.supabase.co` | Supabase REST + edge functions |
| all pages | script-src `https://static.cloudflareinsights.com` + connect-src `https://cloudflareinsights.com` | Cloudflare Web Analytics beacon (#436). Cloudflare Pages auto-injects `beacon.min.js` which POSTs RUM data to `cloudflareinsights.com`; the CSP was blocking both (96 script-src-elem violations in one day) so Web Analytics recorded nothing. First-party Cloudflare origin, no third-party data sharing |
| `admin.html` | steamstatic (akamai/fastly/cloudflare), `images.gog-statics.com`, `cdn1.epicgames.com`, `cdn2.unrealengine.com`, `cdn.steamgriddb.com`, `cdn2.steamgriddb.com`, `images.pcgamingwiki.com` | Box Art Manager's Probe All does `fetch()` HEAD probes against every cover CDN; `connect-src` (not `img-src`) governs `fetch()`, so without these every probe died with a CSP violation |

img-src additions (2026-07-25, all card-rendering pages): `https://cdn1.epicgames.com` + `https://cdn2.unrealengine.com`. `nonsteam-images.json` points ~6,800 Epic covers at cdn1.epicgames.com; before this every Epic cover was CSP-blocked at render. All cover CDNs verified to send `access-control-allow-origin: *`.

Related, not CSP: every cover-art `<img>` loader sets `referrerpolicy="no-referrer"` because `images.pcgamingwiki.com` hotlink-blocks by Referer (allows referrer-less embeds). This slightly reduces outbound information leakage to image CDNs as a side effect.

Regression tests pin the origins so a future CSP edit that drops one fails locally instead of silently in prod:
- `tests/statusCsp.test.js` covers `status.html`
- `tests/steamImgFallback.test.js` covers the cover-CDN img-src set on card pages + the admin connect-src probe list
- `tests/cloudflareInsightsCsp.test.js` pins the Cloudflare Web Analytics beacon origins on every CSP-bearing page

## Issue + PR attachment scanner (#228)

**What it does.** Every `issues.opened`, `issue_comment.created`, and `pull_request_review_comment.created` event fires a workflow that:

1. Extracts every GitHub user-attachment URL from the body.
2. HEADs each URL and downloads (up to 16 MB) to hash it.
3. Sends the SHA256 to VirusTotal's `/api/v3/files/{sha256}` endpoint. **Hash-only**, no upload of content.
4. Flags any attachment where:
   - VirusTotal has one or more malicious engine hits, OR
   - The file starts with a Windows PE header (`MZ`) regardless of extension, OR
   - The extension is in the known-executable set (`.exe`, `.msi`, `.scr`, `.ps1`, `.jar`, `.apk`, `.dmg`, `.sh`, ...).
5. On a flag:
   - Hides the offending comment via GraphQL `minimizeComment` (classifier: `ABUSE`).
   - Applies the `security-review` label to the issue.
   - Posts a summary on the issue pinging the repo owner with SHA256s and reason strings.

The repo owner's own attachments are exempt (`github.actor != github.repository_owner`) so the workflow can't lock you out of your own repo.

**What it does NOT do.**

- Never uploads issue content anywhere. VirusTotal receives only a hash.
- Never executes the file. Analysis is limited to header sniffing + hash lookup.
- Doesn't touch existing accepted attachments; only fires on new / edited posts.
- Doesn't block first-time contributors on legitimate content (screenshots, logs, plain-text traces, PDFs, archives -- all left alone).

**Files.**

- `.github/workflows/scan-issue-attachments.yml` -- trigger + permissions.
- `.github/scripts/scan-attachments.mjs` -- runtime logic (HTTP, GraphQL, decisions).
- `.github/scripts/scan-attachments-lib.mjs` -- pure helpers, unit-tested.
- `tests/scanAttachments.test.js` -- pins URL extraction, extension policy, VirusTotal response parsing, and the workflow YAML contract.

**Secret required.**

- `VT_API_KEY` -- VirusTotal API key. Free tier gives 500 hash lookups per day, which is far above the traffic this project sees. See [Secrets and Environment](Secrets-and-Environment) for how to set it and where to get one.

If `VT_API_KEY` is unset, the workflow degrades gracefully: it still applies the extension-only policy (blocking bare `.exe` etc. from non-owners), but skips VirusTotal lookups.

**Signature of an incident.** The `wapebacoko` submission on issue #226 is the reference example:

- 2.9 MB `metadata_fix_v2.exe`.
- Static analysis showed a Windows credential stealer (Go-compiled, `LogonUserW`, `AdjustTokenPrivileges`, `NetUserAdd`, `DuplicateTokenEx` imports, obfuscated main package name, zeroed compile timestamp).
- SHA256: `d85d164e46fabb085609f2586e8fec364539a6ec81f74659f0cb28ac76e7880b`.

The scanner is designed to catch that exact class of upload: extension-only alone would flag it, and VirusTotal has multiple engines that recognize the payload.

**False positives.** If the scanner hides a legitimate attachment:

1. Re-open the hidden comment via the GitHub comment `...` menu.
2. Remove the `security-review` label from the issue.
3. If the attachment was a legitimate non-owner upload of an executable, add a note to the issue explaining why it was expected.
4. Consider adding the URL host or an extension exemption in `scan-attachments-lib.mjs` if the same false positive pattern shows up more than once.

The hide is always reversible; there is no automated ban or ownership removal.

**Related.**

- Memory rule "never extract/execute untrusted GH issue attachments" (session policy for me).
- Issue #225 (resilience -- same "don't rely on humans catching every issue" theme).
- [[Secrets-and-Environment]] -- where `VT_API_KEY` lives.

## Report writes and flagging (RLS, 2026-10-29)

Reports in `user_configs` can only be changed by their owner. Flagging is the one thing anyone can do to someone else's report, and it never writes the row from the browser. The site calls the `submit_flag` RPC, which inserts into `flagged_reports`, and the `trg_sync_user_configs_is_flagged` trigger sets `is_flagged` on the report.

Until 2026-10-29 there was also an UPDATE policy on `user_configs` named "Anyone can flag a report". Its USING clause was `true` and its check only required `is_flagged = true` on the new row, so a caller with the public anon key could rewrite any column of any report as long as it also set the flag. Migration `20261029230000_drop_user_configs_anyone_can_flag_update.sql` dropped it. We found no sign it was ever used: no report had been flagged and the history table showed no edits to ratings or notes.

`tests/rlsRegression.test.js` pins this. An anon caller and a signed-in non-owner both get 0 rows back when they update another report, and the suite fails if any UPDATE policy on `user_configs` has a `true` qual again. When you add a permissive policy anywhere, check what else it lets through. Policies are OR'd together, so a narrow purpose doesn't make a policy narrow.

### Report approvals (2026-10-30)

Only moderators write `report_approvals`. The pipeline approves with the service key, which skips RLS. Admins approve from the Pending tab with the `manage_reports` permission. A signed-in owner can delete the approval on their own report so an edit gets reviewed again. Reading stays public because the pending badge needs it.

Before 2026-10-30 the table had a `FOR ALL` policy with `true` on both sides, named as if it were for the service role. The service role never needed it, so all it did was let the anon key approve any report. Migration `20261030010000_lock_report_approvals_writes.sql` replaced it and revoked anon's write grants. The tests in `tests/rlsRegression.test.js` check that anon gets permission denied, that a signed-in non-moderator changes nothing, and that no permissive write policy is left on the table.

## Security tab alerts -- proactive poll (#432)

CI already fails PRs on npm audit, CodeQL analyze, Semgrep, and SBOM+Grype during the build. But alerts that persist in GitHub's Security tab -- open Dependabot advisories, unresolved code-scanning findings, secret-scanning hits -- do NOT fail any build. They sit there until someone loads the tab or reads GitHub's advisory email.

Two mechanisms surface them proactively without any human polling:

### `make security-check` (manual, on demand)

Wraps [`scripts/check-github-security.sh`](https://github.com/mdeguzis/proton-pulse-web/blob/main/scripts/check-github-security.sh). Reads three APIs:

- `repos/{owner}/{repo}/dependabot/alerts`
- `repos/{owner}/{repo}/code-scanning/alerts`
- `repos/{owner}/{repo}/secret-scanning/alerts`

Prints one line per open alert with severity + source + location + URL, sorted critical first. Exits 1 if any critical or high alert is open. Override the fail-severity with `SEVERITY_FAIL=critical` (only critical) or `SEVERITY_FAIL=""` (never fail).

When to run:

- At the start of any session that touches security-relevant surfaces (auth, edge functions, DB access, CSP, secrets, admin, deletion / erasure flows).
- Before opening OR merging any staging -> main PR. Include the summary in the PR comment when non-trivial.
- After any Dependabot merge, lockfile change, or manual dep upgrade.

### Nightly workflow

[`.github/workflows/security-alerts-nightly.yml`](https://github.com/mdeguzis/proton-pulse-web/blob/main/.github/workflows/security-alerts-nightly.yml) runs the same script at 08:00 UTC every day. Fails the workflow run when any critical or high alert is open, which triggers GitHub's built-in Actions failure email to the repo owner. Also uploads a JSON summary artifact (30-day retention) for trend / diff review over time.

Uses only `contents: read` + `security-events: read`. No PAT, no rotating secret.

### Why NO Discord / Slack broadcast

Deliberately absent. The reasoning:

- Broadcasting an unpatched CVE + the affected package to a chat channel accelerates exploitation.
- Discord webhook payloads have been scraped and archived in the wild, so "private channel" is not a trust boundary.
- GitHub's own advisory email + Actions failure email land in the maintainer's inbox on the same schedule (and more reliably than a Discord ping).

This overrides the general "notification links always required" pattern in [[Site-Design-Principles]] for security-advisory content only. Every other run / PR / issue notification keeps the plain-URL rule.

### Responding to a `security-check` failure

1. Load [the Security tab](https://github.com/mdeguzis/proton-pulse-web/security) and identify each open critical / high alert.
2. For a Dependabot alert: upgrade the affected package (`npm install <pkg>@<safe>` or accept the auto-PR), run `make pre-push`, commit.
3. For a code-scanning finding: patch the underlying code, or dismiss with a written justification via the Security tab UI ("false positive" / "won't fix" / "used in tests"). Dismissals are audited -- add a short reason.
4. For a secret-scanning hit: revoke the leaked secret at its source (Supabase, GitHub, whatever), then remove the commit or add the secret to the ignore list via GitHub. The scanner does not remove the secret from git history -- that requires a separate rewrite.
5. Re-run `make security-check`. It should exit 0 before promoting anything to prod.
