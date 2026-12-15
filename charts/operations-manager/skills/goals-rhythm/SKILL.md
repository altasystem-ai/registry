---
name: goals-rhythm
description: Sets the objectives and key results of a period (3 to 5 measurable key results each), the scorecard of 5 to 15 weekly numbers with an owner and a target, and the operating rhythm (weekly review, monthly review, quarterly reset). Use for "set our goals", "OKR", "KPI", "scorecard", "what should we track", "weekly meeting agenda", "monthly review". Not for the plan of one project (skill project-plan) nor for the weekly note itself (skill weekly-ops-note). When the space has the role `strategy`, the objectives come from it once agreed: this skill turns them into the scorecard and the rhythm.
---

# Goals, scorecard and operating rhythm

## Ask for

1. The space's block `goals` (read it first), and what the owner wants to be true at the end of the period.
2. The numbers the company already has, where they come from, and who can give them each week.
3. The meetings that exist today and who attends.

## Objectives and key results

When the space has the role `strategy`, it prepares the objectives and key results with the owner and hands over the
agreed ones: copy them into `goals.md` as they are, without rewriting them, and keep their weekly follow-up here. Give
it the scorecard and the weekly notes for its quarterly review. Without it, draft them by the rules below.


- 1 to 3 objectives per quarter for a small company. An objective is a qualitative direction ("Customers get their
  order without chasing us").
- Each has **3 to 5 key results**: a number, a start value, a target, a date. "Launch the new site" is a task, not a
  key result; "Quote-to-order rate from 20 % to 30 %" is a key result.
- Score at the end from 0 to 1. Around 0.7 on an ambitious target is a good quarter; 1.0 every time means the targets
  were too easy.
- Each key result has one owner. Tasks that serve it go to project plans or `actions.md`, not into the OKR.

## The scorecard

- **5 to 15 numbers**, read every week, most of them leading (they move before the result: quotes sent, tickets
  open, days of cash) rather than lagging (revenue of the month).
- Each row: the number, its exact definition, the owner, the weekly target, the source.
- A number off target two weeks in a row becomes an item to solve in the weekly review.

## The rhythm

| Meeting | When | Length | Agenda |
|---|---|---|---|
| Weekly review | same day each week | 60 to 90 min | scorecard (5 min), key results on or off track (5), project status (5), actions of last week done or not (5), issues: identify, discuss, solve, one at a time (rest) |
| Monthly review | first week | 2 h | scorecard trends, costs against budget (with finance), projects, one process to improve |
| Quarterly reset | last two weeks of the quarter | half a day | score the key results, set the next ones, retire numbers nobody reads |

## Template

```markdown
# Goals, <quarter>

## Objective 1: <direction>
| Key result | Start | Target | Now | Owner | Confidence |
|---|---|---|---|---|---|

## Scorecard
| Number | Definition | Owner | Weekly target | W1 | W2 | W3 | ... |
|---|---|---|---|---|---|---|---|
```

## Mistakes to avoid

- Ten objectives: nothing is a priority.
- A number without an owner, or with a definition that changes each week.
- Key results that are lists of tasks.
- A weekly review that reports and never solves: keep half the time for issues.

## Where it goes

`goals.md` in the workspace. The key results and the scorecard of the week feed the weekly note (skill
`weekly-ops-note`). A change to the goals themselves is the owner's: propose it to the lead, never write it in the
block `goals`.
