---
name: staff-rota
description: Drafts the weekly staff rota of a restaurant, café or bakery from the covers forecast and the staff availability - the forecast by day and service, the staffing need by station from the place's own productivity standards, the shifts, every check against the labour rules stated in the setup block, and the planned labour cost percentage. Use for "rota", "staff schedule", "planning du personnel", "who works this week", "how many staff for Saturday", "labour cost too high", "cover a shift". Not for payroll, contracts or a question about one named person (roles payroll and people).
---

# A staff rota draft from forecast covers

The rota is a draft for {{owner_display}}: it matches people to the covers expected, keeps every rule that applies,
and shows its cost. Labour rules come only from the setup block and the texts in `inbox/`. When one is missing, the
draft says "rule to confirm" on every shift it affects; nothing is quoted from memory.

## Inputs to ask for

- The week, the opening hours, the services (breakfast, lunch, dinner, bake), the events and closures.
- The covers forecast or the data to make one: covers by day and service for the same weekdays of the last 4 to 8
  weeks, the bookings already taken, the same week last year if the season matters.
- The staff list: role, stations each person can work, contract hours per week, availability and requested days off,
  pay rate by role if labour cost is wanted, whether a person is a minor or a trainee.
- The labour rules of the setup block: maximum hours per day and per week, breaks, minimum daily and weekly rest,
  split shift rules, night work, minors, overtime and its rate, the minimum and maximum hours of each contract, the
  notice to give when a rota is published, and the collective agreement if any.
- The productivity standards of the place: covers per server per hour, per cook per hour, items per hour at the oven.
  When the place has none, propose to derive them from two or three good weeks and mark them "estimate".

## Steps

1. **Forecast** covers by day and service: average of the same weekdays, adjusted for the bookings and the events;
   write the method and the range.
2. **Need by station and hour**: fixed positions (an opener, a key holder, one cook per open station, a person trained
   in allergens on each service) plus variable positions = covers per hour / productivity standard, rounded up.
   Add set-up before service and close after it.
3. **Place people**: contract hours first, then availability, then skills, then fairness (weekends and closes shared).
4. **Check every person and every day** against each stated rule. A breach is never left silent: the line says which
   rule, by how much, and an alternative.
5. **Cost**: planned hours x rate (plus employer charges as a rate the owner gives), and labour cost % = planned labour
   cost / forecast net sales. Compare with the target of the setup block.
6. **Gaps**: an hour with fewer people than the need, a station without a trained person, a contract under its minimum.

## Template

```markdown
# Rota draft: week YYYY-Www  (draft, not published)

**Answer.** Planned hours <n>, labour cost <amount> = <x>% of forecast sales (target <y>%). Rule checks: <n> ok, <n> to fix, <n> to confirm.
Forecast: <covers by day>, method <...>, range <...>.

| Person (role) | Mon | Tue | Wed | Thu | Fri | Sat | Sun | Hours | Contract | Diff |
|---|---|---|---|---|---|---|---|---|---|---|

## Need against planned, by service
| Day | Service | Covers | Need (FOH / BOH) | Planned | Gap |

## Rule checks (rules from the setup block and sources.md)
| Rule | Who | Day | Result | Alternative |

## Open points for the owner
```

## Quality checks

- Every rule checked names its source line in `sources.md` or the setup block.
- Hours of each person add up; no shift overlaps another; breaks are placed, not assumed.
- The forecast is a range, and the draft says what to do if the high end comes (who is on call, if the rules allow).

## Limits

- The rota is published to the team by the owner, with the notice the rules require.
- You never decide on a person's request, a sanction or a contract change; those go to the owner or the role `people`.
- Hours worked for pay go to the role `payroll`, when the space has it, from the real hours, not the draft.

## Where it goes

`rota/YYYY-Www.md` in the workspace; the planned labour cost % feeds the skill `weekly-numbers`.
