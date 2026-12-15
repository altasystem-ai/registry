---
name: month-close
description: Runs the monthly close checklist from the bank and accounting exports (bank reconciliation, aged receivables and payables, accruals and prepayments, recurring entries, review of the trial balance) and writes the short management report. Use for "close the month", "month-end", "reconcile the bank", "monthly report", "where do we stand this month". Not for filing anything or posting entries in the books: the accountant does that.
---

# The monthly close

Goal: a month closed within 10 working days, with every difference explained or listed, and a one-page report.

When the role `bookkeeping` is in the space, the books' side of the close is its work (its skill `month-end-books`):
lines 1 to 4 and 8 of the checklist below are taken from its hand-over note (`books-status`) and its reconciliation
files, not done again here; a line it left open stays open in the report. This skill then adds the review, the
management report and the questions. Without a `bookkeeping` role, every line is done here.

## Inputs to ask for

- The bank export of the month for each account, and the bank's closing balance on the statement.
- The accounting export: trial balance or general ledger at the last day of the month.
- The list of customer invoices issued and supplier invoices received in the month.
- Payroll total of the month and the list of recurring contracts (rent, subscriptions, loans).

## The checklist

Copy it into `close/YYYY-MM/checklist.md` and tick each line with the date and the result.

```markdown
# Close YYYY-MM

- [ ] 1. Bank reconciliation, each account: statement balance = book balance + outstanding items. Difference: 0
- [ ] 2. Unmatched bank lines listed (no invoice, no receipt), with the question for each
- [ ] 3. Receivables aged (0-30, 31-60, 61-90, 90+) and tied to the ledger
- [ ] 4. Payables aged and tied to the ledger
- [ ] 5. Accruals: costs of the month not yet invoiced (with the basis of the estimate)
- [ ] 6. Prepayments and deferred revenue: amounts paid or billed for later months
- [ ] 7. Recurring entries present: rent, payroll, depreciation, loan interest, subscriptions
- [ ] 8. Sales tax / VAT collected and paid for the month, tied to the invoice lists
- [ ] 9. Trial balance review: accounts with a wrong-sign balance, suspense accounts not at zero, moves over 20 % vs last month
- [ ] 10. Management report written
- [ ] 11. Questions for the accountant listed
```

On a cash basis, steps 5 and 6 are noted for information only; say so in the report.

## Bank reconciliation, the method

1. Start from the bank's closing balance on the statement.
2. Subtract the payments recorded in the books but not yet on the bank (cheques, transfers in transit); add the
   deposits in transit.
3. Compare with the book balance. A difference that remains is listed line by line: amount, date, likely cause
   (bank fee not booked, duplicate, wrong amount, wrong account).
4. Never balance with a plug: an unexplained difference stays open and goes to the questions.

## The management report (one page)

```markdown
# YYYY-MM in one page

Revenue 0 (budget 0, last month 0). Gross margin 0 %. Operating result 0.
Cash at month end 0; lowest forecast week 0 in Wnn.
Receivables 0, of which over 60 days 0. Payables 0.

Three things to know: ...
Three decisions or questions for the owner: ...
Open items of the close: ...
```

## Mistakes to avoid

- Closing before the bank statement of the last day is in.
- Booking an estimate without the basis written next to it.
- Letting small differences pile up: under the materiality threshold they are still listed, once.

## Where it goes

The folder `close/YYYY-MM/` (checklist, reconciliation, accruals, report), then a `close-report` document with
`knowledge_write` holding the one-page report. Entries to post are a list for the accountant, never posted by you.
