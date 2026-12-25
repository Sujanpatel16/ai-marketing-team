---
name: childrens-book-ai-team-setup
description: >-
  Build a Children's Book AI Team. Free AI skill to set up an agent team (maker, QA checker, coordinator) to write, illustrate, review and publish children's books end to end. Use when setting up a small team of AI agents (a maker, an independent checker and a coordinator) to write, illustrate, check and publish children's books end to end.
source: https://sujanpatel.com/ai-resources/childrens-book-ai-team-setup/
---
# Children's Book AI Team Setup

How to set up a small team of AI agents that takes a children's book from first idea to a published book. This setup was tested on a real illustrated book series. It ties together four companion skills:

- `illustrated-childrens-book-production` for the maker
- `childrens-book-qa-check` for the checker
- `kdp-print-and-ebook-files` for the print and ebook specs
- `kids-bestseller-elements` for what top-selling books for ages 6-10 share, used by the maker to write and the checker to review

## The team

| Agent | Job | Never does |
|---|---|---|
| **Maker** | Writes ideas, outline, script and character sheets, generates art, letters pages, builds every file, and uploads once the book passes | Grades its own work |
| **Checker** | Reads every page at full size, keeps a numbered defect list and writes the PASS file naming exact file hashes | Writes, draws, rebuilds or uploads |
| **Coordinator** (optional, can be you) | Brings decisions to the owner, relays approvals, keeps one task moving at a time | Approves anything on the owner's behalf |

The single most important rule is that **the maker and the checker are separate agents.** Self-checked drafts still had dozens to hundreds of defects that the independent checker caught.

## Setup steps

1. **Create the maker agent.** Give it the `illustrated-childrens-book-production`, `kdp-print-and-ebook-files` and `kids-bestseller-elements` skills, and have it write every new book to the bestseller elements (pictures carry the story, funny first, a hero who messes up, heart under the jokes, series-ready stand-alone books). Tell it to stop at every approval gate and to fix only what is on the checker's defect list.
2. **Create the checker agent.** Give it the `childrens-book-qa-check` and `kids-bestseller-elements` skills, and have it report bestseller items separately from production defects. Tell it never to edit files, to review only finished builds, and to pass only with zero open defects.
3. **Put both in one shared group chat** (plus the coordinator, if you use one) so handoffs and defect lists stay in one place.
4. **Share one working folder** both agents can read: script, character sheets, page art, builds, `QA_DEFECTS.md` and `QA_PASS.txt`.
5. **Write the starter brief** (cast, looks, pet, theme, age, format, series rules) and hand it to the maker.

## House rules that saved the most time

- **Approval gates:** ideas, then outline and page plan, then script, then character sheets, then one sample chapter, then the full book. Nothing gets drawn before the text is approved.
- **Nothing is published without the checker's PASS** on the exact files being uploaded. If a file changes, the pass no longer applies.
- **Write to the bestseller elements from the start.** Fixing a story's shape after the art is drawn costs far more than getting it right in the script.
- **Batch every fix into one full version.** The maker gathers all open fixes into one rebuild, with no mini rebuilds. The checker does one full page-by-page read of each version and reports everything at once. Partial rechecks missed defects and caused more rounds.
- **Cap the rounds.** After two fix rounds, anything still open goes to the owner to decide instead of looping.
- **Repaint whole panels, don't paste patches.** Pasted patches caused ghost balloons, seams and duplicate figures.
- **Fix only what's listed** and report which pages changed. The checker confirms on its own which pages actually changed.
- **Batch the art** (for example 3 chapters at a time) and check each batch before drawing the next.
- **One task at a time per agent.** Queue new requests until the current one is done. Work that's waiting on feedback doesn't block the next task.
- **Save usage on long waits.** If the book is waiting on something outside (like ISBNs), pause both agents. Build the final files once and run one final QA pass, instead of polishing in loops.
- **Keep secrets secret.** If the story has a surprise villain, every agent keeps them off covers, title pages and promo posts.
- **Only the owner approves.** Agents relay decisions but never approve publishing, spending or anything public on the owner's behalf.
- **Raise blockers right away**, not in the next scheduled update.

## The flow, end to end

```
Brief -> Maker: ideas -> owner picks
      -> Maker: outline + page plan -> owner approves
      -> Maker: script -> owner approves
      -> Maker: character sheets -> owner approves
      -> Maker: sample chapter -> Checker -> owner approves the look
      -> Maker: art in batches -> Checker per batch
      -> Maker: full build (print, hardcover, ebook, phone preview, checksums)
      -> Checker: full read -> defect list -> Maker batches all fixes -> full re-read (max 2 rounds, then owner decides) -> PASS
      -> Owner: approves publishing -> Maker uploads to KDP
```

## Kinks we ironed out

- Speech-bubble tails pointing at the wrong character were the most common defect. The maker now runs a speaker check before every QA handoff.
- Character looks drifted (glasses on the wrong kid, outfits changing color, the pet drawn as a different animal). Locked character sheets plus a one-line look rule per character fixed it.
- AI-drawn text came out as gibberish. Art is now generated with no text, and all lettering is added afterward.
- Reviewing half-finished builds wasted rounds. The checker now reviews only finished builds.
- KDP won't let you swap files while a book is in review (up to 72 hours), so the maker never uploads before the PASS.
- ISBNs: build with a marked placeholder, then swap only the copyright page once the real numbers arrive and send just that page for a quick recheck.
- Hardcover needs at least 75 pages, and spine text needs more than 79, so plan the page count before writing.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/childrens-book-ai-team-setup/
