# Certificates (GitHub Pages behind Cloudflare)

This page explains the two certificates in play for `www.proton-pulse.com`, why the origin one keeps expiring, and the two ways to deal with it. Reach for it whenever the status page cert card or `make check-cert` shows something you want to understand.

## The two-hop model (read this first)

A request to the site crosses two separate TLS connections, and your browser only ever sees the first one:

```
Your browser  --TLS #1-->  Cloudflare edge  --TLS #2-->  GitHub Pages origin
                  |                                |
             YE2 edge cert                    R13 origin cert
          (valid, auto-renewed)            (the one that expires)
```

- TLS #1 (browser to Cloudflare): Cloudflare presents its own Let's Encrypt cert (`YE2`). Cloudflare auto-renews it, and it is the only cert a browser validates. This is why `about:certificate` shows a valid cert even when the origin cert is expired. Clearing cookies or cache changes nothing here, because the cert is exchanged during the handshake, before any HTTP.
- TLS #2 (Cloudflare to GitHub): a separate internal handshake you never see. GitHub Pages presents its own Let's Encrypt cert for the custom domain (`R13`). Whether an expired one here hurts depends entirely on Cloudflare's SSL mode (below).

So "my browser shows a valid cert" and "the origin cert is expired" are both true at once. They are different certs on different hops.

## Why the origin cert keeps expiring

GitHub renews the origin cert through a Let's Encrypt ACME HTTP-01 challenge: Let's Encrypt requests `http://www.proton-pulse.com/.well-known/acme-challenge/...` and that request has to reach GitHub directly. When Cloudflare's proxy is on (orange cloud), Cloudflare intercepts the challenge and GitHub never answers it, so validation fails. GitHub parks the cert in `https_certificate.state = "bad_authz"` ("the ACME authorization is in a bad state, we need to start over") and stops trying. The old cert then ages out and stays expired.

Check the live state any time:

```bash
make check-cert
```

It prints the edge cert, the origin cert, and GitHub's ACME state, without touching anything.

## What a 526 actually is

Cloudflare's SSL/TLS mode decides whether the expired origin cert matters:

- Full (non-strict): Cloudflare does not validate the origin cert on hop #2. An expired origin cert is tolerated, visitors get the valid edge cert, and there is no outage.
- Full (strict): Cloudflare validates the origin cert. Expired or wrong-name and it refuses the backend, returning a 526 to visitors (served over its own valid edge cert, so the error page itself loads fine).

The July 2026 outage was a 526: the origin cert expired while Cloudflare was validating it.

## Two ways to handle it

### Path A: make the origin cert irrelevant (recommended)

Pin Cloudflare SSL/TLS to explicit Full (non-strict) and leave it there. Cloudflare stops validating the origin cert, so it can stay expired forever with zero visitor impact, and Cloudflare keeps auto-renewing the only cert that reaches users. There is nothing to renew and nothing to schedule.

Steps: Cloudflare dashboard, `proton-pulse.com` zone, SSL/TLS, Overview, Configure. Select Full, the option that reads "No certification validation. Accepts any certificate." Confirm the site returns 200 with `make check-cert` or `curl -sI https://www.proton-pulse.com/version.json`.

Do NOT use "Automatic SSL/TLS (recommended)" for this site. Automatic scans the origin and upgrades to the most secure mode it supports, which means it quietly moves to Full (Strict) whenever the origin cert looks valid. The moment that cert expires, strict validation fails and every visitor gets a 526 until Cloudflare notices and downgrades. That intermittent behavior is exactly the July 2026 outage. Explicit Full never validates the origin, so it cannot happen.

Do NOT run Path B (renew the origin cert) while on Automatic either. A freshly valid origin cert makes Automatic upgrade back to Strict, and then it 526s again ~90 days later when the cert expires. For a proxied GitHub Pages site, explicit Full (non-strict) is the only stable mode.

This is the low-friction default. The cert card will show the edge cert as Valid and list the origin cert as expired but not visitor-facing.

### Path B: keep strict, actually renew the origin cert

Only needed if you want Cloudflare validating the origin. Because the proxy blocks ACME, renewal means briefly turning the proxy off so GitHub can complete the challenge:

```bash
make renew-certificate
```

That runs `scripts/renew-github-pages-cert.sh`, which:

1. Reads current cert state via `gh api repos/mdeguzis/proton-pulse-web/pages`.
2. If `state = approved` with more than 14 days left, ensures `https_enforced=true` and exits.
3. Otherwise prints the Cloudflare steps below and waits for you.
4. Polls the Pages API every 30s until `state = approved` (up to 15 min).
5. PUTs `https_enforced=true`.

The manual Cloudflare steps (no CF token lives in this repo, so the script cannot flip the cloud for you):

1. Cloudflare dashboard, `proton-pulse.com` zone, DNS, Records.
2. Find every record targeting `mdeguzis.github.io` (usually `@` and `www`).
3. Turn each orange cloud grey ("DNS only") to disable the proxy.
4. Wait 30 to 60 seconds, then return to the terminal and press ENTER.
5. Once the script reports `approved`, turn the grey clouds back orange.
6. SSL/TLS, Overview, set the mode you want. Full (strict) now works because the origin cert is valid again.

The catch: because the proxy blocks auto-renewal, Path B has to be repeated roughly every 90 days. Path A avoids that entirely, which is why it is the default recommendation.

## How the status page monitors this (#359)

A scheduled workflow (`.github/workflows/cert-monitor.yml`) runs `scripts/cert-monitor.sh` every 6 hours and writes `cert-status.json` plus an append-only `cert-history.json` to gh-pages. It records both certs (edge read by connecting to the domain, origin read by connecting to a GitHub Pages IP with SNI) and GitHub's own ACME state. The GitHub state read uses the built-in Actions `GITHUB_TOKEN`, which can read the repo's own Pages info, so there is no PAT and nothing to rotate.

The status page cert card reads those files directly. The edge cert drives the headline (it is what visitors validate), the origin cert and the ACME state show as context, and a burndown graph tracks days until expiry. Because the expiry dates are public (anyone can read a served cert), all of it lives on the public status page rather than behind an admin gate.

This replaces the earlier reactive-only approach that waited for a 525/526. That never warned about the July outage, because Cloudflare tolerated the expired origin cert right up until validation flipped strict.

## Related

- `scripts/cert-monitor.sh` and `scripts/check-cert.sh` -- the probe and the local diagnostic.
- `scripts/renew-github-pages-cert.sh` -- the Path B walkthrough script.
- `js/status/main.js` -- status page cert card (`renderCertCard`, `renderCertBurndown`).
- `workers/edge-status/index.js` -- the separate site probe (`classifySiteStatus` handles 525/526).
- `Restore-Runbook.md` -- full disaster recovery.
