---
name: margin-simulation
description: Simulates what a price change, a new discount or a new tier does to revenue and contribution margin - the break-even volume change, a low, base and high case from a written assumption table, the mix and churn effects, and the assumption that moves the result most - using the unit costs given by finance. Use for "what if we raise prices by", "can we afford a discount", "what does a promotion cost", "break-even volume", "price-volume-margin", "how many customers can we lose", task margin-sim. Not for the company's unit economics, cash forecast or accounts (role finance).
---

# Margin simulation of a price change

A price change moves three things: the price, the volume and the mix. The simulation makes each assumption explicit
and shows the break-even point, so the decision rests on "how many customers can be lost before this is worse"
rather than on a guess of how many will be lost.

## Inputs to ask for

- The change considered: which prices, by how much, for whom (new customers, existing ones, one segment), from when.
- Current volumes and realised prices per product or tier (the diagnosis, skill `pricing-diagnosis`, or the export).
- Unit variable costs per product or customer from `finance`: cost of goods or of delivery, payment fees, variable
  support. Fixed costs are not needed for the comparison; say so.
- Any evidence of customer reaction: past price changes and their churn, the willingness-to-pay reading, lost deals
  on price. When none exists, the reaction is an assumption with a range.

## The break-even volume change

With the contribution margin m as a share of the current price (price minus variable cost, divided by price) and the
price change p as a share (+0.05 for a 5 % rise), the volume change that leaves total contribution unchanged is:

```
break-even volume change = -p / (m + p)
```

Examples, to check the arithmetic: m = 40 %, p = +5 %: -0.05 / 0.45 = -11.1 %, so the rise pays as long as fewer than
11.1 % of the volume is lost. m = 40 %, p = -10 %: 0.10 / 0.30 = +33.3 %, so the cut needs a third more volume just
to stand still. Always compute it and put it in the answer.

## Steps

1. **Baseline**: volume, realised price, variable cost, contribution per unit and in total, per group concerned, over
   12 months.
2. **Assumption table**: for each assumption, the low, base and high value and its source or reason:
   - share of customers who leave or buy less (churn, downgrade), by group;
   - share of new customers lost or gained (conversion change);
   - mix shift between tiers;
   - timing (when the new price applies to each group, grandfathering, notice period);
   - any cost that moves with the change (more support calls, a payment provider's fee on a higher amount).
3. **Compute three cases** over 12 months, month by month when the timing differs by group: revenue, contribution,
   change against baseline. Low case uses all the unfavourable values together.
4. **Sensitivity**: change each assumption alone from low to high and rank them by effect on contribution. The top
   one is what to measure first.
5. **Break-even per group**: the break-even volume change of each group concerned, against the assumed loss.
6. **Read**: whether the change pays in the low case, in the base case only, or not at all; what would have to be true
   for it to pay; the first signal to watch.

## Template

```markdown
# Margin simulation: <change>  (YYYY-MM-DD)
**Answer.** Base case: contribution <+/- x> over 12 months; it pays as long as volume loss stays under <y %>
(assumed <z %>). Low case: <...>. Confidence: <...>.

## Change simulated
## Baseline (12 months, <currency>, <tax basis>)
| Group | Volume | Realised price | Variable cost | Contribution / unit | Total contribution |

## Assumptions
| Assumption | Low | Base | High | Source or reason |

## Results
| Case | Revenue | Contribution | Change vs baseline |

## Break-even volume change per group
| Group | Margin m | Price change p | Break-even | Assumed loss |

## Sensitivity (ranked)
## What to measure first, and the stop condition
```

## Quality checks

- Contribution uses variable costs only and the realised price, not the list price.
- Totals add up across groups and match the baseline revenue of the period within the export's precision.
- The formula and one worked line are shown so a reader can redo the calculation.

## Limits and mistakes

- An elasticity from a textbook or another industry is not evidence: if used, it is an assumption with a wide range.
- Forgetting that a cut is copied by competitors and a rise is not always followed: say which is assumed.
- Mixing the simulation with the company's accounts or cash plan: the cash effect of the change is for `finance`,
  which receives the assumption table.
- Write in `simulations/YYYY-MM-DD-<change>.md`; the conclusion goes into the `price-change-plan` or the
  `price-structure` document it supports.
