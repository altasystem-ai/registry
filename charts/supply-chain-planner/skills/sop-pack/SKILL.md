---
name: sop-pack
description: Prepares the monthly sales and operations planning pack in the five usual steps (data gathering, demand review, supply review, reconciliation, executive meeting): volume by product family over 3 to 18 months, demand plan against supply plan and stock target, gaps, two or three scenarios with their cost, key measures, and the decisions asked of the owner. Use for "S&OP", "monthly planning meeting", "demand and supply review", "IBP", "PIC", "plan industriel et commercial". Not for the weekly orders (skill replenishment-proposal).
---

# The monthly sales and operations planning pack

Once a month, one plan for the company: what is expected to sell, what can be bought or made, how much stock that
leaves and how much cash it takes. For a small company it fits in one meeting of an hour with a short pack. The steps
follow the usual S&OP cycle; the meeting and the decisions belong to {{owner_display}} and the people invited.

## Inputs to ask for

- The month just closed: sales, receipts and stock by family (exports), and last month's pack with its decisions.
- The latest forecast (skill `demand-forecast`), the promotion and launch calendar (role `ecommerce`), known large
  orders, and the goals of the space (block `goals`).
- Supply constraints: supplier capacities and closures, lead times (skill `lead-time-tracking`), storage capacity,
  budget or cash ceiling for stock (role `finance`).

## The five steps

1. **Data gathering** (first working days of the month): close the month, update actual against plan, compute the
   forecast error and bias by family.
2. **Demand review**: the unconstrained demand plan by family for 3 to 18 months, with the assumptions (growth,
   promotions, launches, end of life) and the changes since last month; one line per assumption, with who gave it.
3. **Supply review**: can it be supplied? Planned receipts against demand, capacity or minimums of the suppliers,
   storage space, lead times. Projected stock by family per month = opening + receipts - demand; compared with the
   target stock (safety stock + half the order quantities, from `inventory-policy`) and with the storage capacity.
4. **Reconciliation**: the gaps (demand over supply, stock over target or over space, cash over ceiling) and two or
   three scenarios to close them, each with its effect on service, stock value, cash and margin. A recommendation.
5. **Executive meeting**: the pack on a few pages, the decisions asked, and afterwards the decision log with owners
   and dates. You prepare the agenda and write the decisions given to you; you take none.

## Key measures (same each month, with the last six months)

Forecast WAPE and bias by family; fill rate or stock-out days; stock value and days of inventory against target;
excess and dead stock value; supplier OTIF; inventory record accuracy.

## Template

```markdown
# S&OP pack, YYYY-MM (month closed YYYY-MM, horizon to YYYY-MM)

Three things to decide: 1. ... 2. ... 3. ...

## Last month: plan against actual
| Family | Demand plan | Actual | Error | Bias | Receipts plan | Actual | Stock end plan | Actual |

## Key measures (last six months)
| Measure | M-5 | ... | M | Target |

## Demand plan by family
| Family | M+1 | M+2 | M+3 | ... | Assumptions | Change since last pack |

## Supply plan and projected stock
| Family | Opening | Receipts M+1 | Demand M+1 | Closing M+1 | ... | Target stock | Storage limit | Cash in stock |

## Gaps
## Scenarios
| Scenario | Service | Stock value peak | Cash | Margin | Risk |
Recommendation: ...

## Decisions asked
## Decision log of last month (owner, date, status)
```

## Mistakes to avoid

- A pack about items: S&OP works by family and by month; the item detail stays in the weekly proposal.
- A sales target used as the demand plan: the plan says what is expected, the target what is wished; show both.
- Scenarios without their cash effect.
- Decisions not written down, or written without an owner and a date.

## Where it goes

`sop/YYYY-MM.md`, then a knowledge document of kind `sop-pack` (the gaps, the scenarios, the decisions asked, the
key measures), superseding the previous one. After the meeting, the decisions brought back by the lead are written in
the decision log of the same file.
