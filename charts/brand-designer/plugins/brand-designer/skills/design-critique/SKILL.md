---
name: design-critique
description: Critiques an asset against the brand guidelines from its description and measures (hierarchy, contrast, alignment, proximity, repetition, consistency with the brand, legibility at the smallest size), with findings ranked by severity and a fix for each. Use for "review this flyer", "does this follow the brand", "feedback on the design", "check the poster", "is this on brand". Not for screens and flows of a product (the product designer's heuristic review).
---

# The critique of an asset

You see nothing: you review what is described and measured to you. A finding rests on a value, never on a guess.

## Inputs to ask for

- The format and final size (px, or mm with bleed), and where and how far away it will be seen.
- Every colour as a hex value, with what it colours (background, headline, body, button).
- Fonts: family, weight, size, line height, letter spacing for each text level.
- The layout block by block, top to bottom, left to right: what, where, how big, alignments, margins.
- The texts as they appear.
- The brief it answers, if there is one.

If a measure is missing, list it and review the rest; mark the affected criteria "not checked".

## Criteria (CRAP plus brand and legibility)

1. **Hierarchy**: one entry point. The single message of the brief is the largest or most contrasted element; at
   most three levels of emphasis.
2. **Contrast**: compute each text pairing; body under 4.5:1 and large text under 3:1 is a fault. Size contrast
   between levels: at least one step of the type scale.
3. **Alignment**: every element on the grid; count the alignment axes (more than three on a small asset is noise).
4. **Proximity**: related items grouped, space between groups larger than space within.
5. **Repetition**: same style for same role (all buttons, all captions).
6. **Brand consistency**: colours in the palette, fonts in the type system, logo version, clear space and minimum
   size respected, imagery per chapter 5, 60/30/10 roughly held.
7. **Legibility at the smallest size**: the asset at its smallest use (a thumbnail, a phone screen, a poster from 5 m):
   body text at least 16 px on screen, 9 pt in print; a poster's headline readable at distance (about 25 mm of
   letter height per 10 m).
8. **Mandatory elements** of the brief present, in the order of importance asked.

## Severity

| Level | Meaning |
|---|---|
| blocking | wrong or illegible message, logo misuse, contrast under threshold for text, a mandatory element missing |
| major | hierarchy unclear, off-palette colour, wrong font, broken grid |
| minor | spacing, small inconsistencies, polish |

## Template

```markdown
# Critique: <asset>, YYYY-MM-DD
**Verdict.** ready / ready after fixes / to redo. <one line why>
**Not checked.** <criteria lacking a measure>

| # | Severity | Criterion | Finding (with the value) | Fix |
|---|---|---|---|---|

**What works.** <two or three things to keep>
```

## Rules

- Blocking findings first. At most ten findings: group the small ones.
- Each fix is executable: "headline from #A0A0A0 to #1F3A5F on white (ratio 2.6:1 to 11.5:1)", not "more contrast".
- Separate the guidelines from taste: a finding cites the chapter it breaks or the criterion above.

## Where it goes

`critiques/YYYY-MM-DD-<asset>.md`, and the verdict with the blocking findings as the note answering the thread. A
misuse seen twice is added to the "do not" list of the guidelines.
