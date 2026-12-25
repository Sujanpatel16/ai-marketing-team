---
name: modern-web-predeploy-checklist
description: >-
  Website Pre-Launch Checklist AI Skill. AI skill for a website pre-launch check: Lighthouse and speed audit, security headers, accessibility and layout, based on Chrome's Modern Web Guidance. REQUIRED for every agent before and after publishing any new or changed web page (landing pages, websites, WordPress or blog pages, free tools, product UI): a mandatory Lighthouse and speed audit plus Chrome Modern Web Guidance checks for speed, security headers, accessibility and layout. Run it on the draft, then again on the live URL.
source: https://sujanpatel.com/ai-resources/modern-web-predeploy-checklist/
---
# Modern web pre-deploy checklist

**Owner rule (Sujan, Dec 13, 2026):** every new page that any agent creates, on any site or platform (Vercel, Netlify, WordPress, Webflow and others), must pass a speed test and Lighthouse audit before it's called done. This applies to pages you build yourself and to pages you hand off to a builder. A page isn't done until its Lighthouse numbers have been reported.

Reference: GoogleChrome/modern-web-guidance-src (CLI: `npx modern-web-guidance@latest search|retrieve <topic>`). Main guides:
- guides/performance/performance/guide.md
- guides/security/security/guide.md
- guides/accessibility/accessibility/guide.md
- guides/html/html/guide.md
- guides/css/css/guide.md
- guides/performance/optimize-image-priority/guide.md
- guides/visual-design/color/guide.md

## Required gate: Lighthouse and speed audit (every new page)
1. **Run it:** use headless Chrome Lighthouse (`npx lighthouse <url> --output=json --output=html --chrome-flags="--headless=new"`; add `--preset=desktop` for the desktop run). Run all four categories (Performance, Accessibility, Best Practices, SEO) on both mobile and desktop, for every new or changed URL. If the project's handoff folder has a reusable runner script, use it.
2. **Record:** for each URL, record the four scores plus LCP, CLS, TBT, FCP, total page weight and request count. Save the JSON and HTML reports with the project's other files.
3. **Targets (mobile):**
   - Performance 90 or higher.
   - Accessibility, Best Practices and SEO 95 or higher.
   - LCP 2.5 s or less, CLS 0.1 or less, TBT 200 ms or less.
   On a noindex draft, ignore the SEO "page is blocked from indexing" audit only.
4. **Fix or flag:** fix anything under target that's within your control before you publish or hand off. If something can't be fixed, say so in your report: the score, the failing audits, and whether the cause is site-wide (theme, plugins, scripts) or specific to the page.
5. **Live re-run:** after the page goes live, run Lighthouse again on the production URL. Then report a short table to your PM or the owner, with page, mobile and desktop scores, and Core Web Vitals.
6. **Handoffs:** when you hand a page to a builder or developer, put this gate in the brief. After it's live, run the audit yourself.

## Before
- Run Lighthouse mobile on the live pages you'll touch, and save the JSON with the before scores.
- Take full-page screenshots of those pages at 390 and 1440.

## Checklist (on the noindex draft)
1. **Images:** use WebP or AVIF at the size actually shown. Flag any image over about 200 KB and any tiny icon served large.
2. **Load order:** the LCP image gets fetchpriority="high" and is never lazy. Everything below the fold gets loading="lazy" decoding="async". Images inside a closed dialog or pop-up load only when it opens.
3. **Image sizes:** every img, and every picture source with a different aspect, has width and height, so CLS is 0.
4. **Contrast:** text contrast is at least 4.5:1, including small counts and labels.
5. **Charset:** `<meta charset>` comes first in `<head>`.
6. **Safe DOM:** use textContent or createElement instead of innerHTML for messages and any user or form text.
7. **Security headers** (for example a Netlify `_headers` file):
   - X-Content-Type-Options nosniff
   - Referrer-Policy strict-origin-when-cross-origin
   - Permissions-Policy
   - X-Frame-Options DENY plus CSP frame-ancestors 'none'
   - Content-Security-Policy-Report-Only that allows only what the page uses
   Then load every page, open the pop-ups and submit the forms with the request faked, and confirm there are 0 CSP violations.
8. **Indexing:** the draft is noindex (meta tag and X-Robots-Tag), and prod is not.
9. **Layout:** there's no sideways scroll at 390 or 1440, and the screenshots match the before shots except for intended changes. Check that every stylesheet loads, including theme, header and nav CSS, with no mixed-content or wrong-host asset URLs.
10. **Working parts:** all links and downloads return 200, analytics fires, and forms work.
11. **Downloads:** on pages that offer a file for download, the shown content matches the downloadable file.
12. **After scores:** rerun Lighthouse on the same pages and report the before and after numbers you actually saw.

## After prod
Record the rollback deploy id first. Deploy only with the owner's OK (or a standing OK) and after the team's QA pass, unless the owner skips it. Then repeat checks 8-10 and the required Lighthouse gate on the live site.

## Optional one-off
`npx modern-web-guidance@latest legacy-scan .` lists outdated patterns. Use it for review, not as a gate.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/modern-web-predeploy-checklist/
