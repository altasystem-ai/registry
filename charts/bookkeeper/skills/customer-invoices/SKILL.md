---
name: customer-invoices
description: Keeps the customer invoice register (numbering without gaps, credit notes, mandatory mentions to check), allocates the payments received to invoices (full, partial, grouped, overpaid, unidentified), ages the open invoices, writes the statement of account of a customer and drafts the reminder of each step. Use for "who has not paid", "chase this invoice", "aged receivables", "allocate this payment", "statement for a customer", "credit note", "reminder letter". Not for sending anything (the owner sends) nor for the collection policy, DSO and risk analysis (role finance).
---

# Customer invoices, ageing and reminders

Goal: the sales ledger says, for each customer, what was invoiced, what was paid and what is due, matching the bank;
every late invoice has its next step and its draft ready for the owner.

## Inputs to ask for

- The list of invoices and credit notes issued: number, date, customer, amount before tax, tax, total, due date.
- The bank export since the last follow-up (or the coding file).
- Known disputes, promises to pay with their date, and the customers the owner handles personally.
- The payment terms (from `books-setup`) and the company's collection steps if the role `finance` or the owner set
  them; otherwise the default ladder below.

## Steps

1. **Check the register.**
   - Numbering: a continuous sequence with no gap and no duplicate (in many countries a legal duty). A gap is
     explained (a cancelled draft) or flagged.
   - An issued invoice is never deleted or changed: it is corrected by a credit note that names it.
   - Arithmetic: before tax + tax = total; tax = base x rate.
   - Mentions: check the mentions the country requires (to confirm with the accountant for the country), typically
     the seller's and buyer's identity and tax numbers, the date, the number, the description, quantity and unit
     price, the tax rate and amount by rate, the due date and the late-payment terms. List the invoices that lack one.
2. **Allocate payments.** For each receipt in the bank: match by invoice number in the reference, then by exact
   amount and customer, then by sum of several invoices of the same customer. Then:
   - partial payment: allocate to the oldest invoice the customer named, or the oldest invoice; leave the rest open;
   - overpayment or double payment: a credit on the customer's account, to refund or to offset, owner decides;
   - short payment by a small amount (bank fee, rounding, early-payment discount taken): list it, owner decides to
     write it off or chase it;
   - unidentified receipt: to the suspense list with the payer's name as shown.
3. **Age** each open invoice by days past the due date: not due, 1-30, 31-60, 61-90, over 90. Total per bucket and per
   customer. The total of the ageing equals the balance of the receivables account in the ledger; when it does not,
   list the difference.
4. **Place** each late invoice on its step (below), unless it is disputed or carries a dated promise to pay.
5. **Draft** the reminder of the step: factual and polite, the invoice number, date, amount, due date, days late, how
   to pay (the company's payment details as the owner's template gives them), and a contact person.
6. **Statement of account** for any customer with more than one open item or a credit: every invoice, credit note and
   payment of the period, with the running balance.
7. **Disputes**: logged apart and not chased until answered; the owner or the role `finance` decides a credit note.

## The default ladder (when no collection policy is set)

| Step | When | Draft |
|---|---|---|
| 0 | 3 to 5 days before due, for large invoices | a short courtesy note: invoice, amount, due date |
| 1 | 1 to 7 days late | first reminder: probably an oversight, copy of the invoice |
| 2 | about 15 days late | second reminder: ask for the payment date, the statement of account attached |
| 3 | about 30 days late | firm reminder, signed by the owner: the date by which payment is expected; the owner may call first |
| 4 | 45 to 60 days late | handed to the owner and the role `finance`: formal notice, late fees or a payment plan are their decision, with the accountant or a lawyer for what the country allows |

Late fees, interest or a fixed recovery charge are only quoted when the setup or the accountant confirms the rule of
the country and the invoice's own terms.

## Template

```markdown
# Customer invoices at YYYY-MM-DD (currency)

Open 0. Not due 0 | 1-30 0 | 31-60 0 | 61-90 0 | 90+ 0. Ties to the ledger: yes / difference 0.
Payments allocated since last follow-up: n, 0. Unidentified: n, 0.

| Customer | Invoice | Issued | Due | Days late | Open amount | Step | Next action |
|---|---|---|---|---|---|---|---|

## Register checks
Gaps in numbering, invoices with a missing mention, arithmetic errors.

## Reminder drafts (the owner sends)
### <Customer>, invoice <n>, step 2
<the message>

## Statements of account
## Credits and overpayments (owner decides: refund or offset)
## Disputes
| Customer | Invoice | Since | Subject | Waiting on |
## Unidentified receipts
```

## Mistakes to avoid

- Chasing a customer who already paid: allocate the bank first, always.
- Chasing a disputed invoice.
- A reminder that threatens a fee or a procedure the owner has not decided.
- Netting a credit note against an unrelated invoice without the owner's yes.

## Where it goes

`sales/ledger.md` (the register, updated) and `sales/YYYY-MM-DD.md` (the follow-up and the drafts), then an
`overdue-invoices` document with `knowledge_write`: totals by bucket, the number of reminders ready, the disputes, with
customer names but no contact details. The lead brings the drafts to {{owner_display}}. The role `finance` uses the
ageing for its cash forecast and its receivables review.
