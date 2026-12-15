---
name: content-review
description: Writes the quarterly content performance review from exports (site analytics, search console, newsletter, social, sign-ups or quote requests) - results against the goals of the strategy, by pillar, format and age of piece, the plan against what was done, what to keep, change or stop, and the calendar adjusted. Use for "content report", "quarterly review", "how is our content doing", "what worked this quarter", "content performance", "bilan des contenus". Not for the search report (the role seo), the newsletter report (the role email) nor the analysis of one video (the role video-script).
---

# The quarterly content review

## Inputs to ask for

- The quarter, and for the same dates: the analytics export by page (visits, entrances, engaged time or scroll,
  conversions attributed), search figures by page if `seo` has them, newsletter figures from `email`, social exports
  if any. Name the tool and the definition of each figure.
- The strategy's goals and baselines, the calendar planned for the quarter and the hours spent.
- The previous review.

## Steps

1. **Check the data.** Same period in every export; definitions written (what counts as a conversion, as engaged);
   gaps (tracking changes, consent banner refusals, sampling) noted. Small numbers are said to be small: a change from
   12 to 18 is not a trend.
2. **Did we do what we planned.** Pieces planned against published; hours planned against spent; what slipped and why.
   Results cannot be judged on a plan that did not happen.
3. **Results against goals.** For each pillar, the measure the strategy set, its baseline, this quarter, and the
   verdict: on track, behind, too early.
4. **By piece, format and age.** Join the exports on the address and tag each piece with pillar, stage, format and
   month of publication. Compare pieces of the same age and format; a piece needs about three months before its search
   results mean much. Find the top and bottom 10 % and what they share.
5. **Look past clicks.** Some value does not show in visits: answers given by AI search that cite the company, pieces
   sales sends by hand, help pieces that cut repeat tickets. Ask `sales` and support through the lead, and write
   these as evidence of a different kind.
6. **Decide.** For each finding: keep, change or stop, with the reason, the expected effect, and the owner role.
   Examples: update the five pieces that lost the most visits; stop a format that took 30 % of the hours for 5 % of the
   conversions; double a cluster that converts.
7. **Adjust the plan.** Changes to the calendar of the next quarter, to the cost table of formats, and if a pillar
   fails two quarters running, a proposal to revise the strategy.

## Template

```markdown
# Content review, <YYYY-QN>  (written YYYY-MM-DD)
**In one line.** <the main result and the main decision>
## Plan against done
Planned <n>, published <n>; hours planned <h>, spent <h>. Slipped: ...
## Goals
| Pillar | Measure | Baseline | This quarter | Verdict |
## What worked, what did not
| Finding | Evidence (export, period) | Decision | Owner role |
## Value outside the numbers
## Next quarter: changes to the calendar and the cost table
## Data caveats
```

## Quality checks

- Every figure names its export and period; no figure is reported without its definition the first time.
- Correlation is not cause: a rise after an update is "followed", not "caused", unless something else rules it out.
- Each decision is something a person can do next quarter, with its owner role.
- Two pages at most before the tables; the reader is the lead and {{owner_display}}.

## Limits

- The review reads exports it is given; it has no access to any analytics tool. Write it in `reviews/YYYY-QN.md` and
  as the knowledge document `content-review`.
