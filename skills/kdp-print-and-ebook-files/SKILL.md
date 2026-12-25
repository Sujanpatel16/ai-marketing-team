---
name: kdp-print-and-ebook-files
description: >-
  KDP Formatting AI Skill: Print & Ebook Files. Specs and a checklist for Amazon KDP paperback, hardcover and Kindle files: bleed, spine math, barcode area, ISBNs and upload settings. Use when building or checking print-ready paperback, hardcover and Kindle ebook files and wrap covers for a full-color illustrated book on Amazon KDP, including bleed, spine math, barcode area and upload settings.
source: https://sujanpatel.com/ai-resources/kdp-print-and-ebook-files/
---

# KDP Print and Ebook Files (Full-Color Illustrated Books)

Specs and a checklist for turning finished page art into Amazon KDP uploads: a paperback interior and cover, a hardcover interior and case-laminate cover, and a Kindle fixed-layout ebook. Numbers below are for a **6 x 9 in trim, premium color, white paper**. Always re-check against KDP's current cover calculator and template for your final page count, because KDP can change its formulas.

## Interior (paperback and hardcover)

- **Trim:** 6 x 9 in. **Bleed:** yes, 0.125 in on the top, bottom and outside edges, so the PDF page is **6.125 x 9.25 in** (441 x 666 pt).
- **Resolution:** 300 DPI. A full-bleed page image is about 1838 x 2775 px.
- **Safe area:** keep text and faces at least 0.375 in inside the trim (about 150 px from the file edge on every side at 300 DPI). Watch the gutter side for text near the binding.
- **Page 1 is a right-hand page** (usually the half-title). Pages alternate right/left after that.
- **Page count:** keep it even. Premium color paperback minimum is 24 pages. **Hardcover needs at least 75 pages.**
- **Image-only pages:** if all lettering is baked into the art, build one full-page image per page with no font resources. If the PDF has live text, embed all fonts.
- **File size:** KDP's hard limit is 650 MB, but very large uploads can fail. Aim for roughly 55 MB or less for a 70-90 page color book. Baseline JPEG at quality about 62-80 with 4:4:4 chroma (no subsampling) keeps lettering crisp. Check the worst-page PSNR against the source (35 dB or more is good).
- Use PDF 1.4 and keep every page the same size.
- The hardcover interior can use the same page images as the paperback. Usually only the copyright page differs (each edition has its own ISBN).

## Spine and cover math

Premium color white paper: **0.002347 in per page** (check KDP's calculator).

**Paperback wrap**
- Spine = pages x 0.002347 in
- Width = 0.125 bleed + 6 back + spine + 6 front + 0.125 bleed
- Height = 9.25 in
- Example: 72 pages gives a 0.169 in spine and a 12.419 x 9.25 in cover (3726 x 2775 px at 300 DPI). 92 pages gives a 0.216 in spine and a 12.466 x 9.25 in cover.

**Hardcover case-laminate wrap**
- Spine = pages x 0.002347 + 0.189 in board allowance
- Board = 6.197 x 9.236 in, with a 0.591 in wrap on every edge
- Width = 0.591 + 6.197 + spine + 6.197 + 0.591
- Height = 9.236 + 2 x 0.591 (about 10.418 in)
- Hinge: keep front and back text clear of the 0.4 in hinge next to the spine.
- Example: 92 pages gives a 0.405 in spine and a 13.98 x 10.418 in cover.

**Spine text**
- Only allowed when the book has **more than 79 pages**. Below that, leave the spine blank. A soft color band across the spine hides small fold shifts.
- Keep spine text at least 0.0625 in from each fold, and about 0.375 in from the top and bottom. Use at least about 7 pt type.

**Barcode area**
- Leave a blank white **2 x 1.2 in** box on the back cover, bottom right, 0.25 in from the trim (on hardcover, 0.25 in from the hinge and the board bottom). Choose "barcode by KDP" when uploading. Don't print the ISBN on the cover yourself.
- Keep the blurb and badges clear of the box.

**Front cover**
- Keep the title and author at least about 0.375 in inside the trim.
- Letter the title in a layout tool, not in the generated art, which garbles text.
- If the story has a surprise villain, keep them off the front cover and title page.
- Save covers as a single-image PDF. Build guide-overlay previews (trim, folds, spine-safe area, hinges, barcode box) to check placement, but don't upload them.

## Kindle ebook

- **Fixed-layout EPUB3**, pre-paginated, portrait, no spreads, with one image per page (e.g. 1280 x 1932 px) plus the cover.
- **Kindle cover:** 1600 x 2560 px (1:1.6). If you're adapting the 2:3 print front, scale it uniformly and extend the sky or background. Never squash it.
- The `mimetype` entry comes first and is stored uncompressed. Run an EPUB validator (epubcheck) and aim for 0 errors.
- No ISBN is needed for the Kindle edition.

## ISBNs

- Each print edition needs its own ISBN. KDP's free ISBN is permanent once assigned to a title, so wait until the title is final. A free KDP ISBN lists KDP as the publisher of record, so don't claim your own imprint.
- Until you have it, put a clearly marked placeholder on the copyright page. Once it's assigned, re-render **only the copyright page** and swap that one page into every format. Confirm all other pages are byte-identical, then send just that change for a quick QA recheck.
- KDP has limits on how many new titles you can create per week. Plan release dates around them.

## Metadata

- Title, subtitle, series name and number, author
- Description (basic HTML allowed: `<b>`, `<i>`, `<br>`)
- Up to 7 keywords
- Reading age range
- Up to 3 categories (e.g. Juvenile Fiction > Comics & Graphic Novels)
- **AI disclosure:** answer truthfully. If an AI tool drew the images, choose "AI-generated" for images. Answer for the text based on who actually wrote it. Check the image tool's terms for commercial use.

## Upload checklist

```
[ ] Independent QA PASS that names these exact file hashes (zero defects, final full read done)
[ ] Title, subtitle, author, series final
[ ] Description, keywords, age range, categories
[ ] Paperback: ISBN on copyright page, 6x9, premium color, white paper, bleed; interior + wrap cover uploaded
[ ] Hardcover: its own ISBN, 75+ pages, its own case-laminate cover
[ ] Kindle: fixed-layout EPUB + 1600x2560 cover
[ ] AI-content questions answered truthfully
[ ] Previewer run on every spread (gutter text, barcode box, spine warnings)
[ ] Prices set comfortably above KDP's print cost for this page count and edition
[ ] Printed proof ordered and checked for color and sharpness
[ ] Books grouped into a series; author page set up
```

Pricing note: full-color printing is expensive. A 70-90 page color hardcover can cost more than $10 just to print, and a color paperback priced near $9.99 earns almost nothing. Check KDP's calculator before setting prices.

**Don't upload before the QA pass.** KDP won't let you swap files while a book is "In review" (up to 72 hours), so a rough upload gets stuck.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/kdp-print-and-ebook-files/
