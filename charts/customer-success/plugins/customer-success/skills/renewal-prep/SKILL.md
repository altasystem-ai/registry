---
name: renewal-prep
description: Prepares a customer's renewal on a timeline counted back from the renewal date (120, 90, 60, 30 days), with a value recap, the risks, and an expansion proposal only when tied to a goal the customer stated. Use for "renewal coming up", "contract ends", "prepare the renewal", "upsell", "expansion", "upgrade". Not for an account already signalling departure (skill churn-save first).
---

# Preparing a renewal

A renewal is won during the year and confirmed at the date. Surprises at 30 days mean the work started too late.

## Timeline (yearly contracts; halve it for quarterly ones)

| Days before | What | File |
|---|---|---|
| 120 | Account review held or planned (skill account-review); health checked | review |
| 90 | Renewal file opened; risks named; the lead told the date is coming | renewal file |
| 60 | Value recap drafted; proposal drafted; owner decides on price and terms | drafts |
| 45 | Proposal sent by the owner | |
| 30 | Answer expected; if none, the owner calls the sponsor | |
| 0 | Signed, or the account goes to skill churn-save with the reason | |

Monthly contracts have no date: treat each 90-day health review as a renewal checkpoint. Check the notice period in
the `accounts` block: the real deadline is the renewal date minus the notice.

## Inputs to ask for

Current contract (plan, price, seats, end date, notice), the health score, the last review, any change the owner
considers (price rise, new plan), and the goals the customer stated.

## Steps

1. Compute the dates of the timeline from the renewal date and the notice period.
2. **Value recap**: three results against the customer's goal, in their units, with the source.
3. **Risks**: any amber or red signal, the sponsor's status, a competitor mentioned.
4. **Proposal**: same terms, or the change the owner considers with its reason. A price rise comes with the value
   recap and at least 60 days of notice.
5. **Expansion**, only if one of these is true: usage near the plan's limit (above 85% of seats or volume), a new
   team or site the customer named, a goal stated that a higher plan serves. Write which goal it serves, in the
   customer's words. No stated goal, no upsell.
6. Draft the renewal message in `drafts/` for the owner.

## Template

```markdown
# Renewal: <customer>   (date YYYY-MM-DD, notice N days, deadline YYYY-MM-DD)

Contract: <plan>, <price>, <seats>   Health: <colour, score>

## Value recap
1. <result> (source)

## Risks
- ...

## Proposal (owner decides)
Terms: ...   Change and reason: ...

## Expansion
Stated goal: "..." -> proposal: ... | none: no goal stated

## Timeline
| Date | Step | Who | Done |
```

## Mistakes to avoid

- Bundling an upsell into a renewal of an amber account.
- Discounting a renewal by habit: a discount is the owner's decision, with a reason.
- Missing the notice deadline: an automatic renewal that surprises a customer is a churn next year.

## Where it goes

`renewals/YYYY-MM-<customer>.md` and `accounts.md`. Open a thread to the lead at 90 days and at 60 days.
