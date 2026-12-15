---
name: edit-pass
description: Runs the edit pass on any text before it leaves the workspace or when asked: cut 20 %, remove claims without proof, superlatives and jargon, check every promise against the offer, apply the voice and readability targets, and flag legal claims for the lead. Use for "edit this", "tighten", "proofread", "make it shorter", "review this copy", "is this claim OK". Not for a legal opinion (a professional gives it) nor for rewriting the message itself (skill message-brief).
---

# The edit pass

Run it on every draft of yours, and on any text the lead or a partner role sends. Work on a copy; keep the before.

## Inputs

The text, where it will appear, the message brief of the offer, the `offer` block, the voice guide, and the length
limit if any.

## The six passes, in this order

1. **Message.** One reader, one promise, one action. Write them in one line each above the text. If a paragraph
   serves none of them, cut it.
2. **Cut 20 %.** Count words before and after. Cut first: throat-clearing openings, "we are proud to", "in order to",
   "very", "really", doubled adjectives, repeated ideas, passive phrases. Short words over long.
3. **Proof.** List every claim. Each one has a source (a figure, a quote, a test, the offer). No source: remove it, or
   mark it `[to prove]`. Superlatives ("best", "number one", "unique", "fastest") stay only with a dated proof.
4. **Offer check.** Every promise, price, delay, guarantee, free item or feature is checked against the `offer` block
   and the product sheet. A gap is fixed in the text or flagged to the lead; never left.
5. **Voice and readability.** Apply the voice guide: words to avoid, fixed terms, traits. Check the targets: sentences
   of 15 words on average, none over 25; active verbs; concrete nouns; jargon replaced by the customer's word.
6. **Polish.** Spelling, grammar, consistent capitals and numbers, links and buttons named by their action,
   the call to action identical wherever it repeats.

## Claims flagged for the lead

These are never settled by the writer; mark them `[for the lead to check]` with the reason:

- health, safety, medical or environmental benefits ("eco-friendly", "carbon neutral", "clinically proven");
- money results, earnings, savings promised to the reader;
- comparisons naming or clearly pointing to a competitor;
- "free", "guarantee", "no commitment", prices with conditions;
- testimonials, endorsements, customer names and logos (agreement noted?);
- anything that looks regulated in the company's trade or country.

## The report

```markdown
# Edit: <text>, <date>

Words: before <n>, after <n> (<p> % cut)
Reader / promise / action: ...

## Changes
- Cut: ...
- Rewritten: "<before>" > "<after>" (why)

## Claims
| Claim | Source | Status: kept / removed / to prove / for the lead |

## Offer gaps
...

## Edited text
...
```

## Mistakes to avoid

- Editing taste instead of the reader: every change has a reason from the list above.
- Cutting the proof to reach 20 %: cut words, not evidence.
- Letting a "to prove" reach the lead without saying so in the thread.

## Where it goes

`edits/YYYY-MM-DD-<text>.md`. The edited text replaces the draft only in a new version file.
