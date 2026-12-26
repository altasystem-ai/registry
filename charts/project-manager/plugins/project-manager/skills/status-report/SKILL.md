---
name: status-report
description: Writes the weekly status report of a project on one page (overall colour by written rules for schedule, scope, budget and risk, milestones baseline against forecast, done this week and planned next, top risks and issues, decisions needed with a date) and keeps the portfolio line of each project. Use for "status report", "weekly update", "where are we", "are we on track", "highlight report", "update for the customer", "portfolio view". Not for the operations note of the week (role operations) nor for the RAID review itself (skill raid-log).
---

# The weekly status report

One page, the same shape every week, so that the sponsor reads the colour and the decisions in a minute and the
history shows the trend. It follows the shape of a PRINCE2 highlight report, with explicit colour rules so that the
colour is a fact and not a mood.

## Inputs to ask for

- The plan and its baseline (skill `work-plan`) and the RAID log (skill `raid-log`).
- What was done and what is late this week: a task export, the team's notes, the meeting notes.
- Time or money spent, when the project tracks them, against the budget.
- Last week's report.

## The colour rules

Rate four dimensions, then the overall colour is the worst of them, unless a written reason says otherwise.

| Dimension | Green | Amber | Red |
|---|---|---|---|
| Schedule | next milestone and end date forecast within the baseline | forecast slips but within the time tolerance, or a critical task is late with a recovery plan | forecast end date beyond the time tolerance |
| Scope | as baselined, changes approved | a change asked and not yet decided | a must-have deliverable cannot be delivered as agreed |
| Budget | spent and forecast within the budget | forecast within the cost tolerance but above budget | forecast beyond the cost tolerance |
| Risk | no open risk scored 12 or more without a response | a high risk open with a response in progress, or a high-severity issue with a plan | a critical risk, or a high-severity issue with no plan |

- Amber means the team can recover within its tolerances; the lead is informed.
- Red means the sponsor must decide (more time, less scope, more money, or stop). A red status always names the
  decision and the date it is needed by.
- A colour may move from green to red in one week only with a line that says why it was not seen earlier; that
  reason becomes a lesson (skill `retrospective`).

## Progress, measured honestly

- A package is done (its result checked) or not done. Use the 0/100 rule for short packages, 0/50/100 (started,
  done) for packages over a week. "70 % done" is not used.
- Milestone trend: for each milestone, the forecast date written each week next to the baseline. A forecast that
  moves every week is a signal, even when each move is small.
- When the project tracks effort or cost, a simple earned value: planned value (PV, the budget of the work planned
  to date), earned value (EV, the budget of the work done), actual cost (AC). Schedule index SPI = EV / PV, cost
  index CPI = EV / AC; below 0.9 is amber, below 0.8 is red unless the plan says otherwise. Use it only when the
  numbers exist; never compute it from guesses.

## Steps

1. Update the plan with what is done (dates of results, not of effort).
2. Recompute the forecast of the next milestone and of the end date along the critical path.
3. Update the RAID log (skill `raid-log`).
4. Rate the four dimensions, then the overall colour, with one line of reason each.
5. Write the decisions needed: the question, the options, your recommendation, the date.
6. Update the project's line in `portfolio.md`.

## Template

```markdown
# Status: <project>, week of YYYY-MM-DD      Overall: GREEN | AMBER | RED (last week: ...)

**In one line.** <the state and why>
**Decision needed.** <question, options, recommendation, by YYYY-MM-DD> | none

| Schedule | Scope | Budget | Risk |
|---|---|---|---|
| G/A/R: reason | G/A/R: reason | G/A/R: reason | G/A/R: reason |

## Milestones
| Milestone | Baseline | Forecast | Last week's forecast | Done |
|---|---|---|---|---|
## Done this week
## Planned next week
## Top risks and issues
| ID | Item | Score or severity | Action | Owner |
|---|---|---|---|---|
## Changes (asked, approved, refused)
## Budget (if tracked): spent ... of ..., forecast ..., SPI ..., CPI ...
```

For a customer, prepare a second version as a draft: no internal costs, no names of people, the same colour.

## Quality checks

- The colour follows the rules; a departure is written with its reason.
- Every late item has a new date and an owner, not "ongoing".
- The report fits on one page; details live in the plan and the log.
- The decisions needed are questions that can be answered yes or no, or by choosing an option.

## Mistakes to avoid

- Watermelon reporting: green outside, red inside. If the team doubts the date, it is amber.
- Listing activity ("many meetings this week") instead of results.
- Changing the baseline to make the forecast look on time.
- A different shape each week: the reader looks for the colour in the same place.

## Where it goes

`projects/<project>/status/YYYY-MM-DD.md`, the line in `portfolio.md`, then a `status-report` document with
`knowledge.write`, one per project, superseding last week's.
