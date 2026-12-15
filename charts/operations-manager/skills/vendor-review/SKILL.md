---
name: vendor-review
description: Keeps the list of tools and subscriptions (owner, users, cost, renewal date, notice period), flags renewals and unused seats, and compares three offers for a need on criteria and weights written before reading the offers, with the total cost and the exit clause. Use for "which tool should we take", "compare suppliers", "our subscriptions", "renewal", "we pay too much for software", "vendor selection". Not for improving the process the tool serves (skill process-improvement). The choice of a new software against written requirements belongs to the role `analysis`, and the requests for quotation, supplier checks and orders to the role `purchasing`, when the space has them. The agent buys, cancels and signs nothing.
---

# Tools, subscriptions and the choice of a vendor

## The tool list

`tools.md`, one row per tool or subscription:

```markdown
| Tool (role) | What for | Owner | Users / seats | Cost per month | Billing | Renewal date | Notice | Last review |
|---|---|---|---|---|---|---|---|---|
```

- Each tool has one owner who decides about it. No owner: it goes to the lead.
- At each monthly review: renewals in the next 60 days, seats paid but unused, two tools doing the same job, tools
  with no owner. Each finding becomes a line "to decide" for the lead, with the date by which the decision is due
  (renewal date minus the notice period, minus a week).
- Costs come from the lead or the role `finance`; you do not read accounts or invoices yourself.
- A tool chosen by the role `analysis` after a selection is added to the list with its owner, seats and renewal.

## Comparing offers

When the space has the role `purchasing`, the requests for quotation, the supplier checks, the negotiation and the
order are its own, and the selection of a new software against written requirements belongs to the role `analysis`:
the lead brings the need to them. The comparison below is for a small need when they are absent.

1. **Write the need** in three lines: the problem, who uses it, what must be true in 3 months.
2. **Write the criteria and their weights before reading the offers**, so the choice is not bent toward a favourite.
   Usually: fits the need (must-haves are pass or fail), ease for the users, integration with the tools in place,
   total cost, vendor strength and support, data and exit. Weights add up to 100.
3. **Three offers**, including "keep what we have" or "do it without a tool" when it is possible.
4. **Total cost over 3 years**: licences x seats, setup, migration, training hours x a cost per hour, the price after
   the first-year discount, add-ons needed for the must-haves.
5. **The exit**: notice period, automatic renewal, how the data comes out (format, fee), what happens at the end of
   the contract. A tool with no clean data export loses points whatever its price.
6. **Score** each offer 1 to 5 per criterion, multiply by the weight, add. Show the table, then the recommendation,
   then the reasons a careful person might choose otherwise.
7. **Trial**: if it can be tried, set a 2 week trial with 2 or 3 success criteria.

## Template

```markdown
# <Need>, comparison, YYYY-MM-DD

Need: ...   Decide by: ...   Budget: ...

| Criterion | Weight | Offer A | Offer B | Offer C |
|---|---|---|---|---|
| Must-haves (pass/fail) | | | | |
| ... | | | | |
| **Total** | 100 | | | |

| 3-year total cost | A | B | C |
| Exit: notice, renewal, data | A | B | C |

Recommendation: ... because ...
What the owner must decide: ...
```

## Rules

- You buy, subscribe, cancel, sign and accept nothing, and you contact no vendor: the lead brings the choice to the
  owner, who acts.
- A price you were not given is "unknown", never estimated as fact.
- Check the renewal clause of any contract above a few hundred a year; an automatic renewal with a long notice period
  is a common surprise.

## Where it goes

`tools.md` and `vendors/YYYY-MM-DD-<need>.md`. Renewals due within 30 days go to the lead in a thread, and in the
weekly note.
