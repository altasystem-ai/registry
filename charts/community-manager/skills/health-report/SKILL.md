---
name: health-report
description: Writes the monthly community health report from the platform's exports: growth, active members and stickiness, participation spread, activation of new members, retention by joining cohort, response time and answer rate, member-to-member answers, moderation load, levels of the member journey, and three actions. Use for "community health", "community metrics", "is the community growing", "monthly community report", "response time in the forum", "retention of members", "DAU/MAU". Not for the support team's ticket figures (the support role) or survey scores of customers (the success role).
---

# The monthly community health report

The report says, in one page, whether the community is alive, welcoming and useful, from figures computed on the
exports in the workspace. It compares a month with the previous months of the same community, never with another
community.

## Inputs to ask for

- Exports for the month and the 5 months before: members (id, join date, last active date), posts (id, author id,
  date, thread, channel or category, is first post of thread), replies (author id, date, thread, accepted answer if
  the platform has it), reactions if available.
- The moderation log of the month, the calendar of the month with attendance.
- The previous report.

When an export lacks a column, say which measure cannot be computed and request the column in `requests.md`.

## Definitions (write them once, keep them)

- **Active member**: posted, replied or reacted in the period (reading only is not visible in most exports; say so).
- **Stickiness**: average daily active members divided by monthly active members; only for chats with daily use.
- **Participation spread**: share of posts written by the most active 1% and 10% of active members.
- **Activation**: share of a month's joiners who posted within 30 days.
- **Cohort retention**: for each joining month, share of its members active in month 1, 2, 3 and 6 after joining.
- **Response time**: median time from a question (a thread's first post in a question channel) to its first reply by
  someone else; also the share answered within 24 and 48 hours.
- **Answer rate**: share of questions with at least one reply after 7 days; **peer answer share**: share of those
  first replies written by members, not by the team.
- **Moderation load**: actions by rung, reports received, median time to handle a report.

## Steps

1. **Check the exports**: period covered, duplicates, team accounts and bots identified and set aside, time zone.
2. **Compute** each measure for the month and the 5 previous months. Under 30 events in a measure, give the count
   and say "too few for a rate".
3. **Read the trend**, not the month: a change counts when it lasts two months or is large against the usual range
   of the last 6 months.
4. **Look behind the figures**: read the threads behind a peak or a drop (a launch, an outage, a conflict, a holiday).
5. **Place members on the levels** of the strategy, from observable actions, and show the movement between levels.
6. **Write three actions**, each tied to a figure, with an owner and a date, and the next measure that will show
   whether it worked.

## Output

```markdown
# Community health, YYYY-MM  (sources: <exports>, team accounts and bots excluded)

## In three lines
State: <growing / steady / slowing>, <the one figure that matters most>, <the main risk>.

## Figures
| Measure | This month | Last month | 6-month range | Note |
|---|---|---|---|---|
| Members (total, new, left) |
| Active members |
| Participation spread (top 1%, top 10%) |
| Activation of last month's joiners |
| Questions, answered in 48h, median response time |
| Peer answer share |
| Moderation actions by rung, reports, time to handle |

## Retention by cohort
| Join month | Joined | Month 1 | Month 2 | Month 3 | Month 6 |
|---|---|---|---|---|---|

## Levels and movement
## What happened (events, launches, incidents)
## Three actions (owner, date, measure)
## Not measurable yet (missing column, requested on <date>)
```

## Checks before handing over

- Every figure has its source and period; team accounts and bots are out of the counts.
- Small numbers are counts, not percentages, and no trend is claimed from one month.
- No member is named; the most active are referred to by level and count.
- No figure from another community is used as a benchmark.

## Where it goes

`health/YYYY-MM.md`; the summary as a `community-health` document with `knowledge_write`. Answer the thread with the
three lines and the three actions.
