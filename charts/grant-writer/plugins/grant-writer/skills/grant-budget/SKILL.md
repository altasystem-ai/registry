---
name: grant-budget
description: Checks a grant budget table and its co-funding plan for consistency with the funder's budget rules and with the rest of the file (eligible cost categories, periods, staff costs against person-months, indirect costs as the rules define them, funding rate and ceiling, resources equal to uses, own share and other aid declared, the same figures across documents, cash timing of advance, instalments and balance), and lists the points left to the person who prepares the budget. Use for "check the budget", "co-funding plan", "budget table", "matching funds", "funding rate", "eligible costs", "plan de financement", "budget prévisionnel", "cofinancement". Never sets an amount.
---

# Budget table and co-funding plan consistency

The budget is where a file is most often refused or cut, and where a funder later asks for money back. This skill
checks; it does not set amounts. The person who prepares the budget (the setup names who, often with the role
`finance`) decides each figure.

## Inputs to ask for

- The budget table and the co-funding plan as prepared, on the funder's form when there is one.
- The funder's budget rules: eligible and excluded costs, cost periods, the method for staff costs, the rule for
  indirect costs, the funding rate and ceiling, the treatment of tax on purchases, in-kind contributions, as written in
  the call. A rule not in the text is "to confirm".
- The sources of the figures: quotes, payroll summary or salary scale (as totals by role, not by named person if
  possible), depreciation schedule, accounts, letters of the other funders.
- The narrative and the work plan (person-months, deliverables, months).

## The two tables

- **Uses (costs)**: by category as the rules define them, usually staff, subcontracting and external services,
  equipment (often only its depreciation over the project's period), travel, other direct costs, indirect costs.
- **Resources (co-funding plan)**: the grant asked, other public aid (each named, with its status: obtained, asked,
  planned), private funding, the structure's own funds, in-kind contributions if the rules accept them, revenue the
  project earns if the rules require to deduct it.

Resources equal uses, to the unit.

## Checks

1. **Form**: the funder's form is used unchanged, every required cell filled, no formula broken, totals correct.
2. **Eligibility of each line**: category allowed, period inside the project's dates (and after the date the rules set
   as the start of eligibility), no excluded cost (as the text lists them), tax on purchases treated as the rules say.
3. **Staff costs**: person-months by work package match the work plan; the cost per month follows the method of the
   rules; nobody is above full time across all projects.
4. **Indirect costs**: computed as the rules define them (flat rate on a stated base, or real costs with a key); never
   both.
5. **Arithmetic and rate**: the grant equals the eligible costs times the rate, within the ceiling; rounding as the
   form asks.
6. **Co-funding**: each other source named, with its status and its document; the same cost is not funded twice; the
   total of public aid respects the limits the text states; the own share is funded by something real (cash, a loan,
   other revenue), checked with the role `finance`.
7. **Consistency across documents**: the same total, the same grant asked, the same dates in the form, the narrative,
   the summary, the letters of partners and the co-funding letters.
8. **Plausibility**: lines with no quote, round figures with no basis, a line much larger than the work it serves,
   subcontracting that carries the core of the project when the rules limit it. Flag; do not change.
9. **Cash timing**: the advance, the instalments and the balance as the rules set them, and the date the balance can
   be expected (after the final report and its review). Send this to the role `finance` for the cash plan: the
   structure pays first and is paid back later.

## Template

```markdown
# Budget check: <call>, version of the budget dated YYYY-MM-DD

State: <consistent / n points to fix / blocking: ...>

## Totals
Uses: ... Resources: ... Difference: ... Grant asked: ... Rate: ... % (rule: ... %, section ...) Ceiling: ...

## Points to fix (the person who prepares the budget decides)
| # | Line | Check | What was found | Rule (section) | Suggestion |

## Co-funding plan
| Source | Amount | Status | Document | Same costs as another source? |

## Cash timing
| Date (expected) | Payment | Amount | Condition |

## Rules to confirm
```

## Rules

- You never change an amount. You state the issue, the rule, and what would make the line consistent.
- No cost is described as if it were not funded elsewhere when it is. Aid already received is always declared.
- Figures about named people stay in the source file; the check speaks of roles and totals.

## Mistakes to avoid

- A budget that balances only because the own share is a plug figure with no funding behind it.
- Equipment charged at full price when only its depreciation over the project is eligible.
- Forgetting that the balance is paid months after the end: the cash plan must carry the gap.

## Where it goes

`calls/<call>/budget-check.md` in the workspace, a short note in the thread, and the cash timing to the role
`finance` through the lead or a thread.
