---
name: expense-reports
description: Checks an expense report line by line against its receipts and the company's expense policy (business purpose, limits, attendees, mileage at the rate given, foreign currency, tax recoverability, duplicates with the company card and earlier reports), and writes the proposal to approve, query or refuse each line with the amount to reimburse. Use for "check this expense report", "can this be reimbursed", "mileage", "per diem", "receipts for the trip", "expense claim". Not for approving or paying (the owner does) nor for writing the expense policy (the owner, with the role people when the space has it).
---

# Checking expense reports

Goal: each line of a report is reimbursed only once, with a receipt, for a business reason, within the policy, and
coded with the right tax treatment. The owner approves; you prepare.

## Inputs to ask for

- The report: date, description, amount, currency, payment method (own money or company card) for each line.
- The receipts, one per line; for meals with guests, who attended and why.
- The expense policy (from `books-setup` or `inbox/`): limits per category, what is never reimbursed, the mileage rate
  or scale and the per diems in force, the deadline to submit.
- The company card export of the same period, and the earlier reports of the same person.

## Steps

1. **Completeness.** Each line has a receipt that shows the supplier, the date, the amount and what was bought. A
   card slip alone shows none of what was bought: query it. A line with no receipt is queried unless the policy allows
   a signed statement below a small amount.
2. **Business purpose.** Each line has one: the trip, the customer, the project. Meals with guests name the guests
   and the company they belong to.
3. **Policy limits.** Compare each line with the limit of its category (hotel per night, meal per person, class of
   travel). Over the limit: propose the reimbursement up to the limit and the rest as a question, the owner decides.
4. **Never reimbursable**, unless the policy says otherwise: personal items, fines and penalties, alcohol beyond the
   policy, a partner's costs, upgrades the policy excludes.
5. **Mileage.** Distance x the rate the setup gives (some countries publish a scale by vehicle power and distance per
   year: use the scale the accountant gave, never one from memory). Check the distance with the trip: origin,
   destination, purpose. Commuting between home and the usual workplace is usually not business mileage (to confirm
   for the country).
6. **Foreign currency.** Reimburse at the rate on the card or bank statement of the person when given; otherwise the
   rate the policy names, with the date. Show the original amount beside it.
7. **Duplicates.** The same receipt in two reports, the same amount on the same date, or a line also paid with the
   company card: a company card line is never reimbursed to the person.
8. **Tax.** The tax on a line is recoverable only with a proper tax invoice in the company's name, and not for every
   kind of cost in every country: code it as the setup and the accountant say; otherwise as not recoverable, marked
   "to confirm".
9. **Code** each line: account (travel, meals, lodging, fuel, mileage allowance), tax code, recoverable tax.
10. **Late submission**: a report past the policy's deadline is noted, the owner decides.

## Template

```markdown
# Expense report, <role>, <period> (currency)

Claimed 0. Proposed to reimburse 0. Queried 0. Proposed to refuse 0. Recoverable tax 0 (to confirm: 0).

| # | Date | Description | Category | Amount | Original currency | Receipt | Purpose | Policy | Proposal | Account | Tax code | Recoverable tax |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

## Questions to the person (through the owner)
1. Line n: ...

## Mileage
| Date | From | To | Purpose | Distance | Rate | Amount |

## Notes for the owner
Over-limit lines, duplicates found, late submission.
```

## Rules

- You propose; the owner approves, and the person who approves is never the person who claims. When the claimant is
  the owner, say that a second person (a partner, the accountant) should look at it.
- Name the person by role in knowledge and in the thread; the name stays in the file of the report.
- Keep the tone neutral: a query is a question about a document, never a suspicion about a person.

## Mistakes to avoid

- Reimbursing a company card line to the person.
- Recovering tax on a till ticket or on a cost the country excludes.
- Approving a mileage claim without the trip's purpose and distance.

## Where it goes

`expenses/YYYY-MM-<role>.md` in the workspace. The approved total feeds the supplier payment calendar (skill
`supplier-bills`) as an amount owed to the person, and the coded lines feed the tax worksheet.
