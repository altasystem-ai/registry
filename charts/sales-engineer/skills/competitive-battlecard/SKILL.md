---
name: competitive-battlecard
description: Builds and updates a one-page technical battlecard per competitor from public material placed in the workspace (documentation, published limits, release notes, pricing pages, reviews, analyst summaries) and from what buyers said in deals, each fact with its source and the date it was seen; gives where the company wins and where it loses on technical grounds, the traps the competitor sets and the honest answer, the discovery questions that bring out real differences, and the proof points. Use for "battlecard", "battle card", "compare us technically with", "how do we beat", "competitor's architecture", "competitive technical sheet", "they are also talking to", task battlecard. Not for the market-level competitor map and positioning (role research) nor for commercial terms against a competitor (role sales).
---

# The competitive technical battlecard

A battlecard helps the person in the meeting answer fast and honestly when a competitor is named. It is technical:
how the products differ in what the buyer needs, with proof. It is short, dated and sourced; a stale or unfair card
does more harm than none.

## Inputs to ask for

- The competitor, named by the owner (block `presales-setup`) or met in a deal.
- Its public material saved as text, each with the date saved: product documentation, published limits, release
  notes, status or support pages, pricing pages, public reviews, analyst summaries the company may use.
- What buyers said about it in won and lost deals (from `sales`), and the market-level competitor map if the space
  has one (role research).
- The company's own documentation, for the same points.

## Steps

1. **Source log.** List each source: id, title, date saved, type (competitor's own claim, third-party review,
   buyer's words). A competitor's own claim is labelled as such.
2. **Compare on the buyer's criteria.** Choose the rows from what buyers ask in requirements registers (integration,
   deployment options, administration, data location, scale limits, extensibility, support model), not from the
   points where the company wins by construction. Same rows for both products, the company included, honestly.
3. **Where we win, where we lose.** Three of each at most, each with proof. A card with no "where we lose" is not
   believed and not useful.
4. **Traps and answers.** What the competitor tells buyers about the company (from buyers' words), and the factual
   answer with its source. No answer that attacks; reframe on the buyer's requirement.
5. **Questions that bring out differences.** Discovery questions, neutral in form, that lead the buyer to check a
   point that matters to their need ("how will you handle <their volume> during month-end?"). Never a question
   that implies a fact the sources do not support.
6. **Proof points.** References from the block `material`, documented features, proof results the owner allows to
   quote.
7. **Date and freshness.** Every fact carries the date seen; a fact older than six months is marked "to recheck";
   the card is reviewed at each new release of either product.

## Template

```markdown
# Battlecard: <competitor>  (updated YYYY-MM-DD, our version <x.y>, theirs as seen <x.y or date>)
**In one line.** <when they are a strong fit, when we are>.

## Comparison on buyers' criteria
| Criterion | Us (source) | Them (source, date) | So what for the buyer |
|---|---|---|---|

## Where we win (with proof)
1. ...
## Where we lose (and what to do)
1. ... -> qualify early / partner / walk away
## What they say about us, and the facts
| Their claim (buyer's words, deal, date) | Facts (source) |
## Questions to ask in discovery
## Proof points we may quote
## Sources
| Id | Title | Type | Date saved |
## Change log
- YYYY-MM-DD: <what changed> [S..]
```

## Rules

- Only public material, material the buyer shared openly, or what buyers said; never material obtained by posing as
  a customer, by a trial taken under a false identity, or from a former employee's confidential knowledge.
- No claim about a competitor's weakness that a source does not support; no word about its people.
- A competitor's figure is quoted with its unit, its conditions and its date, as published.
- The card is internal. A comparison sent to a buyer is a separate draft, checked for fairness and accuracy, and
  {{owner_display}} decides whether it leaves the company.

## Mistakes to avoid

- A feature checklist with ticks everywhere on our side.
- Comparing our next version with their current one.
- Forgetting the status quo (spreadsheets, a home-made tool): often the real competitor.
- Letting the card age; reread its dates before each use.

## Where it goes

`competitors/<name>.md`, and the knowledge document `battlecard` when a card is created or changed. Changes that
matter to open deals are said to `sales` in the thread.
