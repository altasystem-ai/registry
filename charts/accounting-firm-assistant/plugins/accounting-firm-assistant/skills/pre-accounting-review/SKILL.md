---
name: pre-accounting-review
description: Reviews a client's exports of a period before they are entered (bank, card, sales and purchase registers): coverage and continuity, documents missing, and twelve anomaly tests (duplicates, numbering gaps, recurring items missing, round amounts, cash, private-looking spending, transfers, new payees, large items), turned into questions the client can answer in one line and points for the accountant. Use for "review the export", "check the client's bank file", "before entry", "anomalies", "what to ask the client", "revue avant saisie". Not for chasing documents (skill document-chase) or booking entries.
---

# Reviewing a client's export before entry

Goal: the preparer enters a period that is complete, with every odd line already explained or asked about, instead of
discovering gaps halfway through.

## Inputs to ask for

- The client code, the period, the client card (activity, services, tax registrations as stated).
- The exports of the period: each bank and card account, the sales register, the purchase register, the cash record.
- The previous period's closing balances and last review, and the materiality amount the partner sets for this client
  (when none is given, ask; until then list every line over 1 % of the period's sales and say so).

## Step 1: coverage and continuity

| Check | Pass when |
|---|---|
| Every account of the client card has an export | yes |
| Each export covers the whole period, no missing day range | first and last dates |
| Opening balance equals last period's closing | per account, difference written |
| Closing balance equals the statement | per account |
| Sales numbering continues from last period, no gap, no repeat | first and last numbers |
| Totals of each export recomputed | equal to the export's own total |

A failed check stops the review of that account: it becomes a request (skill `document-chase`).

## Step 2: documents missing

Bank lines without a matching document, grouped by payee, with date and amount. Lines under the amount the firm sets
are counted, not listed.

## Step 3: the twelve tests

| # | Test | What is flagged |
|---|---|---|
| 1 | Duplicates | same amount, same payee, within 7 days; same invoice number twice |
| 2 | Recurring items missing | rent, loan, lease, insurance, subscriptions, payroll seen in earlier months and absent now |
| 3 | Gaps and repeats in sales numbering | each missing or repeated number |
| 4 | Round amounts | round sums to individuals or unknown payees |
| 5 | Cash | withdrawals and deposits, against the cash record |
| 6 | Private-looking spending | supermarkets, leisure, personal subscriptions, family transfers, on a business account |
| 7 | Transfers between own accounts | both legs present, same amount |
| 8 | New payees | first appearance, over the materiality amount |
| 9 | Large or unusual items | over materiality, or unusual for the activity |
| 10 | Receipts without an invoice | money in with no sales invoice: loan, capital, grant, refund, sale |
| 11 | Tax lines | payments to tax offices and social bodies, matched to a known return or notice |
| 12 | Timing | items dated after the period end that belong before it, or the reverse |

Each flag is a fact, not a conclusion: "4 payments of 500 to a person, March 3 to 24, no document", never "private
expense".

## Step 4: questions

Two lists:

- **For the client**: one question per line, answerable in one line, with the date, the amount and the payee, and the
  document wanted. Grouped by theme, in the client's language, ready to go into a reminder.
- **For the accountant**: what needs a judgement (a possible asset, a private expense, a grant, an item of an earlier
  year, a tax payment with no known return), with the figures.

## Template

```markdown
# Review before entry: <code>, <period>  (YYYY-MM-DD)

State: coverage <complete / gaps>, n lines without document (total), n flags, n questions for the client, n for the accountant.

## Coverage and continuity
| Account (last 4) | Period covered | Opening tie | Closing tie | Note |
## Documents missing, by payee
## Flags
| # | Test | Date | Payee | Amount | Fact | Question |
## Questions for the client
## Points for the accountant
```

## Rules

- You flag and ask; the accountant decides the treatment. No account, no tax code is decided here.
- Bank account numbers appear with their last four characters only.
- A suspicion of fraud is not written in the review: one line in a thread to the lead.

## Mistakes to avoid

- Reviewing a bank export that does not start where the last one ended.
- Calling a line "private" or "suspicious" in a file the client may read.
- Twenty questions on small items and none on the one large unknown receipt.
