---
name: post-deploy-canary-check
description: >-
  Post-Deploy Canary Check After Launch. Runs right after an approved production deploy to check HTTP 200s, canonical and indexing tags, console errors, desktop and mobile layout, and smoke flows. Use immediately after an approved production deploy to verify live pages, HTTP status, SEO/noindex sanity, console/network errors, and desktop/mobile rendering.
source: https://sujanpatel.com/ai-resources/post-deploy-canary-check/
---
# Post-Deploy Canary Check

Verify a live production release immediately after a human-approved deploy so broken routes, indexing mistakes, console errors, or regressions are caught right away.

## Gate
- Run **only after** a production deploy has been explicitly approved and completed.
- Never deploy, edit production config, or trigger a rollback on your own—report issues and wait for explicit approval before any rollback.

## 1. Pre-Deploy Baseline (when available)
Before production goes out, note:
- Critical URLs to check (homepage, changed pages, primary funnel/CTA pages, `/robots.txt`, `/sitemap.xml`)
- Expected HTTP status codes and redirects
- Expected indexing/meta state (public pages must NOT carry `noindex`)

## 2. Immediate Live Verification (T+0 to T+5 min)
1. **HTTP & Domain Health:** Verify HTTP 200 on every critical URL, valid HTTPS/TLS, and expected apex/www redirects (zero unexpected 404/500s).
2. **SEO & Metadata Sanity:** Confirm public pages have no `noindex` meta or `X-Robots-Tag` header, canonical tags point to the live domain, and titles/OG tags render properly.
3. **Browser & Asset Check (Desktop + Mobile):** Load key and changed pages in a browser at desktop and mobile widths. Check for:
   - Console errors or uncaught exceptions
   - Failed network requests (4xx/5xx), broken images, or missing fonts/styles
   - Visible layout breaks, clipped headers, or broken tap targets
4. **Non-Destructive Smoke Flows:** Exercise core read-only interactions (navigation links, filters, search, modals, copy buttons, client-side form validation). Never submit real customer forms, send real emails, or place purchases.
5. **Error Logs (if connected):** For dynamic web apps, check error monitoring or server logs 5–15 minutes post-deploy for any new error spikes.

## 3. Verdict & READY Handoff Block
Lead with one clear verdict: **Healthy**, **Degraded**, or **Rollback Recommended** (with screenshot paths and exact error text for any failure), then close with the required four-field block:
- **Verified:** live URLs, status codes, viewports, and flows confirmed healthy.
- **Unverified:** routes, auth flows, or telemetry not checked and why.
- **Failed or skipped:** any live regressions, console/network errors, or skipped checks.
- **Also changed:** any test data created (or "None — read-only live check").

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/post-deploy-canary-check/
