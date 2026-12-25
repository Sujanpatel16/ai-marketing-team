---
name: illustrated-childrens-book-production
description: >-
  Make an Illustrated Children's Book With AI (Skill). AI skill that takes a kids' picture book or graphic novel from idea to outline, script, character sheets, page art, lettering and print-ready files. Use when making an illustrated children's picture book or kids' graphic novel with an AI assistant, from first idea through outline, script, character sheets, page art, lettering and print-ready files.
source: https://sujanpatel.com/ai-resources/illustrated-childrens-book-production/
---

# Illustrated Children's Book Production

A step-by-step workflow for making a full-color children's picture book or comic-style graphic novel (ages about 5-10) with AI writing and image tools, ending in files ready for print-on-demand (for example Amazon KDP).

The most important rule: **one maker, one checker.** The person or AI chat that writes and draws the book must not grade its own work. Hand the finished files to a separate checker (see the `childrens-book-qa-check` skill). In our books, self-checked drafts still had dozens to hundreds of defects that an independent checker caught.

## Approval gates (don't skip)

Get the author's sign-off at each gate before moving on. Never draw before the text is approved.

1. Story ideas -> pick one
2. Outline + page plan
3. Full script (text only)
4. Character sheets
5. One sample chapter of finished art
6. Full book -> independent QA -> zero defects -> publish

## Step 1: Starter brief

Collect this before writing anything:

- **Stars:** each main character's name (check spelling now), age, look (skin tone, hair, glasses or not, signature outfit), what they love, and their personality (the brave one, the funny one, the careful one). Ask for reference photos if the characters are based on real kids.
- **Sidekick or pet:** species and look. It must be the same animal on every page.
- **Supporting cast:** friends, family, a real event (a trip, a wedding, a birthday).
- **Theme and setting.**
- **Reader age** and **format:** picture book, or comic panels with speech bubbles.
- **Style:** "the feel of" a book the reader loves. Never copy a real author's characters or art style.
- **Series rules** if more books will follow: returning characters keep the same names and looks; one new character per book; any surprise villain stays off the cover and title page.
- **Trim and edition:** usually 6 x 9 in, full color, paperback + hardcover + ebook.

## Step 2: Ideas, then outline

1. Pitch 5-6 short story ideas (one line each). Let the author (or the kids) pick or combine.
2. Write a short outline: a logline, then 8 or so chapter beats.
3. For a mystery, build a **fair-play clue table**: every clue appears on the page before the reveal. List each clue, where it appears and what it points to, plus 2-3 red herrings and a list of suspects. Hide the culprit in plain sight in the background of earlier chapters.
4. Give each character a contrasting personality, so they don't all sound alike.
5. End on a kind resolution: the troublemaker understands how others felt, says sorry and makes it right.

## Step 3: Page plan

Plan the full interior page count up front, because it drives the spine width, hardcover eligibility and cover size.

Typical structure:

| Section | Pages | Contents |
|---|---|---|
| Front matter | 4 | Half-title (a right-hand page), title page, copyright page (with ISBN), dedication |
| Story | 64-80 | Equal chapters, e.g. 8 chapters x 8 pages (64) or 8 x 10 (80) |
| Back matter | 4-8 | "The End", activity pages (clue tracker, find-the-hidden-character, draw-your-own, secret code), coming-soon pages for future books, meet-the-cast, about the author |

Useful numbers:
- Keep the total **even**. Page 1 of the PDF is a right-hand page.
- **Hardcover on KDP needs at least 75 pages.** Coming-soon and activity pages are a good way to reach it.
- **Spine text is only allowed above 79 pages**, so 80+ pages lets you print the title on the spine.
- Note the mapping between story page and PDF page (e.g. story page N = PDF page N + 4) and which PDF page each chapter starts on.

## Step 4: Script

Write the full text before any art. Use a consistent format:

- Page IDs: `f01-f04` (front), `p01-pNN` (story), `b01-b08` (back).
- For each page, list panels in reading order (left to right, top to bottom). For each panel: **ART** (what is drawn, not printed), then the printed lines labeled by type: `CHARACTER:` dialogue, `CAPTION:`, `SFX:`, `TEXT/TITLE:`.
- Mark off-panel speakers so the tail points to the panel edge toward them.
- Include a **cast looks** block and the **clue track** at the top of the script.

