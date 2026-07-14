# Safety and Security

Proton Pulse handles Steam identities and user-submitted data. This page documents what we do to keep things secure, and what automated scanning runs continuously on the project.

## What we store

- Your Steam display name and avatar (public Steam profile info)
- Hardware specs (CPU, GPU, RAM, OS) when you submit a report
- Compatibility ratings and notes you write
- Your Steam library (list of owned app IDs, used for the My Library filter)

We do not store your email, IP address, real name, or any payment info. Your Steam password never touches our systems. Authentication uses Steam OpenID, which means you log in directly with Valve and we receive a verified Steam ID back.

## Authentication

Sign-in uses Steam OpenID 2.0 via a Supabase Edge Function. The flow:

1. You click Sign In, which redirects to Steam's login page (on `steamcommunity.com`)
2. Steam verifies your credentials and redirects back to our callback
3. Our callback verifies the OpenID assertion with Valve's servers
4. A session token is issued and stored in your browser

At no point does Proton Pulse see or store your Steam password. The session token expires and must be refreshed by re-authenticating.

## Automated scanning

These run continuously on every push and PR:

| Scanner | What it checks | Frequency |
|---------|----------------|-----------|
| CodeQL (GitHub Advanced Security) | Static analysis for XSS, injection, auth bypass patterns in JS/TS | Every push to main/staging, weekly scheduled |
| Dependabot | Known vulnerabilities in npm and pip dependencies | Daily |
| npm audit | High/critical CVEs in the dependency tree | Every PR, push to main/staging |
| Attachment scanner | Malware in issue/PR uploads via VirusTotal hash lookup + PE header sniffing | Every issue/comment created |

See [[Security-Guardrails]] for details on the attachment scanner.

## Row-Level Security (Supabase)

Every database table uses Supabase RLS policies. Users can only read/write their own data. Specifically:

- You can only delete your own reports (verified by matching your user ID)
- Your Steam library, system profiles, and preferences are private to your account
- Admin actions require explicit permission grants (stored in an admins table with granular roles)
- Public data (compatibility reports, ratings) is read-only to everyone, write-only by the author

## Content Security Policy

The site ships a Content Security Policy that restricts script sources, prevents inline script injection, and limits which domains can load resources. This mitigates XSS even if a bug allows HTML injection.

## Pen testing

Manual security audits are conducted periodically. Each audit gets its own wiki page with findings, status, and remediation timeline:

- [[Pentest-2026-07-14]] - Initial comprehensive audit (auth flow, RLS, XSS, edge functions, data pipeline)

## Responsible disclosure

If you find a security issue, please report it privately via GitHub's Security Advisories tab on the repository, or email mdeguzis@gmail.com directly. Do not open a public issue for security vulnerabilities.

## AI-assisted development

Parts of this project use AI tools for code generation and review. All AI-generated code goes through the same PR review, automated scanning, and manual testing as human-written code. The security scanners listed above run on every change regardless of who or what wrote it.
