---
name: payment-follow-up
description: Follows each job's money from the signed quote to the last payment - deposit, stage payments, final invoice draft with the variations, retention when the contract has one - keeps the list of what is due by age, and drafts reminders in steps, firmer at each step, with the terms and penalties the firm and its accountant gave. Use for "who owes us", "chase the deposit", "relance", "final invoice", "stage payment", "invoice the Martin job", "unpaid invoice". Not for booking payments or reconciling the bank (role bookkeeping) nor for a dispute (a professional, through the lead).
---

# Deposits, invoices and reminders

A small firm finances its customers when it starts without a deposit and invoices late. The job's money is followed
from the signature to the last payment.

## Inputs to ask for

- The signed quotes and variations, the deposit and payment terms (block `trade-setup`).
- The invoices issued and the payments received, with dates: from the role `bookkeeping` when the space has it, or
  the lead's list or an export of the invoicing tool.
- The mandatory mentions checklist (skill `mandatory-mentions`) and the late payment terms the accountant gave.

## The money of a job

| Step | When | Amount from |
|---|---|---|
| Deposit | at signature, before ordering or scheduling | the terms (a percentage of the quote) |
| Stage payments | at stages named in the quote | the quote |
| Variations | billed with the next stage or the final invoice | each signed variation |
| Final invoice | at handover | quote + variations - deposit - stage payments |
| Retention | when the contract provides it, released at its date | the contract |

## Steps

1. **Ledger.** One line per amount due: job, type, amount, issue date, due date, received, days late, last reminder.
2. **Final invoice draft.** From the accepted quote and the signed variations, deducting what was paid; each line as
   in the quote; checked against the mentions checklist. Unsigned extra work is listed apart for the owner to decide.
3. **Ageing.** Not due, 1-15 days late, 16-30, 31-60, over 60. The total per band at the top.
4. **Reminder steps**, adjusted to the firm's terms:
   - **Before the due date** (a few days): a friendly note with the invoice attached and the payment details as the
     invoice gives them.
   - **Day 1 to 7 late**: a short reminder, assuming an oversight.
   - **Around 15 days late**: a firmer reminder, with the invoice, the amount and a date to pay by.
   - **Around 30 days late**: the last reminder before formal steps, naming the late payment terms written on the
     invoice, only as the accountant gave them.
   - **After that**: a note to the lead for a formal notice or a professional. No threat in a draft that the firm has
     not decided.
5. **Before starting a stage**: when the deposit or the previous stage is unpaid, raise it to the lead before the
   date, with the options (call, hold, start anyway).

## Template

```markdown
# Payments due: YYYY-MM-DD
Total due <amount>; overdue <amount>: 1-15 d <..>, 16-30 d <..>, 31-60 d <..>, over 60 d <..>
| Job | Type | Amount | Due | Days late | Last reminder | Next step and date |
## Before a start date: deposits not received
## Unsigned extra work to decide
## Reminder drafts ready (file names)
```

```markdown
Subject: Invoice <number>, <job>, due <date>
<Greeting>. The invoice <number> of <date> for <work>, <amount>, was due on <date>.
<One sentence by step>. The invoice is attached again; payment details are on it.
<Sign-off with the firm's name>
```

## Quality checks

- Every amount ties to a quote, a variation or an invoice; the final invoice equals the quote plus variations minus
  what was paid.
- Penalties, fees and interest appear only when the checklist and the invoice state them.
- A payment reported by the customer but not seen is checked with `bookkeeping` before the next reminder.

## Mistakes to avoid

- A reminder to a customer who already paid: always check the payments first.
- A threatening tone at the first reminder, or a formal tone at the fifth.
- Bank details typed into a reminder: they are on the invoice, from the firm's own tool.

## Where it goes

`payments/ledger.md` and `payments/reminders/`; the knowledge document `payments-due`. The owner sends every invoice
and reminder; the role `bookkeeping` records them.
