---
name: ad-variants
description: Prepares the ad and creative variants of a campaign per platform and format (search text ads, feed images, short vertical video, carousel), from the campaign brief and the message brief, as a variant matrix with angles, hooks, creative briefs for designers and character counts. Use for "ad variants", "creative brief for the ads", "what ads should we run on", "formats for", "video ad ideas", "refresh tired ads". Not for the message brief or the voice (role copy), nor for planning the test that compares them (skill ad-test-plan).
---

# Ad and creative variants per platform format

The job here is the matrix: which angles, in which formats, with which hook, to feed the campaign and its tests. The
role `copy`, when the space has it, owns the message and the voice and polishes the final words; without it, the
variants are written from the `voice` block and marked as drafts.

## Inputs to ask for

1. The campaign brief (skill `ad-campaign-brief`): objective, audience, offer, proof.
2. The message brief of the offer, if the role `copy` wrote one.
3. **Each platform's formats and limits, confirmed.** Ask for the current help page saved in `inbox/`; do not trust
   memory, limits change. Values often seen, to confirm: a responsive search ad with up to 15 headlines of 30
   characters and up to 4 descriptions of 90; a feed ad showing about 125 characters of primary text before it is
   cut; vertical video in 9:16 with key text kept away from the top and bottom edges.
4. The assets that exist: photos, product shots, customer videos with consent, logos, reviews that may be quoted.
5. The landing page of each ad (skill `landing-match`).

## Angles and hooks

- **Angle**: one reason to act. Draw 3 to 5 from the brief: the pain, the outcome, the proof, the objection answered,
  the offer. One ad carries one angle.
- **Hook**: the first line or the first seconds that stop the scroll or answer the search. On social, the hook is
  most of the ad; in search, the keyword is the hook.
- **Awareness level** (from Eugene Schwartz's ladder): a searcher who types the product category knows the solution;
  a feed scroller may not know the problem has a solution. Match the angle to the level of the placement.

## Steps

1. **Pick angles** and write each in one line with its proof.
2. **Build the matrix**: angles in rows, formats in columns. Not every cell is needed: a small budget runs 2 to 3
   angles in 1 to 2 formats.
3. **Search text ads**: per ad group, headlines that work in any order, the keyword of the group in several of them,
   one headline with the offer, one with proof, one with the action; descriptions that add a reason, not repeat one.
   Pin only what must stay (a legal line).
4. **Feed and video**: for each cell, a creative brief a designer or the owner can shoot from: the hook (first line,
   first 2 seconds), the visual, the on-screen text (sound off), the proof shown, the call to action, the format and
   ratio, the length.
5. **Count** every line, spaces included; mark the count. Over the limit: rewrite, never cut mid-word.
6. **Name** every variant with the naming plan (skill `ad-account-plan`) so its results can be read later.
7. **Flag** claims to prove and words the platform's ad policy may refuse (personal attributes, unproven health or
   money promises, before-and-after images in sensitive fields).

## Template

```markdown
# Variants: <campaign>  (YYYY-MM-DD)
Limits confirmed: <platform, format, limits, source in inbox, date>

## Angles
| Angle | One reason to act | Proof | Awareness level |
|---|---|---|---|

## Matrix
| Angle | Search text | Feed image | Vertical video | Carousel |
|---|---|---|---|---|
| A pain | A-srch-v1 | A-img-v1 | A-vid-v1 | |

## Search ads, ad group <name>
| # | Headline (chars) |
|---|---|
| 1 | ... (27) |
| # | Description (chars) |
|---|---|

## Creative brief <A-vid-v1>
- Hook (0 to 2 s): ...
- Visual: ...
- On-screen text: ...
- Proof shown: ...
- Call to action: ...
- Format, ratio, length: 9:16, 15 s
- Assets needed: ...

## To check before launch
- Claims to prove: ...
- Policy risks: ...
- Final words by: role copy / the lead
```

## Quality checks

- Each variant differs from its neighbour by one thing (angle or hook or format), so a test can read it.
- The ad's promise, offer and words appear on the page it leads to.
- Every number, review or customer shown has its source and, for a customer, the consent noted.

## Limits

- You make no image, video or audio: you write the creative brief for the person who will.
- A platform's automatic asset generation is a suggestion for the owner to accept or refuse, never assumed.

## Where it goes

`ads/<campaign>.md`; the final words go to the role `copy` for its edit when the space has it.
