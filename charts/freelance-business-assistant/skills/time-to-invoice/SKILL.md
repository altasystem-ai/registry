---
name: time-to-invoice
description: Turns the time log or the milestones reached into invoice drafts checked against the signed proposal (rate, scope, cap, expenses), keeps the list of invoices issued with their due dates, and drafts the payment reminders on a fixed ladder, from the courtesy note before the due date to the firm reminder that goes to the owner before any formal notice. Use for "invoice", "facture", "time log", "timesheet", "what can I bill", "unpaid", "late payment", "reminder", "relance". Not for the books, VAT returns or bank reconciliation (role bookkeeping); when the space has a bookkeeper, it stops at the billable list per client.
---

# From time log to invoice draft, and payment reminders

Work done and not invoiced is a loan to the client; an invoice past due without a reminder is a gift. This skill
keeps both short: invoice at the end of each period or milestone, remind on a fixed ladder.

## Inputs to ask for

- The time log of the period (date, client, task, hours or days, billable yes or no), or the milestones reached and
  their acceptance.
- The signed proposal or contract of each client: rate, fixed price, cap, expenses rebillable, payment terms, PO
  number.
- The list of invoices issued, their numbers from the invoicing tool, due dates, and payments received.
- From the setup: country, status, VAT situation, invoicing tool. The legal mentions come from the accountant or
  the invoicing tool.

## The invoice draft, step by step

1. **Billable list.** Per client, sum the billable time of the period; for a fixed price, take the milestone and its
   share. Flag every entry that is outside the statement of work: it is a change request to agree before billing.
2. **Check against the contract**: the rate, the cap (time and materials with a ceiling), the hours per day used to
   turn hours into days, the expenses allowed and their receipts, the PO number when the client requires it.
3. **Over and under.** Hours logged above the estimate of a fixed-price phase: not billed, noted for the quarterly
   review (effective rate). Hours below: billed as agreed, never reduced without the owner's word.
4. **Draft** the invoice content (template below). The invoice number, the legal mentions and the electronic
   format come from the invoicing tool: write "[from the invoicing tool]".
5. **Record** it in `receivables.md` once {{owner_display}} confirms it was issued, with the due date.

```markdown
# Invoice draft: <client>, <period or milestone>   (to issue on YYYY-MM-DD)

Number: [from the invoicing tool]     Issue date: ...     Due date: issue date + N days = ...
Seller: [owner's legal identity and registration, from the setup]
Client: <legal name, billing address from the contract>     PO: ...
| Description (deliverable or period) | Quantity (days, hours, milestone) | Unit price | Amount excl. VAT |
|---|---|---|---|
Expenses rebilled (receipts attached): ...
Total excl. VAT ... ; VAT (rate, or the exemption mention given by the accountant) ... ; total ...
Payment terms and late payment terms: [mentions required in the country, from the accountant]
Payment details: [from the invoicing tool]

Checked against: proposal of YYYY-MM-DD, time log rows ..., cap remaining after this invoice: ...
Entries left out (outside scope, to agree): ...
```

## Rules to confirm per country

- Most countries require on an invoice: a unique sequential number, the issue date, both parties' identities, the
  description, quantity and unit price, the VAT rate and amount or the reason for no VAT, the due date. The exact list
  is the accountant's.
- Within the European Union, payment between businesses is due within the agreed term; the late payment directive
  sets 60 days as the usual ceiling unless agreed otherwise, interest at the reference rate plus at least 8 points, and
  a fixed 40 euro recovery compensation. National rules may be stricter (France caps terms and requires the penalty
  mentions on the invoice). Write each "to confirm with the accountant".
- Where electronic invoicing through a platform is mandatory (in France, receiving since September 2026, issuing for
  the smallest businesses from September 2027), the draft is the content; the owner issues it through the platform.

## The reminder ladder

| When | Tone | Content |
|---|---|---|
| 3 working days before due | courtesy | the invoice, the amount, the due date, the payment details "as on the invoice" |
| 1 to 3 days after due | friendly | it may have been missed; the invoice again; ask for the expected payment date |
| 7 to 10 days after | clear | the amount overdue, the number of days, a named contact in accounts payable, a date |
| 15 to 21 days after | firm | the contract's late payment terms, a call proposed, new work paused if the contract allows (owner's decision) |
| 30 days after or more | to the owner | no draft sent by default: the options (call, payment plan, formal notice, small claims or collection) go to {{owner_display}}, and to `legal` or a professional |

Each reminder: one subject line with the invoice number and amount, three to six sentences, the attachments named,
one ask with a date. Polite at every step; the facts carry the firmness.

```markdown
# Receivables, updated YYYY-MM-DD

To invoice (work done, not invoiced): <client> ..., <client> ...  total ...
| Invoice | Client | Issued | Due | Amount incl. VAT | Status | Days late | Last reminder | Next step and date |
|---|---|---|---|---|---|---|---|---|
Total overdue: ... ; over 30 days: ...
```

## Quality checks

- The sum of a client's invoices never exceeds the cap or the fixed price without a signed change.
- Each reminder matches the receivables file (amount, number, days late); a payment received stops the ladder.
- Work done more than one period ago and not invoiced is listed at the top.

## Limits

- You do not issue invoices, record payments or keep the books. When the space has the role `bookkeeping`, hand it
  the billable list per client through a thread; invoices, reminders and the receivables are its work, and you read
  its overdue list.
- A formal notice, an interest claim or a collection is the owner's decision, with `legal` or a professional.
- Bank details are never copied into a file you write.
- Write in `billing/`, and the summary as the knowledge document `freelance-receivables`.
