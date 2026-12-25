---
name: x-research-pack
description: >-
  Research Any Topic on X in Minutes. Researches a topic, person or competitor from public X posts: trends, sentiment, creators and pain quotes. Use when you need to research a topic, person, or competitor from public posts on X, including trends, sentiment, creators, or pain quotes.
source: https://sujanpatel.com/ai-resources/x-research-pack/
---

# X Research Pack

Research a topic, a public figure, or a competitor using public posts on X. Run one mode at a time unless the request clearly needs a combined brief. Use whatever real X search or reading tools you have. If you cannot reach live posts, say so and do not reconstruct a conversation from memory.

This skill covers public posts only. Do not use it to investigate a private individual, to gather non-public information, or to find anything about anyone.

## Inputs

- The research target: a topic, a brand or competitor, a public creator, or a question
- The mode (see below), or enough context to choose one
- A time window (default: the last 7 days, unless the question needs a longer look)
- Optional: languages, markets, accounts to include or ignore, and the decision this research should inform

## Modes

Pick the mode that matches the question:

- **Trends:** What is being discussed right now in this topic, and what changed versus the prior period you can observe?
- **Sentiment and buzz:** How are people reacting to a brand, launch, or event? What is praise, complaint, sarcasm, or confusion?
- **Creators:** Which public accounts are consistently driving the conversation, not just posting once?
- **Pain quotes:** What exact frustrations, workarounds, and unmet needs are people stating?
- **Conversation deep dive:** What is the actual thread of a specific claim, launch, or dispute, including corrections?
- **Claim check:** Can a circulating claim be tied to a primary post, a later correction, or a reliable outside source?

If the user asks for everything, start with trends and pain quotes, then offer a follow-up mode.

## Steps

1. Restate the target, the mode, and the time window. Confirm anything ambiguous before a wide search.

2. Search public posts with several query angles, not one keyword. Include the obvious name or topic, common misspellings or shorthand, product feature names, and phrases people use when they complain or recommend ("does anyone else," "looking for an alternative," "stop doing"). Use the tools available to you (keyword, hashtag, account filters, date bounds). Record the queries you ran.

3. Work from posts you can actually open. Capture, for each useful post: the account, the timestamp, the text or a short excerpt, the permalink, and any relevant engagement you can see. Do not treat a screenshot or a quote-post as the original.

4. Filter hard. Drop ads, obvious engagement bait, bot-like repetition, and posts that only repeat a headline. Prefer first-person experience over commentary about commentary. For people or competitors, keep public-figure and brand accounts in a separate bucket from ordinary users.

5. Cluster what remains. Group posts by theme, not by popularity alone. A highly engaged post can still be unrepresentative. Note when a theme is driven by a single thread or a single account.

6. For sentiment mode, describe the mix in words and examples ("mostly confusion about pricing, a smaller thread of praise for onboarding"). Do not invent percentages, net sentiment scores, or volume charts you did not measure.

7. For creator mode, list public accounts that show up repeatedly with original posts, not just high follower counts. Include why they matter to this topic and link to representative posts. Do not scrape or infer private contact details.

8. For pain quotes, copy short excerpts verbatim, with a link and date. Never paraphrase a complaint into a punchier line and present it as a quote.

9. Say what you could not see: reply-limited posts, blocked search, a missing historical window, or languages you did not cover.

## Output

- **Scope:** target, mode, time window, and queries used
- **What you found:** clustered themes with linked example posts and dates
- **Useful quotes:** verbatim excerpts with links, especially in pain-quote mode
- **Accounts to watch:** public creators or official brand accounts, when relevant
- **What is unclear or disputed:** claims that need a primary source
- **Limits:** data you could not access, and any theme that rests on very few posts
- **Implications:** only those that follow from the posts, tied to the decision in the request

## Pitfalls

- Do not invent posts, engagement counts, or viral status.
- Do not present a handful of posts as what everyone thinks.
- Do not include private or protected posts, direct messages, or personal data beyond a public handle and public text.
- Do not use this skill for stalking, doxxing, or background checks on private people.
- Do not treat quote-posts, screenshots, or summaries as the original source.
- If X tools are unavailable or rate-limited, report a partial result and stop. Do not fill the gap from training memory.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/x-research-pack/
