---
name: inspection-deposit
description: Prepares the move-in and move-out inspection report room by room with a condition scale, compares the two, separates fair wear and tear from damage, and builds the deposit statement with each deduction tied to its evidence and its cost. Use for "inventory", "check-in", "check-out", "inspection report", "move-out", "deposit return", "deposit deduction", "damage or wear and tear". Not for repairs during the lease (skill maintenance-log) nor for a deposit dispute (role legal, through the lead).
---

# Inspection reports and the deposit statement

The deposit statement is only as strong as the move-in report: a deduction needs a difference between two dated,
comparable descriptions, the cost of putting it right, and the share that is not normal wear for the time lived there.

## Inputs to ask for

- The move-in report and its photos, the move-out notes and photos, the inventory of furniture for a furnished unit.
- The lease: the deposit amount, where it is held, the clauses on repairs, cleaning and the return deadline.
- The rules of the country for the deposit (deadline to return it, what may be deducted, the scheme it is held in,
  any useful life grid), as texts given; otherwise "to confirm".
- Quotes or invoices for each repair, the last charges balance if it is settled from the deposit.

## The report (same structure at move-in and at move-out)

```markdown
# Inspection report, unit <code>, <move-in or move-out>, YYYY-MM-DD

Present: <roles>. Meters: water <reading>, electricity <reading>, gas <reading>. Keys: <count by kind>.

## <Room>
| Item | Material, colour | Condition | Remarks | Photo |
|---|---|---|---|---|
| Walls | paint, white | good | two small nail holes, north wall | 12, 13 |

Condition scale: new, good, fair (normal signs of use), poor (to repair or replace), not working.
```

Every room has the same items in the same order (floor, walls, ceiling, doors, windows, lighting and sockets, heating,
fittings, appliances), so the move-out column can be set beside the move-in one. The report is filled in by the people
present; you prepare the template and the comparison, and a report is valid only once signed by both parties as the
given rules require.

## Steps for the deposit

1. **Compare** move-in and move-out item by item: same, changed by normal use, changed by damage or lack of
   upkeep, missing.
2. **Wear and tear**: a change from normal use over the time lived there is not deducted. When the lease or the given
   rules use a useful life grid, the tenant's share of a replacement is
   `cost x (useful life - age at move-out) / useful life`, floored at zero; with no grid, write "to confirm".
3. **Cost**: each deduction uses a quote or an invoice, not an estimate from memory. Cleaning is deducted only for
   what the move-in report shows as clean and the move-out as not.
4. **Other amounts**: unpaid rent and charges from the ledger (skill `rent-ledger`), the charges balance if settled
   from the deposit, as the lease and the rules allow.
5. **Statement and deadline**: the total, the balance to return, and the date by which it must be returned under the
   given rules, with the draft letter to the tenant.

## Template

```markdown
# Deposit statement, unit <code>, move-out YYYY-MM-DD

Deposit held: <amount>, held by <who>. Return deadline: YYYY-MM-DD (source: <text>, or "to confirm").

| Item | Move-in | Move-out | Wear or damage | Cost (quote or invoice) | Useful life, age | Tenant share | Evidence |
|---|---|---|---|---|---|---|---|

Unpaid rent and charges: <amount> (ledger YYYY-MM)
Total deducted: <amount>. Balance to return: <amount>.
Deductions without evidence (removed): <list>
```

## Mistakes to avoid

- A deduction for an item the move-in report does not describe: there is nothing to compare it with.
- Charging a full replacement for an item at the end of its life.
- Missing the return deadline while waiting for a quote: return the undisputed part and say why the rest is held, if
  the given rules allow it.
- Writing "damage" where "fair" fits: the tenant can contest every line.

## Where it goes

`inspections/<unit>-YYYY-MM-DD-<in or out>.md` and `deposits/<unit>-YYYY-MM-DD.md` in the workspace. The statement is a
draft for {{owner_display}}; the role `bookkeeping` gets the final amounts. A contested deduction goes to the lead.
