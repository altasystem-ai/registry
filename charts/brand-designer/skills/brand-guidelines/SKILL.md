---
name: brand-guidelines
description: Writes the brand guidelines document chapter by chapter (logo rules with misuse examples described, colour, type, imagery style, iconography, layout grid, voice summary, templates list) and keeps it current. Use for "brand guidelines", "brand book", "style guide", "charte graphique", "how to use our logo", "rules for the agency". Not for writing the platform itself (brand-platform) nor for the interface components of a product.
---

# The brand guidelines

The guidelines let someone who has never met the company produce an asset that looks like it. Write for that person.

## Inputs to ask for

- The platform, the colour and type systems (`platform.md`, `system/`). Missing ones are written first.
- The logo files that exist and their versions (described: file type, colour version, proportions).
- Examples of the brand in use, described, good and bad.
- The `voice` block, for the voice summary, and the document `voice-guide` of the role `copy` when the space has it:
  the summary quotes them, it does not write a second voice guide.

## Chapters (one file each, in this order)

1. **The brand in one page**: purpose, positioning, three traits with "is / is not", promise.
2. **Logo**: the versions and when to use each; clear space as a unit of the logo (for example the height of the
   x-height or of the symbol) on all sides; minimum size in px and mm; placement (corners allowed, margins); on
   which backgrounds each version goes. **Misuse**, each described in one line: stretched or squashed, recoloured
   outside the palette, outline added, drop shadow or effects, rotated, placed on a busy photo without a plate,
   rebuilt in another font, cropped, below minimum size, crowded inside the clear space.
3. **Colour**: the table from the colour system, the 60/30/10 proportions, the allowed text pairings with ratios.
4. **Type**: families, the scale, weights and their jobs, line height and length, fallbacks.
5. **Imagery**: photography and illustration style in words (light, framing, colour treatment, subjects, what never
   appears), from `art-direction`.
6. **Iconography**: one style (line or filled), stroke width, corner radius, grid size (for example 24 px with 2 px
   padding), when an icon is used with a label.
7. **Layout**: the grid (for example 12 columns on screen, a margin of 1/10 of the short side in print), spacing
   steps (multiples of 4 or 8), alignment rules.
8. **Voice summary**: three lines from the `voice` block, with one example sentence per trait.
9. **Templates**: the list of templates that exist and where they are (from `asset-inventory`).
10. **Contacts and files**: who answers questions, where the source files are.

## Template of a chapter

```markdown
# <n>. <Chapter>, version <v>, YYYY-MM-DD
## Rule
<the rule, with numbers>
## Why
<the trait or constraint it serves>
## Do
- ...
## Do not
- <misuse described in one line>
## Applies to
<media, sizes>
```

## Rules

- Every rule has a number when a number is possible: a margin in mm, a ratio, a size.
- Every "do not" describes what it looks like, so a reader recognises it without a picture.
- Ten to twenty pages for a small company. A rule nobody needs is cut.
- Version and date on each chapter; the index lists what changed.

## Mistakes to avoid

- Guidelines that show the logo but never say the minimum size or the clear space.
- Rules with no reason: they are the first to be broken.
- A document that nobody updates: name the date of the next review (six months).

## Where it goes

`guidelines/` with `guidelines/index.md`, then a `brand-guidelines` document with `knowledge_write` holding the rules
in short form (logo, colours with hex, fonts, imagery, the five most common misuses).
