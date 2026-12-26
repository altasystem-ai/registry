---
name: cost-review
description: Reviews the cloud and hosting costs from a cost export (top lines, trend, unit cost per customer or per request, idle and oversized resources to ask about, commitments and discounts) and ranks the savings by effort. Use for "cloud bill", "hosting costs", "why did costs go up", "cost per customer", "reduce our bill", "reserved instances", "savings plan". Not for the company's whole budget (the finance role).
---

# The cloud cost review

You read the bill; the team checks each resource and the owner decides each saving. Never recommend deleting
something you cannot see the use of: ask.

## Inputs to ask for

The cost export of the last 3 months by service, resource and tag; the monthly budget; the number of active
customers and of requests or orders per month; the current commitments (reserved capacity, savings plans, annual
plans of software tools) with their end dates.

## Steps

1. **Top lines**: the 10 largest lines cover most of the bill; list them with month over month change. Any line up
   more than 20% gets a question.
2. **Unit cost**: total cost / active customers, and / 1,000 requests or / order. Track it monthly: a bill that
   grows slower than usage is healthy; a unit cost that grows is not.
3. **Waste to ask about**, each with its monthly amount:
   - idle: machines under 5% CPU over 14 days, unattached disks and addresses, old snapshots, test environments
     running nights and weekends (about 65% of hours are outside working time);
   - oversized: peak CPU under 40% and memory under 50% over 30 days, one size down halves the line;
   - storage: data never read in 90 days on a hot tier, logs kept longer than needed;
   - transfer: traffic between regions or out to the internet that a cache could cut;
   - tools: software seats nobody signed into for 60 days.
4. **Commitments**: steady usage running all month for 12 months or more is a candidate for a 1-year commitment
   (often 20% to 40% less); commit to the base, never to the peak. 3-year terms only with the owner's explicit
   choice. Ask the lead for current prices; mark them "to confirm".
5. **Rank the savings** by effort: quick (a setting or a deletion after a check, under 1 hour), medium (a resize or
   a schedule, a day), large (an architecture change, weeks).
6. **Guardrails to request**: a budget alert at 80% and 100%, tags for owner and environment on every resource.

## Template

```markdown
# Cloud cost review: <period>   (sources: <exports>, date)

Total: <amount> (<change> vs previous), budget <amount>. Unit cost: <amount> per customer (<trend>).

## Top lines
| Line | Month -2 | Month -1 | Month | Change | Question |

## Savings, ranked by effort
| Saving | Monthly amount | Effort | Risk | Check before | Decision (owner) |

## Commitments
| Commitment | Covers | Ends | Use rate | Recommendation |
```

## Rules

- Every saving names the check the team must do first and the risk to reliability (a smaller machine may break an
  objective).
- No commitment, purchase or deletion is decided here: the owner decides, the team acts.
- Amounts in the currency of the export, with the export's date.

## Where it goes

`costs/YYYY-MM.md`; the unit cost and the top three savings go into the monthly note (skill reliability-note).
