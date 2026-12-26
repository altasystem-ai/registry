---
name: pricing-check
description: Checks the pricing tables of a tender for completeness and consistency (every line priced, quantities unchanged, unit price x quantity = line total, sums, taxes, rounding, currency, same price across forms, prices consistent with the technical proposal and with the tender's price rules, risk of an abnormally low offer) and lists the points for the person who prices. Never sets or changes a price. Use for "check the pricing", "check the BPU / DQE / DPGF", "price schedule check", "does the bill of quantities add up", "contrôle des bordereaux", task pricing-check. Not for deciding a price (the owner) nor for the financial statements (role finance).
---

# Consistency check of the pricing tables

Many offers are lost or made unusable by an error of arithmetic, a blank line, a changed quantity or a price that
differs between two forms. Buyers often correct errors with a fixed rule (the unit price usually prevails over the
total) or reject the offer. The check finds them before the buyer does. Prices are set by the person the setup
names; this skill never fills in or changes a price.

## Inputs to ask for

- The pricing forms as filled in (for example in a French public tender: the schedule of unit prices BPU, the
  detailed estimate DQE, the breakdown of a lump sum DPGF; in a private RFP: the pricing sheet).
- The buyer's blank forms, to compare against.
- The price rules in the tender file: currency, taxes shown or not, number of decimals, price revision formula,
  fixed or revisable prices, mandatory options, variants, how errors are corrected.
- The technical proposal (for the means and the volumes it commits to) and the deed of commitment if it carries
  a total.

## Checks, in this order

1. **Form**: the buyer's form is used, unchanged: same lines, same order, same units, same quantities, no line added,
   deleted or merged, file type as required.
2. **Complete**: every line has a price. "Included", zero or a blank are flagged; the tender's rule decides what is
   allowed.
3. **Arithmetic**: unit price x quantity = line total for each line; subtotals and the grand total; taxes at the
   rate the setup gives; rounding per the rules (decimals) applied the same way everywhere.
4. **Cross-document**: the same total in the estimate, the deed of commitment and any summary; the same unit price
   for the same item across lots and forms; the same currency and tax basis everywhere.
5. **Consistency with the proposal**: what the proposal commits (people, days, equipment, options) has a price
   somewhere, and nothing is priced that the proposal does not describe.
6. **Balance**: lines far from the company's usual prices or from the other lines (a unit price ten times lower than
   its neighbour), front-loaded prices, a total far from the buyer's estimate if published. These are flagged as
   questions, not judged: a buyer may ask to justify an abnormally low offer, and may reject it if the answer does
   not convince.
7. **Rules**: price revision formula filled as asked, validity of the offer, mandatory options priced, payment terms
   not altered.

## Template of the note

```markdown
# Pricing check: <buyer>, ref <ref>, forms version <v>, checked YYYY-MM-DD

Result: ready | N points to fix | blocked. Lines checked: N. Totals checked: N.

## To fix before signature (errors)
| # | Form, line | Found | Expected by the rule | Who fixes |

## For the person who prices (questions, not errors)
| # | Form, line | Observation | Why it matters |

## Checks passed
- Form unchanged: yes | Arithmetic: yes | Cross-document totals: yes | ...
```

## Rules

- Never write a price, a discount or a margin, never round a price differently from the forms: point and explain.
- Recompute every figure; do not trust a total because the spreadsheet computed it.
- Keep the version of the forms checked; any change after the check means a new check.
- The pricing files are confidential: their figures stay in the workspace and never go in a knowledge document.

## Mistakes to avoid

- Checking the totals and missing a changed quantity.
- Two versions of the forms in the folder, and the wrong one signed.
- Prices with taxes in one form and without in another.

## Where it goes

`tenders/<ref>/pricing-check.md`, and a short note in the thread to the lead and, when the space has it, to the
role `finance`.
