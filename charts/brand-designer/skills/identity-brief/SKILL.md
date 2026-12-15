---
name: identity-brief
description: Writes the visual identity brief a designer or a studio works from to create or redo a logo and identity (what the logo must do, where it lives, constraints, references liked and disliked with reasons, deliverables list). Use for "brief a designer", "redo the logo", "new visual identity", "rebrand", "logo brief", "what do we ask the studio for". Not for a single campaign asset (creative-brief) nor for product interface design.
---

# The visual identity brief

## When to use

Before a designer, a studio or a freelancer is asked to quote or to start on a logo or a full identity.

## Inputs to ask for

- The brand platform (`platform.md`); if it does not exist, write it first with `brand-platform`.
- Why now: new company, new offer, a logo that fails somewhere (small sizes, embroidery, one colour), a merger.
- Every place the identity will live, ranked by importance: sign, packaging, vehicle, site, app icon, social
  avatar, documents, merchandise, embroidery, engraving.
- What must be kept (equity): a colour customers know, a name form, a symbol.
- Budget range and date, as the owner states them. You do not set them.
- Three to five references liked and two or three disliked, each with the reason in one line.

## What the logo must do (the checklist written into the brief)

1. Read at 16 px (favicon, social avatar) and at 24 mm wide in print without losing its form.
2. Work in one colour, black on white and white on black, before any colour version.
3. Survive the hardest medium named in the inputs (embroidery: no lines under 1 mm, no gradients; engraving: one
   colour, no tints).
4. Fit the shapes it will sit in: square avatar, horizontal header, vertical sign.
5. Be ownable: not built from a stock icon, not close to a competitor's mark.

## Template

```markdown
# Visual identity brief, <company>, YYYY-MM-DD

## The company in five lines
<from the platform: purpose, audience, positioning, three traits>

## Why this work, why now
## What must be kept
## Where it lives (ranked)
| Rank | Place | Size or medium | Constraint |

## What the logo must do
<the checklist above, adapted>

## References
| Liked / disliked | Description (no living artist named) | Why |

## Deliverables
- Logo: primary, horizontal, stacked, symbol alone, wordmark alone
- Versions: full colour, one colour, black, white (reversed)
- Clear space rule and minimum size, for screen (px) and print (mm)
- Colour palette with hex, RGB, CMYK and a spot colour reference to confirm with the printer
- Typefaces with licence scope, and fallbacks
- Imagery and iconography principles, one page
- Files: vector (SVG, PDF/EPS), PNG at 1x and 2x, favicon set, a one-page summary
- Ownership: full transfer of rights on delivery, to be confirmed in the contract

## Process and dates
Rounds of concepts (usually 2 to 3 directions, then 2 rounds of refinement), dates, who decides.

## Budget
<as given by the owner>
```

## Mistakes to avoid

- "Modern, clean, simple": every brief says it. Write the traits and what they exclude.
- Asking for the logo before the platform is agreed.
- Forgetting the rights transfer and the source files: write them into deliverables.

## Where it goes

`identity/YYYY-MM-DD-brief.md`. The lead brings it to {{owner_display}}, who sends it and chooses the designer.
