# TuneIn Security Header Notes — Dec 13, 2026

A quick pass over tunein.com with Chrome DevTools and securityheaders.com, while learning how to read network traffic and security headers.

## What I checked

- Response headers on `https://tunein.com/` (via securityheaders.com, grade C)
- Network requests in Chrome DevTools while browsing and playing a station

## Findings

| Finding | Detail |
|---|---|
| HSTS max-age too short | `Strict-Transport-Security: max-age=300` (5 minutes). Recommended minimum is 2,592,000 (30 days). |
| Missing Referrer-Policy | No header controlling how much of the URL leaks on outbound navigation. |
| Missing Permissions-Policy | No header restricting browser features (camera, mic, geolocation). |
| Minimal CSP | `Content-Security-Policy` only sets `frame-ancestors 'none'`. No script-source allowlist. |

## What's already good

- `X-Content-Type-Options: nosniff` present.
- `X-Frame-Options: DENY` + `frame-ancestors 'none'` — page can't be framed, clickjacking blocked.
- HTTPS enforced behind Cloudflare.

## What I didn't report

- An AI-assisted audit flagged an unsigned JWT (`alg: none`) on an Optable (ad-tech identity) endpoint, plus IP addresses and ad identifiers in third-party requests. I couldn't reproduce the Optable request on reload, and the tracking items are disclosed in TuneIn's own privacy policy — so none of it went to TuneIn's disclosure form. Lesson learned: verify a finding by reproducing it before reporting it.
