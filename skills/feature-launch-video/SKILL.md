---
name: feature-launch-video
description: >-
  Feature Launch Video AI Skill. AI skill that makes a short demo video for each feature launch: breaks down a reference video shot by shot, rebuilds it and exports cuts for email and social. Use for every product feature launch, or when asked to make a launch, demo or teaser video: reverse-engineer a strong reference video shot by shot (rea-video), rebuild it in the brand's style for the new feature, and ship cuts for the announcement email (GIF embed), YouTube, social and the in-app pop-up.
source: https://sujanpatel.com/ai-resources/feature-launch-video/
---
# Feature launch video

Every feature launch gets a short demo video. It's embedded in the launch email (as a GIF that links to the video) and published on YouTube, then reused on the site and socials.

## 1. Pick the reference
- Find 2-3 polished launch or demo videos from top SaaS brands or competitors that show one feature clearly (e.g. Attio, Linear, Notion launch clips). Pick the one whose pacing best fits the feature.
- Save the URL and why it was picked.

## 2. Break it down
- Run rea-video (https://github.com/JuneYaooo/rea-video) on the reference to get a shot-by-shot breakdown: timing, shot type, whether each shot was filmed, AI-generated or coded, and how to remake it.
- rea-video may not describe content without a vision model. Fill gaps by checking frames or a contact sheet yourself, and never invent what the reference shows.
- Write breakdown.md: shot list with timings and on-screen text.

## 3. Write the script
- Map each reference shot to a beat of the new feature: problem, the feature doing the work, the payoff moment, end card.
- Give the payoff moment (the thing users care most about) the most screen time and a clear, slow beat. Don't rush it.
- Few words on screen, heavy on visuals. Plain, human copy.
- Note every place the script deviates from the reference, and every line you wrote yourself, so the owner can check them.
- Match the feature's real live status. If the site says Coming soon, the end card can't say it's live.
- Get the script approved before rendering if the feature or claims are new.

## 4. Build it
- Use real product screenshots or captures where possible. If screens are rebuilt or mocked, say so.
- Use the brand's colors, fonts and logo. Sample numbers must be labeled or clearly illustrative; never present invented metrics as real results.
- Render with code (e.g. HTML/Canvas or Remotion plus ffmpeg) so edits are cheap.

## 5. Export the cuts
- 1920x1080 mp4 for YouTube and the feature page.
- 1080x1080 square mp4 for LinkedIn, X and Instagram.
- 1080x1920 vertical if it will run as Shorts or Reels.
- A short looping GIF of the payoff moment, under about 3 MB, for the email embed and the in-app new-feature pop-up.
- A contact sheet for quick review.
- Version files (v1, v2) and never overwrite an approved cut.

## 6. Review
- Send the owner the cuts, the contact sheet and the list of deviations and self-written lines.
- Run it through QA and, for a big launch, a design competition or focus group before it ships.

## 7. Ship (only after the owner approves)
- YouTube: upload with a keyword-researched title, description with a link to the feature page, chapters if over 60 seconds, and a custom thumbnail.
- Launch email: embed the GIF and link it to the YouTube video or feature page.
- Also use it on the feature page, the in-app new-feature pop-up (GIF), the blog announcement post, and X and LinkedIn.
- Nothing is posted, uploaded or published without the owner's explicit approval.

## Output folder
One folder per launch: reference.md, breakdown.md, script.md, the renders, the GIF, the contact sheet and a README listing what's in it and what's still open.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/feature-launch-video/
