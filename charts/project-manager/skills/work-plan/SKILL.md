---
name: work-plan
description: Breaks an approved project into a work breakdown structure (100 % rule, work packages of one to ten days), estimates each package in three points, orders the work by its dependencies, finds the critical path, places the milestones, checks the load of each person, and fixes the baseline the project will be measured against. Use for "plan the project", "work breakdown", "WBS", "Gantt", "how long will it take", "when can we deliver", "critical path", "who does what", "re-plan". Not for the charter (skill project-charter) nor for the weekly status (skill status-report).
---

# Work breakdown, estimates and the baseline plan

A plan answers four questions: what work, in what order, by whom, and when it ends. It is built from the charter,
from the estimates of the people who do the work, and from their real availability. The method is the usual one of
PMI and PRINCE2 (product breakdown, then activities, then a schedule), kept to a single file.

## Inputs to ask for

1. The approved charter (skill `project-charter`). Without it, plan nothing: ask for it first.
2. The people on the project and how much of their week they give it, with their known absences.
3. The estimates already given, and who gave them.
4. Fixed dates: events, deliveries from suppliers, holidays, a customer's acceptance window.

## Steps

1. **Work breakdown (WBS).** Start from the deliverables of the charter and break each one into the pieces of work
   that produce it. Two rules:
   - **100 % rule**: the children of an element add up to all of its work, nothing more. Project management itself
     (meetings, status, change control) is one branch too.
   - **Work packages** of one to ten days of work (the 8/80 rule: between 8 and 80 hours), each with a result that
     can be checked and one owner. Smaller is micromanagement; bigger cannot be tracked.
   Name packages by their result ("supplier chosen"), number them (1.1, 1.2, 2.1).
2. **Estimate in three points.** For each package ask the person who will do it for an optimistic (O), most likely
   (M) and pessimistic (P) effort. Expected effort E = (O + 4M + P) / 6 (PERT); spread = (P - O) / 6. A package whose
   P is more than three times its O hides an unknown: log it as a risk or an assumption (skill `raid-log`). An
   estimate you make yourself is labelled "Paul's estimate, to confirm".
3. **Effort to duration.** Duration = effort divided by the share of the week the person really gives the project.
   A person at 40 % on a 3-day package needs about 7.5 working days.
4. **Dependencies.** For each package, what it waits for (finish to start by default). Note external dependencies
   (a supplier, a customer's answer, another project) separately: each goes to the RAID log with its owner and date.
5. **Critical path.** Compute the earliest start and finish of each package along its dependencies. The longest
   chain from start to end is the critical path: any day lost on it is a day lost on the end date. Packages off the
   path have float (the days they can slip without moving the end). Mark both.
6. **Milestones.** Three to seven checkable results with a date, each at the end of a group of packages, at zero
   duration. Put one at each point where the sponsor decides (approve a design, accept a delivery).
7. **Load.** Add up each person's work per week. Above 100 % of their stated share, level: move packages with float
   first, then ask the sponsor (more time, fewer deliverables, more people).
8. **Contingency.** Add a visible buffer before the final milestone, sized from the spread of the critical path (a
   common rule: the square root of the sum of the squared spreads of its packages, or 10 to 20 % of its duration
   when estimates are single figures). The buffer is the sponsor's to release, never hidden inside tasks.
9. **RACI.** For each milestone: Responsible, Accountable (one only), Consulted, Informed.
10. **Baseline.** When the sponsor agrees, freeze the dates and the effort as the baseline, dated. From then on,
    changes go through skill `change-control`, and the status compares the forecast with the baseline.

## Template

```markdown
# Plan: <project>  (baseline v1 agreed YYYY-MM-DD | proposed)

- End date: YYYY-MM-DD with buffer of N days   - Critical path: 1.1 -> 1.3 -> 2.2 -> 3.1

## Work breakdown and estimates
| WBS | Work package (result) | Owner | O | M | P | E (days) | Waits for | Start | Finish | Float | Critical |
|---|---|---|---|---|---|---|---|---|---|---|---|

## Milestones
| # | Milestone | Baseline date | Forecast | Accepted by |
|---|---|---|---|---|

## Load per person and week
| Person | Share | W1 | W2 | W3 | ... |
|---|---|---|---|---|---|

## RACI
| Milestone | R | A | C | I |
|---|---|---|---|---|

## External dependencies (see RAID log)
## What this plan assumes
```

## Quality checks

- Every deliverable of the charter appears in the WBS; nothing in the WBS is out of the charter's scope.
- Every package has one owner, a result and an estimate with its author.
- The end date comes from the critical path plus the buffer, never from the wished date. When the plan cannot meet a
  fixed deadline, say so with the options (less scope, more people, a later date), in that order of cost.
- No person is loaded above their stated share in any week.

## Mistakes to avoid

- Planning to the wished date and squeezing the estimates to fit.
- Single-figure estimates with no range: the end date then looks more certain than it is.
- Forgetting the time of the people who accept: a customer's review of a week is on the critical path.
- A Gantt chart with two hundred lines for a project of six weeks.

## Where it goes

`projects/<project>/plan.md`, the milestones in `portfolio.md`. The agreed plan is summarised in the `project-charter`
document (milestones and end date) with `knowledge.write`.
