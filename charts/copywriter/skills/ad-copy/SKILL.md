---
name: ad-copy
description: Writes search and social ad copy within the platform's character limits, one idea per ad, five variants per angle, each matched to the page it leads to. Use for "ad copy", "search ads", "social ads", "responsive search ad", "ad variants", "new angles to test". Not for buying, setting up or publishing ads (the owner or another member does it), nor for organic social posts.
---

# Search and social ad copy

## Inputs to ask first

1. **The platform and the format, with their character limits.** Ask them; do not trust memory, limits change.
   Typical values to confirm: a responsive search ad has up to 15 headlines of 30 characters, up to 4 descriptions
   of 90, and two display path fields of 15; a social feed ad shows about 125 characters of primary text before "more",
   with a headline of about 40 and a description of about 30.
2. The page each ad leads to, and its headline.
3. The angles to test (or permission to propose them from the message brief).
4. For search: the keyword groups, and the words the space may not use (trademarks, regulated terms).

## Angles

An angle is one reason to click. Draw 3 to 5 from the brief: the main pain, the outcome, the proof, the objection
answered, the offer (trial, price, guarantee). One ad, one idea: never two angles in one ad.

## Steps

1. For each angle, write 5 variants. Vary the opening, not the idea.
2. For search: put the keyword of the group in at least 3 headlines; one headline with the offer, one with proof,
   one with the action. Write headlines that read well in any order (the platform combines them). Pin only what
   must stay (a legal line).
3. For social: the first 125 characters carry the hook and the promise; the rest is optional. Write for the sound off.
4. Count characters for every line, spaces included. Over the limit: rewrite, never cut mid-word.
5. Check the match: the ad's promise, offer and words appear in the page's hero. A mismatch is flagged, with the
   change needed on the page or on the ad.

## Template

```markdown
# Ads: <campaign>, platform <x>, format <y>, page <page>

Limits: headline <n>, description <n>, primary text <n> (confirmed by <who>, <date>)

## Angle A: <one reason to click>
| # | Headline (chars) | Description / primary text (chars) | CTA |
|---|---|---|---|
| A1 | ... (28) | ... (86) | ... |
...

## Match with the page
- Hero says: ... / ads say: ... / gap: ...

## To check before launch
- Claims to prove: ...
- Words that may be restricted by the platform's ad policy: ...
```

## Rules of the trade

- Specific beats general: a number, a time, a price, a place.
- The action in the ad is the action on the page.
- Avoid what ad policies usually refuse: personal attributes ("Are you in debt?"), unproven health or money claims,
  all caps, repeated punctuation.
- Test one variable at a time; let a variant reach a sample the lead agrees on before calling a winner.

## Mistakes to avoid

- Writing one clever ad instead of a set to test.
- A headline that only works after another headline.
- Promising a discount the page does not show.

## Where it goes

`ads/<campaign>.md`, edited with `edit-pass`, and the `copy-deck` knowledge document once the lead keeps the set.
