---
name: month-end-books
description: Runs the month-end checklist on the books' side (all bank lines categorised, every account reconciled, sales and supplier ledgers tied to their control accounts, cut-off of invoices, accruals and prepayments to propose, fixed asset additions, payroll and tax accounts checked, suspense cleared) and hands a clean month to the role finance or the accountant. Use for "close the books", "month-end", "is the month ready", "cut-off", "suspense account", "what is left to close". Not for the management report or budget analysis (role finance) nor for posting entries (the accountant or the owner).
---

# The month-end checklist of the books

Goal: within 5 working days of the month end, the books of the month are complete and tied, every open item is named,
and the role `finance` (or the owner and the accountant) can report on them.

## Inputs to ask for

- The bank and card statements of the last day of the month, for every account.
- The trial balance or ledger export at the last day of the month.
- The sales and supplier invoice lists of the month, the expense reports, the payroll summary (totals only).
- Contracts that bill or cost every month (rent, leases, subscriptions, loans) and the last month's checklist.

## The checklist

Copy it into `close/YYYY-MM.md` and tick each line with the date and the result.

```markdown
# Books close YYYY-MM

Completeness
- [ ] 1. Every bank and card line of the month categorised or in suspense with a question (skill transaction-coding)
- [ ] 2. Every receipt matched; documents still missing listed by payee
- [ ] 3. All sales invoices and credit notes of the month in the register, numbering without gap (skill customer-invoices)
- [ ] 4. All supplier bills dated in the month in the register, including those arrived after the month end (skill supplier-bills)
- [ ] 5. Expense reports of the month checked (skill expense-reports)

Reconciliations
- [ ] 6. Each bank, card and payment platform account reconciled, difference 0 (skill bank-reconciliation)
- [ ] 7. Customer ageing total = receivables control account
- [ ] 8. Supplier ageing total = payables control account
- [ ] 9. Payroll: net pay paid = bank lines; payroll liabilities follow the payroll summary (totals from the role payroll when the space has it)
- [ ] 10. Tax accounts: output and input tax of the month tie to the registers (skill vat-worksheet)
- [ ] 11. Loan balances = the lender's statement; owner's current account explained line by line
- [ ] 12. Suspense and internal transfer accounts at 0, or each remaining line explained

Cut-off and period entries (proposals for the accountant)
- [ ] 13. Goods or services received in the month, not yet billed: accruals to propose, with the basis of each amount
- [ ] 14. Costs paid for later months (insurance, yearly subscriptions): prepayments to propose
- [ ] 15. Income billed for later months: deferred income to propose; work done not yet billed: to list
- [ ] 16. Recurring entries present: rent, depreciation, loan interest, bank fees, subscriptions
- [ ] 17. Fixed asset additions over the threshold listed with their invoices

Review
- [ ] 18. Trial balance: accounts with a wrong-sign balance, balances that moved over 20 % from last month, round amounts
- [ ] 19. Open items carried to next month, with owner and date
- [ ] 20. Month handed over: to the role finance, or to the owner and the accountant
```

On a cash basis, lines 13 to 15 are noted for information only; say so.

## Cut-off, the method

1. List the supplier bills received in the first 10 days of the next month: those for goods or services of this month
   belong to this month (accrual basis).
2. List the sales invoices issued in the first days of the next month for work done this month.
3. For a recurring cost with no bill yet, propose an accrual at the last known amount, with that basis written.
4. Cut-off proposals are a list for the accountant, never entries you post.

## The hand-over note

```markdown
# Books of YYYY-MM: ready / ready with open items / not ready

Bank: n accounts, all reconciled / n open. Suspense: n lines, 0.
Receivables 0 (ties), payables 0 (ties). Tax of the month: output 0, input 0.
Documents missing: n, 0.
Proposals for the accountant: accruals n (0), prepayments n (0), assets n (0).
Open items: <one line each, with who must act>
```

## Mistakes to avoid

- Calling the month closed while a statement of the last day is missing.
- Leaving small suspense lines for later: they pile up and become the year-end problem.
- Accruing a cost without its basis written next to it.

## Where it goes

`close/YYYY-MM.md` in the workspace, then a `books-status` document with `knowledge_write` holding the hand-over note.
The role `finance`, when the space has it, takes the month from there for its close and its management report.
