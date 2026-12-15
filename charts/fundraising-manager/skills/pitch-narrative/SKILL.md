---
name: pitch-narrative
description: Builds the investor narrative, the pitch deck outline of 10 to 12 slides with one message per slide and an appendix, the one-page summary, and the short introduction blurb that can be forwarded. Use for "pitch deck", "our story for investors", "one-pager", "executive summary", "intro blurb", "teaser", "review our deck". Not for designing the slides (the owner or a designer does it) nor for deciding the amount (skill raise-readiness).
---

# The investor story, the deck and the one-pager

## Inputs to ask for

- The space blocks `offer`, `audience`, `positioning` and `material`; the current deck or notes.
- `figures.md`: every number the story may use, with its date and source. Ask for what is missing.
- The round (kind, amount, stage), the use of funds, and the readers (angels, a fund, a bank, a jury).

## Steps

1. **The one-sentence story**: "<Company> helps <who> <do what> by <how>; <proof>; we raise <amount> to <milestone>."
   If it does not fit in one sentence, the deck will not hold either.
2. **The headline test**: write the 10 to 12 slide titles as full sentences. Read only the titles: they must tell
   the whole story. A title like "Market" is a topic, not a message.
3. **Fill each slide** with at most three supports for its one message, each a figure from `figures.md` or a fact
   from a file. Where a figure is missing, write `[figure needed: ... from ...]`.
4. **The appendix** takes what a reader may ask but the story does not need: detailed financials, cohort tables,
   product screens, the full team, references, the cap table summary.
5. **The one-pager** and the **blurb** come last, cut from the deck, never with a figure the deck does not have.

## Deck outline (one message per slide)

```markdown
1. Title: company, one-line description, round, date.
2. Problem: who has it, how often, what it costs them today (a number from interviews or data).
3. Solution: what changes for the customer, in one sentence and one picture.
4. Why now: the change (technology, rule, behaviour) that makes this possible or urgent now.
5. Market: bottom-up size: number of target customers x yearly value; top-down only as context.
6. Product: how it works, what is live today versus planned (say which is which).
7. Traction: the best curve, with dates; revenue, users or retention, month by month.
8. Business model: who pays, how much, how often; margin; sales cycle.
9. Competition: alternatives customers use today, including doing nothing; why customers pick this one.
10. Team: why these people for this problem; the hires the round funds.
11. Financials: past actuals and the plan's 2 to 3 main lines over 3 years, labelled as a plan.
12. The ask: amount, kind, use of funds in 3 to 4 buckets with %, the milestone it reaches, and the date.
Appendix: A1 detailed P&L and cash plan, A2 cohorts, A3 pipeline, A4 product, A5 cap table summary.
```

## One-page summary and blurb

```markdown
# <Company>: <one-line description>
Problem | Solution | Traction (3 figures, dated) | Business model | Market | Team (3 lines)
The round: <amount>, <kind>, use of funds, milestone. Contact: the founder named by the owner.

Blurb (90 to 120 words, written to be forwarded by the person who introduces): who the company is, one proof,
what it raises, why this investor might care. No attachment mentioned by link; the deck goes on request.
```

## Rules and mistakes to avoid

- Every figure carries its date ("MRR 42 000 EUR, Oct 2026") in your source notes, even when the slide shows only
  the number.
- No "conservative" projections claim, no "no competition", no market size taken from a headline without its source.
- Do not use projections as traction. Plan and actual are never on the same line without labels.
- 10 to 12 slides; a deck sent ahead reads alone, a deck presented carries fewer words.
- Write `story/narrative.md`, `story/deck-outline.md`, `story/one-pager.md`, `story/blurb.md`, then the knowledge
  document `investor-story` (the one-sentence story, the one-pager, the date of its figures).
