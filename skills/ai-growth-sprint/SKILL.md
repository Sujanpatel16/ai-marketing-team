---
name: ai-growth-sprint
description: >-
  AI Growth Sprint: 90-Day Growth Plan Skill. Run one growth sprint with AI, from research to launch: keywords, 6 competitor teardowns, ideas scored out of 20, shipped winners and a speed audit. Use when you want to run one end-to-end growth sprint for a product: pull keywords, tear down 6 competitors on SEO, AI answer engine visibility (AEO) and product, score every idea out of 20, check what already exists, build the winners, ship them with a speed audit, and feed the product gaps you found into the roadmap. Covers the full loop from research to launch.
source: https://sujanpatel.com/ai-resources/ai-growth-sprint/
---
# AI growth sprint

This skill runs one sprint that goes from "what should we do?" to "it's live" for a software product. It finds two kinds of gaps in one pass: content gaps (tools, guides and comparison pages that people search for) and product gaps (features that rivals give customers and you don't). Every idea gets the same score out of 20, the winners get built, and the product gaps go to the roadmap.

For the detailed scoring rubric and the cited, sorted wedge table, use the **wedge-growth-plan** skill. This skill is the wrapper around it: it adds the AEO and product teardown, the build, the ship checks and the product handoff.

## Inputs
- The product's site, pricing page and feature list (what is already built, and at which tier)
- 6 named competitors with live sites and pricing pages
- Semrush access for keywords and competitor top pages
- OpenSEO (or another AI-visibility tool) for a baseline of which brands AI answer engines name
- The product's existing blog posts, tools and pages (so you upgrade instead of rebuild)
- Who builds what: content, free tools, product features, and who approves each
- The owner's constraints (plans, prices or pages that must not change without approval)

## Steps
1. **Frame the sprint.** Write the goal in one line, for example "find what our competitors offer that we don't, in content and in product, then ship the best of it." Note what is out of scope and who signs off before anything goes live.
2. **Pull keywords.** In Semrush, pull volume and difficulty for a set of about 250 terms: competitor and pricing terms ("[rival] pricing", "[rival] alternatives"), free-tool and template terms, and the core feature terms for your category. Save the raw files and note the tool and date on every number.
3. **Tear down 6 competitors on three fronts.** Keep one row per competitor per front:
   - **SEO:** each rival's top pages from Semrush. Mark which are tools, calculators or templates, and which are pricing explainers or comparison pages.
   - **AEO:** run an AI-visibility baseline (for example an OpenSEO pass over neutral questions such as "best [category] alternative") and record which brands the answer engines name and which pages they cite. Save the question list so you can re-run it later.
   - **Product:** read each rival's pricing page, feature list and help center, and write down what it gives customers that you don't. This is how you find missing features. Record the tier, the source URL and the fetch date. A feature you could not verify is "unverified", never assumed.
4. **Build one idea list.** Combine the three fronts into one list: free tools, guides, comparison and alternatives pages, and product features. Merge duplicates and keep a source for every row. Label each row **content** or **product gap**.
5. **Score every idea out of 20.** Use one rubric for all rows, content and product alike, and state it at the top of the output:
   - **Search, 0-6:** keyword volume plus how realistic the term is at your site's size.
   - **Deal impact, 0-8:** how much rivals charge or gate it, plus how many of your target segments need it.
   - **Effort, 1-6, higher is easier:** 6 is already built, 1 is a large or third-party-dependent build.

   The exact bands are in **wedge-growth-plan**. Put the scoring in a script or sheet so the totals can be reproduced, and say which effort sizes are estimates. Sort by total, then by search score.
6. **Check what already exists.** Search your own site and blog for each idea. If a page or tool already covers it, the row becomes "upgrade or promote the existing page", not a new build.
7. **Build the winners.** Take the top scorers and build them, in parallel where you can: the tools and calculators, the guides, and the alternatives and comparison pages, plus a directory page that links the tools together. Each page needs a real use and an editor pass. Do not mass-generate near-identical pages. Making a page unique takes extra research plus the owner's own input and take, so book time for the owner to add it. The goal is a page with its own point of view, not the same feature list everyone else uses.
8. **Ship it right.** Before and after you publish:
   - Run Lighthouse on mobile and desktop for every new page and fix anything under target.
   - Turn on analytics and add the pages to the sitemap the same day.
   - Check that every link works and every page loads without layout shifts at phone width.
   - Release guides and resource pages on a sensible cadence for your site; staggering them is safer than publishing everything at once.
9. **Close the product gaps.** Take the product-gap rows and write them up as roadmap items: the rival evidence, the score, a rough effort, and a suggested order. Hand them to whoever owns the roadmap. Then add the features that are rolling out to your launch plan and to the pages you just built, using wording such as "rolling out now" until each one is live.
10. **Write up the sprint.** Give the owner one short summary: the counts at each stage, the top ideas and their scores, what shipped, and the decisions still waiting on them.

## Output
- The keyword set and the three teardown tables (SEO, AEO, product), with sources and dates.
- One scored idea list with the rubric stated and the script or sheet that produced the totals.
- The list of pages and tools built, with their URLs.
- A Lighthouse table for every new page (mobile and desktop), plus the analytics and sitemap status.
- A roadmap note listing the missing features, each with its rival evidence and score.
- A one-page sprint summary with the decisions needed.

## Checks
- Every number has a tool and a date, and every competitor claim has a fetched source.
- The same rubric was applied to every row, and the script reproduces the totals.
- No idea was built where an existing page or tool already covered it.
- Every new page has Lighthouse results for mobile and desktop, and anything under target is fixed or flagged.
- Analytics fires and the sitemap lists the new pages.
- The product gaps are written up separately from the content work, with evidence.
- Features that are not live yet are described as rolling out, not as shipped.
- Nothing was published, priced or promised to customers without the owner's OK.

## Anti-patterns
- Building from gut feel and scoring afterwards.
- Changing the rubric partway through, or scoring content and product gaps on different scales.
- Doing only the SEO teardown and skipping the product front. That is where the missing features show up.
- Rebuilding a page that already exists.
- Copying the feature list every rival page already has, with no research or owner input to make the page different.
- Publishing pages without a speed and accessibility check.
- Counting every page you shipped as a separate "opportunity". Report the stages honestly: terms pulled, rivals torn down, ideas scored, features found, pages built.
- Promising outcomes. Scores are priorities, not forecasts.

## Example (short)
Helploom, a help desk and live chat product, ran this sprint with an AI team. It pulled 250 keywords in Semrush and tore down the SEO, AEO and product of 6 competitors. That came back with two things: 16 growth ideas to score out of 20, and 9 features Helploom was missing (saved views, round robin, collision detection, snooze, a contact form, proactive messages, automation rules, 2FA and onboarding emails). A "real cost" calculator for the big help desks scored 19; heavy integration projects scored 12 and 13 because effort sank them. The content side shipped in one afternoon: 11 tools (8 free tools plus 3 pricing calculators), 4 guides and 13 alternatives and comparison pages, plus a tools directory. Making those pages unique took extra research and the owner's own input. Every page went through Lighthouse on mobile and desktop, and analytics and the sitemap were set up the same day. The 9 missing features went to the product roadmap and the launch plan and are rolling out now. Work that used to take the team 60 to 90 days became an afternoon.

## Related skills
- wedge-growth-plan: the scoring rubric and the cited, sorted wedge table used in step 5.
- keyword-research: deeper keyword work for a single topic.
- content-gap-hunter: finds content gaps for one keyword.
- competitor-attack-plan: plays a rival to attack; this skill finds and ships gaps.
- product-feature-and-spec-playbook: turns a product gap into a spec.
- modern-web-predeploy-checklist: the speed and Lighthouse gate used in step 8.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/ai-growth-sprint/
