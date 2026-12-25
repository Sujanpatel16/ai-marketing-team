---
name: ios-mobile-qa-rubric
description: >-
  iOS Mobile App QA Rubric Before Shipping. Scores mobile web, Expo and iOS screens 0–10 across 10 design and QA dimensions, checks small-to-large phone viewports and outputs a prioritized bug list. Use when reviewing an iOS app, Expo/React Native build, or mobile web app to score screens 0–10 on 10 iOS design and QA dimensions and catch mobile bugs before release.
source: https://sujanpatel.com/ai-resources/ios-mobile-qa-rubric/
---
# iOS & Mobile QA Rubric

Score each reviewed screen 0–10 across 10 mobile dimensions and run a structured device/viewport check before shipping a native iOS, Expo/React Native, or mobile web build.

## 1. 10-Dimension Screen Rubric (0–10 each)
Score every primary screen and flag any dimension at **6/10 or below** as an issue (Major or Blocker depending on user impact):

1. **Typography & Dynamic Type:** Clear visual hierarchy, readable body text (≥16–17pt equivalent), no clipped labels, awkward wrapping, or broken scaling at larger text sizes.
2. **4/8pt Spacing & Safe Areas:** Consistent padding/margins on a 4/8pt grid; full clearance for notch, Dynamic Island, status bar, and home indicator; inputs stay visible above the software keyboard.
3. **Color & Contrast:** Readable text and icon contrast (WCAG AA minimum) in both light and dark modes; no washed-out disabled or secondary controls.
4. **44pt+ Touch Targets:** Every interactive control meets at least 44×44pt hit area with enough separation to avoid mis-taps.
5. **Loading, Empty & Error States:** Skeletons or clear spinners while loading, helpful empty states with a next action, and graceful recovery/retry on slow 3G or offline.
6. **Accessibility:** Meaningful accessibility labels on icon-only buttons, logical screen-reader order, and no state communicated by color alone.
7. **Animation Discipline:** Smooth transitions without layout jank or blocked taps; respects Reduce Motion where applicable.
8. **iOS Idiom & Navigation:** Native-feeling back navigation, sheet/modal dismissal, tab bar clarity, and predictable scroll/pull-to-refresh behavior.
9. **Information Density & Fold:** Scannable layout; primary value and main CTA visible above the fold on small phones (iPhone SE) through large phones (Pro Max).
10. **AI-Slop & Visual Polish:** No placeholder text, generic filler badges/gradients, orphan lines, misaligned icons, or inconsistent component styles.

## 2. Device & Build Checks
- **Mobile web:** Test at small phone (375×667 / iPhone SE), large phone (430×932 / iPhone Pro Max), and Android widths; verify scroll lock, sticky headers, and add-to-home-screen metadata.
- **Native / Expo builds:** Verify clean launch (no crash or blank splash), app icon and splash screen, clear permission prompts, and state persistence across background/resume.
- Capture screenshots at each phone size for every reported issue.

## 3. Output Format
1. **Per-screen score table** (Screen | lowest dimensions | overall score | verdict).
2. **Prioritized issue list** (Blocker → Major → Minor → Polish) with device size, steps to reproduce, expected vs actual, and screenshot path.
3. **READY Handoff Block** (required at the end of every report):
   - **Verified:** screens, viewports, and flows checked and passing.
   - **Unverified:** devices, states, or native features not tested and why.
   - **Failed or skipped:** open issues or skipped checks.
   - **Also changed:** any test records created (or "None — read-only QA").

Informal sign-offs like "looks good" do not count. If the build changes after a report, run a fresh check and post a new block.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/ios-mobile-qa-rubric/
