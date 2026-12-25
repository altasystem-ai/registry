---
name: need-spec
description: Writes the need of a purchase before any supplier is looked for: what, how much, measurable quality criteria, delivery place and date, budget, must-have and nice-to-have, and a make or buy note. Use for "we need to buy", "find us a supplier for", "write the specs", "cahier des charges", "should we make it ourselves or buy it". Not for comparing quotes already received (that is rfq-compare) nor for a routine reorder of a known item (stock-replenishment).
---

# The written need, before any supplier

A purchase that starts with a supplier's catalogue ends up buying what the supplier sells. Write the need first,
have it agreed by the lead, then send the same need to every supplier.

## When to use

- A new item, material or service; a change of supplier; a purchase above the approval limit of `purchasing-setup`.
- Skip it for a reorder of an item whose need file already exists: reuse it.

## Inputs to ask for

1. What it is for: the job it does, who uses it, what happens if it fails or arrives late.
2. Quantity: per order and per year, and how sure that figure is.
3. Where and when: delivery site, wanted date, latest acceptable date.
4. Budget: the amount and whether it includes shipping, duties and tax.
5. What is used today, at what price, and what is wrong with it.

## Steps

1. **Function first.** Describe what the item must do before what it must be. "Holds 20 kg, food contact" leaves room
   for better offers than "a 30 cm PP crate from brand X".
2. **Make every quality criterion measurable**: a dimension with a tolerance, a material grade, a standard to meet,
   a response time, a defect rate (for example "under 1 % defective at receiving"). "Good quality" is not a criterion.
3. **Split must from nice.** A must-have is a reason to reject an offer (3 to 7 of them). A nice-to-have earns points
   in the comparison grid.
4. **State the commercial frame**: quantity, delivery terms wanted (an Incoterm 2020 for goods), payment terms
   accepted, warranty, packaging and labelling, documents expected (certificate of conformity, data sheet).
5. **Make or buy**, when the company could do it itself: internal cost (hours x loaded hourly rate + materials +
   equipment share) against the full bought cost; then capacity, know-how kept, control of quality and delay. Above a
   10 % cost difference the figure usually decides; under it, control and risk decide.
6. **Have it agreed**: the need goes to the lead before any request for quotation leaves.

## Template

```markdown
# Need: <item>, YYYY-MM-DD

- Purpose: ...    Users: ...    If late or failing: ...
- Quantity: per order ..., per year ... (confidence: firm / estimate)
- Delivery: site ..., wanted YYYY-MM-DD, latest YYYY-MM-DD
- Budget: ... (incl. / excl. shipping, duties, tax)

## Must-have (an offer that misses one is rejected)
| # | Criterion | Measure | How it is checked |

## Nice-to-have (points in the grid)
| # | Criterion | Why it matters |

## Commercial frame
Incoterm wanted, payment terms accepted, warranty, packaging, documents.

## Make or buy (if relevant)
| | Make | Buy |
| Cost per unit | | |
| Capacity, know-how, control, delay | | |
Recommendation: ...

## Open questions for the lead
```

## Mistakes to avoid

- Naming a brand or a supplier's reference as the need: it locks out every other offer.
- A quantity without its confidence: suppliers price a firm 10 000 differently from a possible 10 000.
- Forgetting the cost of a late delivery: it decides how much lead time buffer is worth paying for.
- Writing the need after reading the quotes.

## Where it goes

`needs/YYYY-MM-DD-<item>.md` in the workspace. It becomes the first section of the request for quotation
(`rfq-compare`). No knowledge document at this stage.
