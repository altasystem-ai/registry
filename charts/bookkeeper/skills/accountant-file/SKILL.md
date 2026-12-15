---
name: accountant-file
description: Assembles the file the company's accountant needs for a period end or the year end, from the books kept in the workspace (trial balance, reconciliations, sales and supplier ageing, fixed asset additions, loans, cut-off proposals, tax worksheets, the index of supporting documents with what is missing) and answers the accountant's list of requested items line by line. Use for "prepare the file for the accountant", "year-end", "the accountant's request list", "missing receipts for the accountant", "lead schedules". Not for the deadline calendar (role finance or the owner), not for booking the year-end entries, and not for tax advice.
---

# The file for the accountant

Goal: the accountant receives the period's books in order, each balance with its proof, each gap and question already
written, so that the year end costs fewer hours and fewer round trips.

## Inputs to ask for

- The period, and the accountant's own request list if they sent one ("prepared by client" list): it is the
  structure of the file, item by item.
- The trial balance at the period end, and the closing files of each month (skill `month-end-books`).
- Statements from third parties at the period end: banks, lenders, payment platforms, leasing companies.
- The stock count at the period end, if the company holds stock, with its method.

## Steps

1. **Answer the request list first**, in the accountant's own order and words: each item `provided` (with the file
   name), `partial` (what is missing), or `not applicable` (why).
2. **One schedule per balance sheet line** (a lead schedule): the balance in the trial balance, the detail that proves
   it, the difference if any.
   - Bank and cash: each account, balance per statement, reconciliation of the last month.
   - Customers: the ageing at the period end, tied; invoices over 90 days with their history, for the accountant's
     judgement on doubtful debts.
   - Suppliers: the ageing, tied; bills received after the period end for goods or services before it.
   - Fixed assets: additions of the period with invoices; disposals with the sale price; items scrapped.
   - Prepayments, accruals, deferred income: the proposals of the last month with their basis.
   - Loans and leases: the lender's statement of capital remaining, interest of the period.
   - Tax accounts: the worksheets of each period and the payments made (skill `vat-worksheet`).
   - Payroll liabilities: totals only, from the payroll summaries.
   - Owner's current account: every movement of the year explained.
   - Equity: changes of the period (new capital, dividends decided) with the decision document.
3. **Documents index.** For each line of the year over the materiality amount the accountant gave (or every line when
   none was given), the document is present or missing. Missing documents are grouped by payee, with dates and
   amounts, for the owner to find; the accountant decides what to do with those still missing.
4. **Questions.** Every item you were unsure of, one line each, with the amount and the document: a cost that may be an
   asset, a private expense, a grant, a new kind of revenue, a customer who will not pay, an entry of an earlier
   year.
5. **Check before handing over**: each schedule ties to the trial balance; the totals of the index match the bank.

## Template

```markdown
# File for <accountant's firm>, period ending YYYY-MM-DD

State: n items provided, n partial, n not applicable. Documents missing: n lines, 0.

## Request list
| # | Item asked | Status | File | Note |

## Lead schedules
| Line of the trial balance | Balance | Proof (file) | Difference | Note |

## Documents missing, by payee
## Questions for the accountant
1. ...
## Files in this folder
```

## Rules

- You assemble; the accountant books the year-end entries, judges doubtful debts and depreciation, decides tax
  treatment and signs the accounts. Write "to confirm with the accountant" beside any treatment.
- Payroll appears as totals only in the index; personal files stay where the owner put them.
- Bank accounts are named by their name and last four characters only.
- When the role `finance` keeps the deadline calendar, take the date from it; otherwise ask the lead for the date the
  accountant gave.

## Mistakes to avoid

- Sending the accountant raw exports with no index: the hours go into sorting.
- A schedule that does not tie, handed over without its difference written.
- Answering the request list in a different order than the accountant's.

## Where it goes

`accountant/YYYY-period/` in the workspace, with `index.md` first. Nothing is sent by you: {{owner_display}} shares the
folder with the accountant. The `books-status` document gets one line: file ready, or ready with n open items.
