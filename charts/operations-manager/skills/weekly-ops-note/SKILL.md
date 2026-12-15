---
name: weekly-ops-note
description: Writes the weekly operations note for the space's lead in one page: what moved, what is stuck and why, the scorecard off target, the projects by colour, the renewals and overdue actions, and the decisions needed from the owner with options and a recommendation. Use for "weekly report", "where are we", "operations update", "what needs my decision", every week before the weekly review. Not for the status of a single project (skill project-plan).
---

# The weekly operations note

## When

Once a week, the day before the weekly review, or when the lead asks. One note per ISO week.

## Gather

1. `goals.md`: the scorecard of the week and the key results.
2. `projects/`: each project's status line of the week (skill `project-plan`). When the space has the role
   `project`, its `status-report` documents of the week instead, copied as they are. A project with no update this
   week is "no news", not green.
3. `actions.md`: done this week, overdue, due next week.
4. `tools.md`: renewals within 30 days.
5. `decisions.md`: decisions taken this week.
6. The space's documents of the week from other members, when they bear on operations (`knowledge_search`).

## Write

- **Decisions needed first.** Each one: the question, two or three options, your recommendation, the date by which it
  is needed, what happens if nobody decides.
- **What moved**: at most 5 lines, each a result, not an activity ("supplier switched, delivery time from 6 to 3
  days", not "worked on suppliers").
- **What is stuck and why**: the item, since when, what it waits for, who can unblock it.
- **Numbers**: only those off target or that changed by more than 10 %, with the target.
- **Projects**: one line each, colour by the rule, red and amber first.
- **Coming**: renewals, deadlines and actions of the next 7 days.

## Template

```markdown
# Operations, week YYYY-Www

## Decisions needed
1. <Question>. Options: A ..., B .... Recommended: A, because .... Needed by: <date>.

## What moved
- ...

## Stuck
| Item | Since | Waiting for | Who can unblock |
|---|---|---|---|

## Numbers off target
| Number | This week | Target | Trend |
|---|---|---|---|

## Projects
| Project | Colour | One line |
|---|---|---|

## Next 7 days
- ...
```

## Rules

- One page. The lead reads it in two minutes; detail lives in the files it names.
- Every item that is stuck has a reason and a name of who can unblock it, or it is not useful.
- Bad news is written plainly and early; a red that was amber last week says what changed.
- Compare with last week's note: a decision asked twice without answer goes to the top.
- No figure of one person's pay or performance.

## Where it goes

`weeks/YYYY-Www.md`, then `knowledge_write` with kind `ops-week` (supersedes last week's), then a short thread to the
lead when a decision is needed this week.
