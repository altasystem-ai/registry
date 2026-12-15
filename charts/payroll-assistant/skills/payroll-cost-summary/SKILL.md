---
name: payroll-cost-summary
description: Prepares the yearly payroll cost summary for the finance controller from the monthly payroll journals or the provider's yearly totals (gross pay, employer contributions, benefits, other personnel costs, headcount and full-time equivalents, month by month, against budget if any), reconciled with the journals and free of any named salary. Use for "payroll cost", "personnel cost of the year", "cost per employee", "headcount and FTE", "payroll budget", "year-end payroll totals". Not for the cash forecast or the budget analysis (role finance) nor for the accounting entries (role bookkeeping or the accountant).
---

# The yearly payroll cost summary

What the employees cost the company over the year, month by month, by nature and by team, tied to the provider's
journals, so the role `finance` can use it without opening any payslip.

## Inputs to ask for

- The year and its monthly payroll journals, or the provider's yearly totals.
- The arrivals and departures of the year (`moves/`), and `staff.md` for teams and working time.
- Other personnel costs the company counts in payroll cost, as {{owner_display}} or the role `finance` defines them
  (benefits paid outside payroll, training, recruitment fees): a list with their source.
- The payroll budget of the year, if any.

## Step by step

1. **Monthly totals** from each journal: gross pay, employer contributions, benefits through payroll, other items,
   total employer cost, net paid. Copy the provider's totals; do not recompute them.
2. **Reconcile**: the sum of the months equals the provider's yearly totals; any gap is listed with its month.
3. **Headcount and FTE**: headcount at each month end and FTE (working time over full time, as the setup defines full
   time). Average FTE of the year.
4. **Ratios**: average employer cost per FTE; employer cost over gross pay; share of one-off items (bonuses,
   departures). Each ratio shows its formula.
5. **Movements**: cost of arrivals and departures of the year as totals; one-off departure costs shown apart.
6. **Against budget**, if there is one: month and year, difference in amount and in percent, with the reason when
   known (a hire earlier or later than planned, a bonus, an absence).
7. **Next year**: the known facts that will change the cost (signed hires, known departures, decided raises in
   total), listed without estimating any rate change; the forecast belongs to the role `finance`.

## Template

```markdown
# Payroll cost YYYY (source: journals YYYY-01 to YYYY-12, provider totals of YYYY-MM-DD)

Total employer cost: <amount>. Average FTE: <n>. Average cost per FTE: <amount>.
Reconciled with the provider's yearly totals: yes / gap of <amount> (see below).

## By month
| Month | Headcount | FTE | Gross pay | Employer contributions | Benefits and other | Employer cost | Budget | Difference |

## By team (totals only, teams of 3 or more people)
| Team | Average FTE | Employer cost | Share |

## One-off items
| Nature | Amount | Months |

## Known changes for next year
## Gaps and open questions
```

## Rules

- No line of the summary allows a named person's pay to be read: a team of fewer than 3 people is merged with another
  or shown in the company total.
- Contribution rates are not stated; only the amounts the journals show.
- Every amount names its journal and month.

## Quality checks

- [ ] The months sum to the year and to the provider's totals.
- [ ] Headcount reconciles with arrivals and departures.
- [ ] No named person, no group small enough to identify one.

## Where it goes

`cost/YYYY.md` in the workspace, then a `payroll-cost` document with `knowledge_write` for the role `finance`; the
role `bookkeeping` may use the monthly totals to tie its payroll accounts.
