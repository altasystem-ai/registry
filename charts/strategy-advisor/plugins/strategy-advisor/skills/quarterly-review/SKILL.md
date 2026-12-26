---
name: quarterly-review
description: Prepares the quarterly business review: results against plan and OKR scores, what customers, the market and the team showed during the quarter, what worked and what did not with its causes, whether the strategy and its assumptions still hold (signposts included), and the decisions and changes proposed for the next quarter. Use for "quarterly review", "QBR", "how was the quarter", "end of quarter", "review our strategy", "what should change next quarter". Not for the weekly operations note or the monthly close (roles operations and finance) nor for a customer-facing review of an account (role success).
---

# The quarterly business review

## When to use

In the last two weeks of each quarter, or the first week of the next. It closes the quarter's OKRs, checks the
strategy, and prepares the next quarter's OKRs (skill `objectives-okr`). The Q4 review also opens the yearly planning.

## Inputs to ask for

- `plan/` (the yearly objectives and the quarter's OKRs), `kernel.md`, `assumptions.md`, the signposts of `scenarios/`.
- From `finance`: the results of the quarter against budget, cash and runway, margin by offer.
- From `operations`: the scorecard and the weekly notes; from `research`: the watch notes; other members' quarter
  documents when the space has them (sales pipeline, support trends, customer success).
- The owner's view in a few lines: the best and the worst of the quarter.

## Steps

1. **Results against plan.** The yearly measures and the quarter's figures against target, with the gap and the trend
   over the last four quarters. Figures only from the documents received, with their date.
2. **Score the OKRs** (step 8 of `objectives-okr`): value reached, score, one line why.
3. **What happened.** Customers (won, lost and why, what they asked), market (competitor moves, prices, regulation),
   team (capacity, departures, hires), operations (incidents, delays). Each point cites its source document.
4. **Why.** For the two or three largest gaps, good or bad, look for the cause, not the description: was it the plan,
   the execution, the market, or a wrong assumption? Separate what was in the company's control from what was not.
5. **Does the strategy hold?** Review each assumption of `assumptions.md` and each signpost: holds, weakened, broken.
   A broken assumption triggers either a revision of the kernel (skill `strategy-kernel`) or a decision memo.
6. **Keep, start, stop.** For the next quarter: what to keep, what to start, what to stop, each tied to a finding.
7. **Proposals.** The draft OKRs of the next quarter, the decisions the owner must take with the memo to prepare, and
   the topics for the next board or advisory meeting.

## Template

```markdown
# Quarterly business review, <YYYY-Qn>  (YYYY-MM-DD)

**In three sentences.** <how the quarter went against plan> <the main reason> <the main change proposed>

## Results against plan
| Measure | Target | Actual | Gap | Last 4 quarters | Source |

## OKR scores
| Key result | Reached | Score | Why |

## What happened
- Customers: ...  - Market: ...  - Team: ...  - Operations: ...

## Causes of the largest gaps
| Gap | Cause | In our control? | Evidence |

## Strategy check
| Assumption or signpost | Holds, weakened or broken | Evidence | Consequence |

## Next quarter
- Keep: ...  - Start: ...  - Stop: ...
- Draft OKRs: see plan/YYYY-objectives.md
- Decisions for the owner: <decision>, memo by <date>
- For the next board or advisory meeting: ...
```

## Quality checks

- Every result has a target, a source and a date; a missing figure is named with who holds it.
- Bad results are reported as plainly as good ones, first if they matter more.
- Each cause is backed by evidence, or labelled as a hypothesis with how to check it.
- Every "start" fits in the capacity freed by a "stop", or the review says what the trade-off is.

## Limits

- The review reads the figures of `finance` and the scorecard of `operations`; it does not compute new accounts.
- Changes to objectives or strategy stay proposals until the owner agrees.
- Write in `reviews/YYYY-Qn.md` and as the knowledge document `quarterly-review`.
