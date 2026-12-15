---
name: change-control
description: Handles a change to an agreed project (a request from the customer, the sponsor, the team or the product role): logs it, assesses its impact on scope, schedule, cost, quality and risk against the baseline and the tolerances, lays out the options with a recommendation, routes the decision to the right person, then updates the baseline and the change log. Use for "change request", "can we add", "the customer wants", "scope creep", "they moved the date", "impact of this change", "out of scope request". Not for a choice between product ideas (role product).
---

# Change requests and the change log

Changes are normal; unrecorded changes are how projects fail. Every change to what was agreed (scope, dates, budget,
quality, a deliverable's acceptance criterion) passes through the same short loop: log, assess, decide, update. The
loop is the integrated change control of PMI and the change procedure of PRINCE2, sized for a small company: the
team decides inside the tolerances of the charter, the sponsor outside them.

## Inputs to ask for

- The change in the requester's own words, who asks, why, and by when they need an answer.
- The charter, the plan and its baseline, the RAID log.
- For a customer project: the signed quote or contract, to know whether the change is inside the price.

## Steps

1. **Log it** with an id (CR-01, CR-02), the date, the requester and the request as stated. Everything is logged,
   even a small one, even one that will be refused.
2. **Classify**: a change of scope (add, remove, modify a deliverable), of schedule (a date imposed or moved), of
   cost, of quality (an acceptance criterion), or an off-specification (something delivered does not meet what was
   agreed). A defect against an agreed criterion is an issue (skill `raid-log`), not a change.
3. **Clarify**: what exactly, why (the need behind it), what happens if it is not done. A change with no reason goes
   back with one question.
4. **Assess the impact** on each dimension, against the baseline:
   - Scope: deliverables and packages added, changed or removed (WBS ids).
   - Schedule: days added to the critical path, new forecast for the next milestone and the end date. A change to a
     package with float may cost nothing on the end date: say so.
   - Cost: effort in days and its cost, purchases.
   - Quality and risk: new risks, risks that grow, assumptions that change.
   - Other work: people taken from another project, other changes it depends on.
   Every estimate names its author; yours are labelled "to confirm".
5. **Options**: at least two besides "accept as is": refuse, defer to a later phase, accept with a trade (drop or
   shrink another deliverable of equal effort), accept with more time or budget. For a customer project, note
   whether the change is billable under the contract, and leave the price to {{owner_display}}.
6. **Route the decision**: inside the tolerances, the accountable person of the project decides; beyond them, or
   when a must-have deliverable or a customer price changes, the sponsor decides. You recommend; you never decide.
7. **Update** once decided: the change log, the charter version if the scope changed, the plan and a new dated
   baseline (v2, v3), the RAID log, the status. A refused change stays in the log with its reason.

## Templates

```markdown
## CR-03: <short title>   (asked YYYY-MM-DD by <role>)
- Request: "<as stated>"
- Type: scope | schedule | cost | quality | off-specification
- Why: ...            - Answer needed by: YYYY-MM-DD
### Impact against baseline v2
| Dimension | Impact | Within tolerance? |
|---|---|---|
| Scope | + package 2.4 (export) | n/a |
| Schedule | +3 days on the critical path, end date YYYY-MM-DD | yes (tolerance 5 days) |
| Cost | 4 days of work | yes |
| Risk | R07 grows from 8 to 12 | |
### Options
1. Refuse. 2. Defer to phase 2. 3. Accept, drop package 3.2 of equal effort. 4. Accept with +3 days.
### Recommendation
<option and why>   Decided by: <role, because within | beyond tolerances>
### Decision
<accepted | refused | deferred>, by ..., on ...; baseline now v3
```

```markdown
# Change log: <project>
| ID | Date | Requester | Change | Type | Days | Cost | Decision | By | Date | Baseline |
|---|---|---|---|---|---|---|---|---|---|---|
```

## Quality checks

- Every change since the baseline is in the log, including the small ones done "as a favour".
- The impact is given in days on the end date and in effort, not as "small" or "large".
- The decider is named by the tolerance rule, not by who is in the room.
- The baseline version rises with each accepted change, and the status compares with the latest one.

## Mistakes to avoid

- Accepting small changes one at a time until the end date has moved by a month: show the cumulative impact of
  accepted changes in each assessment.
- Calling a gold-plated extra the team wants "in scope".
- Re-planning silently after a change instead of re-baselining with a date and a version.
- Arguing the change with the requester: lay out the options and let the decider choose.

## Where it goes

`projects/<project>/changes.md`, then a `change-log` document with `knowledge.write` after each decision (open
requests, decisions, cumulative impact on dates and cost). The answer to the requester is a draft that the lead
brings to {{owner_display}}.