Dialogue rules for kids' books:
- Short lines. No speeches. No grown-up vocabulary, slogans or symbols in speech.
- Kids should sound like real kids: "Okay. Who could it be?" not "Suspect board: open."
- Every story page has real story text: dialogue or narration. No blank or filler pages.
- Keep a signature catchphrase per main character, used sparingly.

Get the script approved word for word. Later text changes must be logged so the script and the printed pages always match.

## Step 5: Character sheets (lock looks early)

1. Make one sheet per character: the full figure from a few angles, with the outfit, hair, glasses and props. Use reference photos when you have them.
2. Check every sheet closely against the brief. Fix wrong details here, not on page 40. (A common AI mistake: adding glasses to a character who doesn't wear them.)
3. Once approved, the sheets are **canon**. Use them as image references for every page. Write a one-line look rule per character, e.g. "Character A: round dark-rimmed glasses, white lab coat over a maroon polo" and "Character B: no glasses, blue tee, tan vest".
4. Keep the outfit the same throughout a book unless the script says it changes.

## Step 6: Sample chapter, then full art

1. Draw one chapter first and get it approved. Settle the lettering style here (balloon shapes, fonts, sound-effect bursts). It changes the whole look.
2. Generate panel art with **no text in it**. Letter all balloons, captions and sound effects afterward in code or a layout tool. AI-drawn text often comes out as gibberish.
3. For each panel prompt, give placement, camera angle, lighting, which characters are present and what each is doing, and the character sheet references.
4. Work in batches (e.g. 3 chapters at a time) and send each batch to QA before drawing the next. Problems caught early don't spread.

## Step 7: Lettering and layout rules

- Page art at 300 DPI. For a 6 x 9 in trim with 0.125 in bleed, each page is 6.125 x 9.25 in (about 1838 x 2775 px).
- Keep all text and faces inside a **safe area**: at least 0.375 in inside the trim (about 150 px from the file edge at 300 DPI on every side).
- Every balloon's tail points to the character who actually says that line, per the script. The tail may touch hair, an ear or the outer cheek, never the middle of the face.
- Balloons must not cover faces, eyes or glasses.
- When one character has several lines in a panel, stack them as a chain of balloons over that character, in script order from top to bottom.
- Reading order runs left to right, top to bottom.
- Remove any leftover junk from the generated art: panel numbers, stray strips, smudges or gibberish words.
- Comic-style books can skip printed page numbers. If you do, activity-page hints should refer to chapters, not page numbers.
- Useful automated checks before QA: draw each balloon's center and tail tip with its speaker label on the panel; flag any balloon that covers more than 1% of a marked face or any tail that lands nearer another character's face.

## Step 8: Build the files

Build paperback, hardcover and ebook from the same approved page images. See the `kdp-print-and-ebook-files` skill for the exact specs, cover math and upload checklist. Also build:
- A **low-res phone preview PDF** (under about 15 MB) for reviewers. Not for upload.
- A **contact sheet**: every page in a grid, labeled with its PDF page number.
- A **checksum list** (sha256) of every upload file, so QA can pass the exact files that get uploaded.

## Step 9: Fix loop

1. Send the full, finished build to the independent checker. Don't send half-built files.
2. Fix **only** what's on the defect list.
3. Report exactly which pages changed, and confirm all other pages are byte-identical to the last checked version.
4. The checker rechecks only the changed pages, then does one final full read after every format is built.
5. Repeat until zero defects. The author decides judgment calls.
6. Back up the previous version (a checkpoint folder) before every fix round.

## Lessons learned

- The most common defect is a speech bubble pointing at the wrong character.
- Looks drift between pages: glasses on the wrong kid, outfits changing color, look-alike characters swapped. The pet gets drawn as a different animal.
- Always recheck the actual page, not just a note saying it's fixed.
- Don't upload anything before the book passes. Files can't be swapped while a book is in review, which can take up to 72 hours.
- Upscaled AI art (about 1024 px source enlarged 2x or more) looks slightly soft up close in print. Order a printed proof before publishing.
- If the AI drafted any story text or images, disclose it truthfully when the publishing platform asks.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/illustrated-childrens-book-production/
