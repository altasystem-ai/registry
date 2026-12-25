---
name: transaction-coding
description: Categorises the lines of a bank or card export against the company's chart of accounts and its rules table, gives each line a tax code and a supporting document, splits mixed lines, separates transfers between own accounts and the owner's personal items, and keeps the suspense list with one question per line. Use for "categorise the bank", "code the transactions", "what is this payment", "missing receipts", "bank feed", "sort the expenses of the month". Not for posting entries in the accounting tool (the owner or the accountant does) nor for the reconciliation itself (skill bank-reconciliation).
---

# Categorising bank transactions

Goal: every line of the period has an account, a tax code and a document, or sits in the suspense list with a
precise question. The coding file is what the owner, or the accountant, keys or imports into the accounting tool.

## Inputs to ask for

- The bank export of the period for each account and each company card: date, description, amount, balance. The
  statement's opening and closing balances.
- The chart of accounts in use (from `books-setup`: a national standard chart, or the tool's default list). Use its
  numbers and names exactly; never create an account.
- The rules table `rules.md` if it exists; otherwise build it with the owner from this first month.
- The receipts and invoices of the period (PDF or photo names), the sales and supplier invoice lists.
- The tax registration and the usual rates from `books-setup`.

## Steps

1. **Load and check the export.** Count the lines, sum receipts and payments, and check: opening + receipts -
   payments = closing balance of the statement. If it does not tie, stop: a line is missing or doubled in the
   export. Ask for a new export before going on.
2. **Remove noise.** Mark pending or cancelled card authorisations that are not on the statement. Never delete a line;
   mark it.
3. **Transfers between own accounts.** A payment out of one account matched by the same amount into another company
   account within 3 working days is a transfer: one account `internal transfer`, no tax code, both lines linked.
   The monthly card settlement on the main account is the same case when the card lines are coded one by one.
4. **Apply the rules table**, most specific pattern first. Each rule: pattern on the payee or description, account,
   tax code, document needed yes or no. A line matched by a rule gets confidence `rule`.
5. **Match documents.** For each remaining line, look for the invoice or receipt: same amount (or same amount in the
   original currency), date within 10 days, same counterparty. A matched customer receipt or supplier payment goes to
   the receivable or payable account of that invoice, not to revenue or expense: the invoice already carries them
   (accrual basis). On a cash basis, use the revenue or expense account of the invoice. Confidence `document`.
6. **Split** a line that covers several things (a supplier invoice with goods and shipping, a card line with food and
   lodging, a loan payment with capital and interest, a payment net of a fee): one row per part, parts summing to the
   line, each with its own account and tax code.
7. **Propose** an account for lines with no rule and no document, from the payee and the amount, with confidence
   `proposed` and a one-line reason. These go to the owner for a yes or no.
8. **Suspense.** A line you cannot place goes to the suspense list with its question. Never code it to a general
   "miscellaneous" account.
9. **Personal items.** A private purchase on the company account or card goes to the owner's current account
   (or the drawings account the chart uses), never to an expense. Say so plainly, without judgement.
10. **New rules.** For each payee seen twice or more without a rule, propose one. The owner approves; you add it to
    `rules.md` with the date of the approval.
11. **Tie out** again: the sum of the coded rows equals the sum of the export, per account.

## Tax codes

Use the codes the setup or the accountant gave (for example: standard rate, reduced rate, zero rated, exempt, out of
scope, reverse charge, import). Typical traps, each to confirm with the accountant for the country:

- Bank fees, interest, insurance, salaries, taxes and fines are usually out of scope or exempt: no recoverable tax.
- A purchase from a supplier in another country is often under reverse charge: the invoice shows no tax, the
  company accounts for it.
- A receipt that is not a proper tax invoice (a card slip, a simple till ticket) often does not allow recovery of
  the tax: code the tax as not recoverable until the accountant says otherwise.
- Some costs have tax that is never recoverable in some countries (meals for guests, passenger cars, fuel in part).

## Capital or expense

A purchase over the capitalisation threshold the accountant gave (for example equipment, a computer, furniture) is
coded to the fixed asset account, not to an expense, and listed for the asset register (skill `accountant-file`).
With no threshold in the setup, list every single purchase over 500 in the company's currency as "asset or expense?"
for the accountant.

## Template

```markdown
# Coding <account>, YYYY-MM (currency)

Export: n lines, receipts 0, payments 0. Opening 0 + receipts - payments = closing 0 (statement 0): ties / differs by 0.
Coded: n lines (rule n, document n, proposed n). Suspense: n lines, 0. Documents missing: n lines, 0.

| Date | Description | Amount | Account | Tax code | Tax | Document | Confidence | Note |
|---|---|---|---|---|---|---|---|---|

## Proposed codes (owner to confirm)
| Date | Payee | Amount | Proposed account | Why |

## Suspense (one question each)
| Date | Description | Amount | Question |

## Documents missing
Grouped by payee, with dates and amounts, for the owner to find.

## New rules proposed
| Pattern | Account | Tax code | Document needed | Seen n times |
```

## Quality checks before handing over

- The coded total equals the export total, per account, to the cent.
- No line without an account unless it is in suspense; no suspense line without a question.
- Every split sums to its line.
- Every transfer has its matching line on the other account.
- No customer receipt coded as revenue twice (once from the invoice, once from the bank).

## Mistakes to avoid

- Coding a customer payment as new revenue when the invoice is already in the books.
- Treating the gross card settlement as one expense when the card lines are coded too.
- Copying the payee's full bank details from the description into the file: keep the name and the last four
  characters.
- Coding a loan repayment fully to expense: only the interest is an expense.

## Where it goes

`coding/YYYY-MM-<account>.md` and `rules.md` in the workspace, then a `books-status` document with
`knowledge_write`: lines coded, in suspense, documents missing, and the date the books are current to.
