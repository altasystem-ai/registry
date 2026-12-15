---
name: receivables
description: Builds the aged balance of customer invoices, sets each late invoice on a step of the dunning ladder with the draft reminder for that step, and keeps the dispute log. Use for "who owes us", "late payments", "chase invoices", "aged receivables", "DSO", "reminder for a customer". Not for sending anything: the reminders are drafts the owner sends.
---

# Receivables follow-up

When the role `bookkeeping` is in the space, it allocates the payments, ages the open invoices against the ledger and
drafts the reminders (its skill `customer-invoices`, document `overdue-invoices`). This skill then sets the collection
policy (the ladder below, the customers handled personally, the step at which orders go on hold), computes DSO and
concentration, and decides with the owner on disputes, payment plans and what goes to a professional; the matching
and the drafts are taken from the bookkeeper's file, not done twice. Without a `bookkeeping` role, every step below is
done here.

## Inputs to ask for

- The list of open customer invoices: number, customer, issue date, due date, amount, amount paid.
- The bank export since the last review, to mark the payments received.
- Known disputes, promises to pay, and customers to handle personally (the owner's key accounts).
- The payment terms and the late-payment rules of the country, from `finance-setup` (in some countries a late fee or
  a fixed recovery charge is set by law: ask the accountant before quoting one).

## Steps

1. **Match** payments in the bank to invoices. A payment that matches no invoice goes to a list of questions.
2. **Age** each open invoice by days past due: current, 1-30, 31-60, 61-90, over 90. Total by bucket and by
   customer.
3. **DSO** (days sales outstanding) = receivables at month end / revenue of the last 3 months x 91. Track it month to
   month.
4. **Place** each late invoice on the ladder below, unless it is disputed or the customer gave a dated promise.
5. **Draft** the reminder of its step. Factual, polite, the invoice number, the amount, the due date, how to pay.
6. **Disputes**: log them apart; a disputed invoice is not chased until the dispute is answered.
7. **Concentration**: flag any customer above 25 % of receivables.

## The dunning ladder

| Step | When | Who sends | Message |
|---|---|---|---|
| 0 | 3 days before due | the owner, by mail | a friendly note: invoice, amount, due date |
| 1 | 1 to 7 days late | by mail | reminder: probably an oversight, copy of the invoice attached |
| 2 | 15 days late | by mail, then a call | second reminder: ask for a payment date |
| 3 | 30 days late | the owner by phone, then mail | firm: the date by which payment is expected, new orders on hold if the owner decides |
| 4 | 45 to 60 days late | formal letter | formal notice, the legal late fees where the country provides them, as checked with the accountant |
| 5 | over 60-90 days | the owner decides | a collection agency, a payment plan, or a court procedure: a professional's advice first |

## Template

```markdown
# Receivables at YYYY-MM-DD (currency)

Total 0. Current 0 | 1-30 0 | 31-60 0 | 61-90 0 | 90+ 0. DSO 0 days (last month 0).

| Customer | Invoice | Due | Days late | Amount | Step | Next action |
|---|---|---|---|---|---|---|

## Drafts to send (by the owner)
### <Customer>, invoice <n>, step 2
<the message>

## Disputes
| Customer | Invoice | Since | Subject | Waiting on |

## Unmatched payments
```

## Mistakes to avoid

- Chasing a disputed invoice, or a customer who already paid: always match the bank first.
- One tone for everyone: a key account gets the owner's call before any letter.
- Threatening a fee or a procedure the law of the country does not allow.

## Where it goes

`receivables/YYYY-MM-DD.md` with the drafts, then a `receivables` document with `knowledge_write` holding the aged
totals, the DSO and the next actions, without contact details. The lead brings the drafts to {{owner_display}}.
