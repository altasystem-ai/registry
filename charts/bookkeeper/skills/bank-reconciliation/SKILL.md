---
name: bank-reconciliation
description: Reconciles a bank or card account line by line between the bank statement and the ledger export, matches one-to-one, one-to-many and many-to-one, lists the outstanding items and the differences with their likely cause, and writes the reconciliation statement. Use for "reconcile the bank", "the bank balance does not match the books", "bank rec", "unmatched lines", "what is outstanding". Not for posting the correcting entries (a list for the accountant) nor for the month's management report (role finance).
---

# The bank reconciliation

Goal: for each account and each month, a statement that proves the balance in the books and the balance at the bank
are the same money, with every difference named, dated and explained.

## Inputs to ask for

- The bank statement of the month (or the export) with the bank's opening and closing balances.
- The ledger export of the bank account for the same period: date, reference, description, debit, credit, balance.
- The last reconciliation statement, with its outstanding items.
- The coding file of the month (skill `transaction-coding`) when it exists.

## Steps

1. **Check the openings.** The bank's opening balance equals last month's closing balance on the statement; the
   ledger's opening equals last month's book balance. If either breaks, stop and find the earlier month that broke.
2. **Carry forward** last month's outstanding items: they should clear this month. One still open after 60 days is
   flagged.
3. **Match, in passes**, the strictest first. Mark each match with its pass:
   - pass 1: same amount, same date or within 3 days, same reference;
   - pass 2: same amount, date within 10 days;
   - pass 3: one bank line against several ledger lines (a customer paying three invoices at once), or several bank
     lines against one ledger line (a payment run, card settlements); the parts must sum exactly;
   - pass 4: same counterparty and a small gap (a bank fee or exchange difference deducted): match and list the gap
     as a difference to book.
   Never match two lines only because the amounts are equal when the counterparties differ.
4. **Classify what is left.**
   - On the bank, not in the books: fees, interest, direct debits, card lines, receipts not yet recorded. These are
     entries to book.
   - In the books, not on the bank: cheques issued not yet cashed, transfers ordered at month end, deposits in
     transit. These are outstanding items, normal when recent.
   - In the books twice, or with a wrong amount or sign: errors to correct.
5. **Write the statement** (template below). The adjusted bank balance must equal the adjusted book balance.
6. **Age the outstanding items**: under 30 days normal; 30 to 60 days ask; over 60 days, or a cheque older than the
   validity period the country gives, flag for the accountant.
7. **Name the cause** of each difference: fee not booked, duplicate, transposed digits (a difference divisible by 9
   often is), wrong account, wrong period, exchange rate, unrecorded receipt.

## Template

```markdown
# Bank reconciliation, <account ending 1234>, YYYY-MM (currency)

| | Amount |
|---|---|
| Balance per bank statement at month end | 0 |
| + deposits in transit (list A) | 0 |
| - payments issued not yet on the bank (list B) | 0 |
| = Adjusted bank balance | 0 |
| Balance per ledger at month end | 0 |
| + receipts on the bank not yet booked (list C) | 0 |
| - payments and fees on the bank not yet booked (list D) | 0 |
| +/- errors to correct (list E) | 0 |
| = Adjusted book balance | 0 |
| Difference (must be 0) | 0 |

Matched: n lines (pass 1 n, pass 2 n, pass 3 n, pass 4 n). Open items: n.

## A. Deposits in transit
## B. Payments not yet on the bank (date, payee, amount, days open)
## C, D. Entries to book (date, description, amount, proposed account and tax code)
## E. Errors (what, amount, proposed correction)
## Open items older than 60 days
## Questions
```

## Rules

- A difference that remains is written as an open item with its amount and its question. Never close it with an
  unexplained adjustment.
- Reconcile every account the company has, including card accounts, payment platforms and savings accounts: a
  balance nobody reconciles is where errors stay.
- Name the account by its name and the last four characters only.
- Reconcile monthly at least; weekly when the account has many lines.

## Mistakes to avoid

- Reconciling against the running balance of the export instead of the statement's closing balance.
- Matching a cheque to the wrong payment of the same amount: check the number.
- Treating a payment platform's net payout as revenue: the gross sales, the fees and the refunds are separate lines.

## Where it goes

`bank/YYYY-MM-<account>.md` in the workspace, then a `bank-reconciliation` document with `knowledge_write` per month:
each account, reconciled yes or no, the difference, the open items over 60 days. The entries to book are a list for
the owner or the accountant, never posted by you. The role `finance` uses the reconciled balance for its close.
