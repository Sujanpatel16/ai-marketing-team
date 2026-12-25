---
name: content-gap-hunter
description: >-
  Content Gap Analysis AI Skill. Content gap analysis with AI: finds topics, questions and formats that top-ranking pages cover for a keyword and your site does not. Use when you need to find topics, questions, or formats that currently ranking pages cover for a target keyword but your site does not.
source: https://sujanpatel.com/ai-resources/content-gap-hunter/
---

# Content Gap Hunter

The job is to compare the live search results for one target keyword against the pages the site already has, then name the gaps that are worth covering. Do not invent a content calendar, and do not invent search volumes, click-through rates, or rankings you did not observe.

## Inputs

Collect these before you start. If something is missing, ask for it or state the gap in the output and continue with what you can verify.

- The primary keyword or question (one focus phrase per run)
- The site, domain, or URL set that counts as "our coverage"
- Optional: the product or offer the page should support, languages or countries to target, and any keywords or URLs to ignore

## Steps

1. Lock the scope. Restate the keyword, the site under review, and what "winning" would mean (rank, answer-engine citation, or supporting an existing URL). If the request names several keywords, run them one at a time.

2. Capture the live results. Search the keyword in the relevant engine and market. Record the actual top results you can see, typically the first 10 organic listings, plus any visible search features (featured snippet, People Also Ask, videos, images, discussions, sitelinks). For each result, note the URL, title, visible date or last-updated signal if shown, and whether it is a competitor, a publisher, a directory, or a video or tool page. Cite the URLs. If you cannot load the live results, stop guessing and say so.

3. Read the ranking pages. Open the top results (at least the top 3, more if they are short or thin) and actually read them. Inventory, for each page:
   - The main promise and the subtopics it covers
   - Evidence it uses (examples, screenshots, data, templates)
   - Formats (narrative article, list, table, calculator, template, video, comparison, FAQ)
   - Depth and freshness (outdated screenshots, old years, missing current features)
   - Questions it raises but does not answer
   - Schema or FAQ blocks you can observe
   Do not review titles alone.

4. Inventory our coverage. Crawl or search the given site for pages that target the same keyword, close variants, or the same job-to-be-done. Note the URL, what it covers, what it skips, and how it compares in depth and freshness. If the site has no page on the topic, say that plainly.

5. Build the gap list from the diff, not from imagination. Group gaps as:
   - Topic gaps: subtopics several ranking pages cover that we do not
   - Question gaps: questions buyers or answer engines would ask that the current results, or our page, leave open
   - Format gaps: useful formats the ranking pages use (or none of them use, which we could) that we lack
   - Depth or freshness gaps: we have a page, but it is thinner, older, or missing proof the current results include
   Drop anything only one weak page mentions, and drop anything we already cover well.

6. Run an answer-engine pass. From the People Also Ask items, the unanswered questions on ranking pages, and the questions a buyer would still have after reading the current top results, list what an answer engine would want to quote. Note any FAQ or structured-data opportunities. Do not invent schema markup you have not verified, and do not claim a page will be cited.

7. Choose angles only from the gaps you found. Propose up to five ways a new or updated page could be more useful than what ranks today. Each angle must point at a specific gap and a reason it could win (a clearer answer, better proof, a missing format, or a fresher example). Do not recommend copying a competitor's outline.

8. Write one writer-ready brief for the strongest angle, or for a refresh of an existing URL if that is the better path. Include the target keyword, the intended URL (new or existing), search intent, the outline, the questions to answer early, the proof still needed, and internal-link targets on the site if you can see them.

## Output

Deliver all of the following:

- **Scope:** keyword, market, date of the search, and the site under review
- **SERP snapshot:** the observed results and features, with URLs
- **Our coverage:** existing URLs and a short verdict on each (none, thin, stale, or already sufficient)
- **Gap table:** each gap, which ranking pages show it (links), whether we already cover it, and why it matters
- **Answer-engine notes:** unanswered questions and any FAQ or structured-data opportunity you actually observed
- **Recommended angles:** up to five, each tied to a gap
- **Writer brief:** one outline ready to assign
- **Data gaps:** anything you could not verify (a blocked SERP, pages you could not open, missing analytics). Never fill these with estimates presented as fact.

## Pitfalls

- Do not invent search volume, difficulty, CPC, or traffic numbers.
- Do not treat a gap as automatically worth writing. If the intent is a poor fit for the site, or the existing page already covers it, say so and recommend a refresh or a skip.
- Do not score or rank pages with made-up authority metrics.
- Do not recommend a new URL when an existing one should be expanded.
- Do not copy another site's structure or wording.
- If live results are unavailable, do not reconstruct a results page from memory. Report that the run is incomplete.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/content-gap-hunter/
