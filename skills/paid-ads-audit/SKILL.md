---
name: paid-ads-audit
description: >-
  Find Out Why Your Ads Aren't Working and What to Test Next. Plain-English paid ads audit skill covering tracking checks, ad policy pre-screening, creative fatigue, and wasted spend so you stop burning budget. Use when a founder or marketer wants to find out why their Meta, Google, LinkedIn, or TikTok ads are underperforming and what to test next in plain English. Covers a tracking backup check, ad policy pre-screen, creative fatigue watchlist, wasted-spend check, and next 3 creative/landing-page tests. Never changes live ad spend or bids without explicit human approval.
source: https://sujanpatel.com/ai-resources/paid-ads-audit/
---

# Paid Ads Audit

This skill audits an active or recently paused paid ad account (Meta, Google, LinkedIn, YouTube, or TikTok) in plain English so a beginner can spot wasted spend, broken tracking, tired creative, and policy risks in 15 minutes—and walk away with 3 clear fixes to test next.

## Inputs
- Platform(s) being audited (Meta, Google, LinkedIn, TikTok, or YouTube)
- Last 30 days of campaign/ad-set performance (CSV export or pasted summary: spend, impressions, clicks, CTR, CPC, conversions, CPA/ROAS, frequency)
- Active ad copy, headlines, and landing page URL(s)
- Target cost per lead or cost per acquisition (so we know what "good" looks like)
- Conversion tracking setup (pixel/tag + whether server-side or CRM backup tracking is on)

## Steps
1. **Run the tracking backup check first.** Before trusting any ad number, verify that conversion events actually fire on the thank-you page or CRM, and check whether there is a backup source of truth (UTM parameters in your CRM, form hidden fields, or server-side tracking) in case browser cookies drop. If tracking is broken, flag that as Fix #1—do not optimize blind.
2. **Pre-screen for ad policy traps.** Scan active and draft ad copy and landing pages for common rejection triggers: "you/your" personal attribute callouts (e.g., "Struggling with debt?"), unverified income or health claims, mismatched landing-page domains, or missing privacy/terms links.
3. **Spot wasted spend immediately.** Flag campaigns, ad sets, search terms, or placements that spent meaningfully above your target CPA (typically 2x+ target CPA with zero conversions) or sent high clicks with near-zero landing-page conversion. List the exact budget leaks in plain dollars.
4. **Build the creative fatigue watchlist.** Flag ads with rising frequency (generally >3.0 on cold social audiences), falling click-through rate over the last 14 days, or rising cost per click. Separate "ad problem" (low CTR) from "landing page problem" (good CTR, poor conversion rate).
5. **Check ad-to-landing-page message match.** Compare the ad's promise against the first screen of the landing page. If the ad promises a free template or specific pain fix and the page opens on a generic homepage, flag it.
6. **Prioritize the next 3 tests.** Give the owner a ranked 3-item test plan: one quick stop-the-bleeding cut, one fresh creative angle (pair with `ad-that-doesnt-sound-like-ad`), and one landing-page or tracking fix. Stop and require explicit human approval before pausing campaigns, editing budgets, or publishing new ads.

## Output
- **Executive snapshot:** total 30-day spend, blended CPA vs. target, and the #1 bottleneck (tracking, creative, targeting, or landing page)
- **Tracking & policy check:** pass/fail items with plain-English fixes
- **Wasted spend table:** exact ad sets/keywords leaking budget and how much to reallocate
- **Creative fatigue watchlist:** ads to refresh first and why
- **Top 3 next tests:** concrete hypothesis, what to change, and how to judge pass/fail

## Checks
- Never recommend changing live ad budgets, bids, or campaign status automatically—human approves every spend change.
- Every dollar figure and percentage comes directly from the provided data; never invent metrics.
- Plain English throughout—explain any metric (CTR, CPA, frequency) in one simple phrase when used.

## Anti-patterns
- Blaming the ad platform algorithm before checking whether conversion tracking is firing or the landing page matches the ad.
- Pausing every ad at once instead of cutting clear leaks and testing one variable at a time.
- Writing 10 tiny headline tweaks when the real issue is creative fatigue or a weak offer.

## Free giveaway: The 5-Minute Pre-Spend Sanity Check

- [ ] **Tracking backup:** Do leads show up in both the ad dashboard AND your CRM/spreadsheet with UTMs?
- [ ] **Message match:** Does the landing page headline repeat the exact promise from the ad?
- [ ] **Policy check:** Any guaranteed-result claims or "are you struggling with [sensitive trait]?" phrasing?
- [ ] **Fatigue check:** Is cold-audience frequency climbing above 3 while clicks drop?
- [ ] **Leak cap:** Did any ad set spend 2x your target CPA with zero leads?

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/paid-ads-audit/
