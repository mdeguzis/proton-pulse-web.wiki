# GitHub Pages Cert Renewal

When the status page shows one of the site tiles as red with `Origin SSL certificate invalid (Cloudflare 526)` or `Origin SSL handshake failed (Cloudflare 525)`, follow this walkthrough. The whole thing takes about 5 minutes in the common case.

## What actually broke

The custom domain `www.proton-pulse.com` uses a Let's Encrypt certificate that GitHub Pages provisions and rotates via the ACME HTTP-01 challenge. That challenge fires from Let's Encrypt to `http://www.proton-pulse.com/.well-known/acme-challenge/...`, and it needs to reach the origin (GitHub Pages) directly.

Cloudflare's proxy sits in front of the CNAME. When the orange cloud is on, Cloudflare intercepts that HTTP-01 request and serves its own response, so Let's Encrypt fails validation. GitHub records the failure as `https_certificate.state = "bad_authz"` and stops trying. Once the current cert expires, Cloudflare cannot validate the origin cert either and returns 526 to every user.

The recovery is: grey-cloud the record just long enough for GitHub to re-run ACME, then re-enable the proxy.

## The one-command path

From `~/src/decky-proton-pulse-project/proton-pulse-web`:

```bash
make renew-certificate
```

That runs `scripts/renew-github-pages-cert.sh` which:

1. Reads current cert state via `gh api repos/mdeguzis/proton-pulse-web/pages`.
2. If `state = approved` and more than 14 days remain, ensures `https_enforced=true` and exits.
3. Otherwise prints the Cloudflare dashboard steps (below) and waits for you to press ENTER.
4. Polls the Pages API every 30s until `state = approved` (max 15 min).
5. PUTs `https_enforced=true` so redirects come back.
6. Prints the final step: re-enable the orange cloud + set SSL mode to Full.

## The Cloudflare dashboard steps

The script pauses to let you do these by hand. There is no CF API token in this repo, so it cannot flip the cloud icon on your behalf.

1. Log in to https://dash.cloudflare.com/
2. Select the `proton-pulse.com` zone.
3. DNS → Records.
4. Find every record whose target is `mdeguzis.github.io` (typically `@` and `www`).
5. Click the orange cloud on each so it turns grey ("DNS only"). This disables the proxy.
6. Wait 30-60 seconds for propagation.
7. Return to the terminal and press ENTER. The script polls until GitHub says `approved`.
8. Once approved: back in Cloudflare, click the grey clouds so they turn orange again.
9. SSL/TLS → Overview → set encryption mode to **Full** (not "Full (strict)"). GitHub Pages Let's Encrypt certs are trusted but the DNS name on them is `mdeguzis.github.io`, not `www.proton-pulse.com` — "Full (strict)" checks the SNI name and rejects that mismatch, which is exactly what causes 526.

## Verifying the fix

Once the script prints `Done`, verify from the outside:

```bash
curl -sI https://www.proton-pulse.com/version.json | head -5
```

Expect `HTTP/2 200`. If you still see 526, the Cloudflare SSL mode is probably back on "Full (strict)". Recheck step 9.

The status page tile updates within 15 minutes (worker cron cadence). A super-admin can force an immediate re-probe from the "Check now" button on the status page.

## Why we do not proactively warn on expiry

Earlier versions of the edge-status worker read `https_certificate.expires_at` from the GitHub Pages REST API so the status card could go yellow at 14 days out. That path required a PAT on the worker to lift the 60/hr anonymous rate limit. One more secret to rotate, one more blast radius on leak — not worth it for a warning that fires roughly once a quarter and is usually redundant with GitHub's own auto-renewal.

The current design relies on the fetch probe. When the cert breaks in production, Cloudflare returns 525 or 526, the tile flips red, and the status card shows a direct link to this page. No auth, no token, no rotation burden. If you want a proactive warning anyway, a fine-grained PAT with only Pages:Read on the two repos we probe would be the minimum-blast-radius shape — see the security discussion in `Security-Guardrails.md`.

## Related

- `scripts/renew-github-pages-cert.sh` — the walkthrough script.
- `workers/edge-status/index.js` — the site probe (`classifySiteStatus` handles 525/526).
- `js/status/main.js` — status page renderer (`siteReasonLabel`, `renderSiteCard`).
- `Restore-Runbook.md` — full disaster recovery, of which this is one section.
