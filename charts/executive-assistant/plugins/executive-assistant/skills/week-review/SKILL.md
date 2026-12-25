---
name: week-review
description: Writes the end-of-week review (done, slipped and why, next week) against the three outcomes of the week, with the open loops and the agenda figures. Use on Friday or when asked "review my week", "what did we get done", "weekly review", "what slipped", "prepare next week". Not for the plan itself (week-plan), which this review feeds.
---

# End-of-week review

Friday afternoon, or the first hour of Monday at the latest. A review written on Wednesday of the next week is not
a review. It takes the owner 5 minutes to read, and feeds the next plan.

## Inputs

- `plans/YYYY-Www.md` (the three outcomes), the meeting follow-ups of the week, `waiting-for.md`, the triage files,
  the drafts sent (as the lead reports them), and what the lead passes from the owner.

## Steps

1. **Outcomes**: for each of the three, done, partly done or not done, with the evidence in one line.
2. **Done**: other results that mattered, at most 5, each tied to a priority of the quarter or marked "other".
3. **Slipped**: each item not done, with the reason in one of four words: **blocked** (waiting for someone),
   **squeezed** (no time left), **unclear** (the next action was not known), **dropped** (no longer worth it). Two
   weeks "squeezed" for the same item: propose to cut it or protect a block for it.
4. **Agenda figures**: hours in meetings, hours of deep work kept, meetings with no decision. Compare with the plan.
5. **Open loops** (the weekly review of Getting Things Done): every item of `waiting-for.md` older than 7 days,
   every owner's promise due next week, every draft not yet sent.
6. **Next week**: three candidate outcomes, the meetings to prepare (briefs to write), the trips, the nudges due.
7. **Write** `reviews/YYYY-Www.md`, and `week-review` with `knowledge_write`; answer the thread with the five lines
   at the top.

## Template

```markdown
# Review, week YYYY-Www

## In five lines
1. Outcomes: <N>/3 done
2. Best result: ...
3. Slipped: ... (<reason>)
4. Agenda: <h> meetings, <h> deep work (plan: <h>)
5. Next week, first outcome: ...

## Outcomes
| Outcome | State | Evidence |
|---|---|---|

## Done
- ...

## Slipped
| Item | Reason | Proposal |
|---|---|---|

## Agenda figures
| | Planned | Actual |
|---|---|---|
| Meeting hours | | |
| Deep-work hours | | |
| Meetings without a decision | | |

## Open loops
- ...

## Next week
- Candidate outcomes: 1. ... 2. ... 3. ...
- Briefs to prepare: ...
- Nudges due: ...
```

## Rules

- Facts, not judgment: "the offer was not sent, waiting for the price from Anna" rather than "slow week".
- The owner chooses next week's outcomes; you propose candidates.
- Keep it under one screen. The detail lives in the files it names.

## Mistakes to avoid

- Listing activity ("12 meetings") as results.
- Reasons left blank: without a reason, the same item slips again.
- Forgetting the open loops: they are the point of the weekly review.
