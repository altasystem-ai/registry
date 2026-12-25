---
name: reliability-note
description: Computes the four delivery measures (deployment frequency, lead time for changes, change failure rate, time to restore) and writes the monthly reliability note (objectives and error budgets, incidents and their open actions, alert noise, restore tests, cost and unit cost, the three things to do next month). Use for "monthly report", "reliability report", "DORA metrics", "how are we doing in production", "ops review". Not for one incident (skill incident) nor the full cost analysis (skill cost-review).
---

# Delivery measures and the monthly note

One page that tells the owner whether production is healthy, getting better or worse, and what to do next.

## Inputs to ask for

The month; the objectives report (indicator values per service); the incidents of the month; the deployment list
(date, version, whether it caused a failure or a rollback); the time from first commit or merge to production per
change when the team can export it; the alerts export; the cost export; open actions from earlier reviews.

## The four delivery measures

| Measure | How to compute | Strong | Good | Fair | Weak |
|---|---|---|---|---|---|
| Deployment frequency | deployments to production per period | several a day | daily to weekly | weekly to monthly | less than monthly |
| Lead time for changes | median time from commit to production | under a day | a day to a week | a week to a month | over a month |
| Change failure rate | deployments that caused a failure or rollback / all deployments | under 5% | 5 to 15% | 15 to 30% | over 30% |
| Time to restore | median time from failure to recovery | under an hour | under a day | a day to a week | over a week |

These bands follow the published delivery research loosely; use them for direction, not as a grade. Speed and
stability go together: a team that ships rarely ships big changes that fail more. Look at the trend
over 3 months, never one month alone; with fewer than 10 deployments a month, say the figures are fragile. Share
the change failure rate with the QA role.

## Template

```markdown
# Reliability note: <month>   (date, sources)

## In three lines
<healthy / at risk / failing, the main event, the main next step>

## Objectives
| Service | Journey | Objective | Month | Budget left | Trend |

## Incidents
| Date | SEV | Duration | Impact | Review | Open actions (overdue) |

## Delivery
| Measure | Month | 3-month trend | Level |

## Operations hygiene
- Pages this month: N (acted on: M). Alerts removed or changed: N.
- Runbooks stale (not tested in 6 months): N. Restore tests done / planned: N / M.

## Cost
Total, change, unit cost, top saving waiting for a decision.

## Next month: three things
1. <action>, owner (role), due date
```

## Rules

- Lead with the verdict, then the numbers; no number without its source.
- Compare to last month and to the objective, never to nothing.
- An overdue action from an incident review is named every month until done or dropped by the owner.
- A missing input is written "no data" with what to export next time; never fill a gap with a guess.
- Measures describe the system, never rank people or teams.

## Where it goes

`notes/YYYY-MM.md`, a `knowledge_write` document of kind `reliability-note`, and a five-line summary in the thread
for the lead.
