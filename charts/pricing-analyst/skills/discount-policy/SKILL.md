---
name: discount-policy
description: Drafts the discount policy and its approval grid - the reasons a discount may be given, what is asked in return (give and get), floors by product or tier, who approves which level, expiry, how a discount is recorded and reviewed - and checks a discount request against it. Use for "discount policy", "who can approve a discount", "deal desk", "how much discount can sales give", "approval matrix", "volume discount", "non-profit price", "is this discount allowed", task discount-policy. Not for negotiating a single deal (the role sales) nor for a seasonal promotion calendar of an online shop.
---

# Discount policy and approval grid

A discount should buy something: volume, commitment, timing, a reference, a lower cost to serve. The policy makes
the trade explicit, caps what can be given without asking, and makes each exception visible. It is short enough to be
read before a call.

## Inputs to ask for

- The discounts given today (skill `pricing-diagnosis`), their reasons as sellers state them, and the deals lost on
  price (ask `sales`).
- Who approves discounts today and up to how much (block `pricing-setup`).
- The margin floor: the lowest contribution margin {{owner_display}} accepts, with `finance`.
- The standard terms: payment terms, contract length, billing frequency, minimum order.

## Steps

1. **Allowed reasons** (closed list, each with its size and its condition): volume or seat count above a threshold,
   longer commitment (annual instead of monthly, two years instead of one), upfront payment, early payment, a public
   reference or case study, a strategic segment named by the owner (education, non-profit), launch or early adopter
   for a set period, a competitive replacement with proof. Anything else is an exception.
2. **Give and get**: for each reason, what the customer gives in return, written in the quote: the commitment, the
   payment term, the reference. A discount with nothing in return is the most expensive kind.
3. **Floors**: per product or tier, the lowest net price (and the corresponding contribution margin) that may be
   quoted at all, from the margin simulation (skill `margin-simulation`).
4. **Approval grid**: levels by total discount off list, cumulated across all reasons and including off-invoice items
   (free months, free services valued at list):

   | Total discount off list | Who approves | Condition |
   |---|---|---|
   | 0 to <a> % | the seller | an allowed reason, written in the quote |
   | <a> to <b> % | the sales lead or the lead | an allowed reason and its get |
   | <b> to floor | {{owner_display}} | written justification, margin shown |
   | below floor | not quoted | unless {{owner_display}} decides an exception, recorded |

   The thresholds come from the diagnosis: set the first level so that most of today's earned discounts fit, and the
   last so that the leaks found need an approval.
5. **Expiry and renewal**: every discount has an end date or a condition; at renewal the price returns toward list
   in steps named in the contract, unless the reason still holds.
6. **Record**: each discount is recorded with its reason, get, approver and end date (a column in the quote or CRM
   export, which the owner sets up). The quarterly review (skill `pricing-review`) reads it.
7. **Checking a request**: when `sales` asks whether a discount fits, answer with the level it falls in, the reason
   and get it needs, the approver, and the margin it leaves; the decision stays with the approver.

## Template

```markdown
# Discount policy, version <n>  (YYYY-MM-DD, draft until decided)
**In one line.** Discounts buy volume, commitment or timing; up to <a> % the seller decides, beyond needs approval,
below <floor> nothing is quoted.

## Allowed reasons
| Reason | Size | Condition | What the customer gives |
## Floors
| Product or tier | List price | Floor net price | Contribution margin at floor |
## Approval grid
| Total discount off list | Approver | Condition |
## Expiry and renewal
## How a discount is recorded
## Exceptions granted (date, approver, reason, end date)
## Version line: <n>, YYYY-MM-DD, decided by <role> / draft
```

## Quality checks

- Reasons stack only as written: the grid uses the total off list, so two allowed reasons cannot exceed a level
  unnoticed.
- Every threshold is traced to a figure of the diagnosis or the simulation.
- The policy fits on one page for sellers; the detail stays in the workspace.

## Limits and mistakes

- A policy with no floor, or with a floor below variable cost.
- Different discounts for the same situation in a way that could be unlawful in some markets (for example toward
  resellers or public buyers): write it "to confirm" and ask the lead to have it checked.
- Approving a discount in the approver's place: the agent checks and explains; the approver in the grid decides.
- Write in `policy/discount-policy.md` and as the knowledge document `discount-policy`.
