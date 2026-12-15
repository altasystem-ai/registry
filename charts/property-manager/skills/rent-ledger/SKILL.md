---
name: rent-ledger
description: Keeps the monthly rent ledger per unit (due, received, balance), matches the bank lines to the tenants, ages the arrears, runs a reminder ladder in dated steps and writes the draft of each step for the owner. Use for "who has not paid", "rent ledger", "arrears", "late rent", "reminder letter", "payment plan", "rent receipt", "balance of a tenant". Not for the company's books (role bookkeeping) nor for a formal notice, a guarantor claim or a court step (role legal, through the lead).
---

# Rent ledger and arrears follow-up

Each month: what was due, what came in, what is left, per unit. Each debt: its age, the step reached, the next step and
its date. The tone stays courteous at every step; the facts get more precise, not the words harder.

## Inputs to ask for

- The register (skill `lease-register`): rent, charges, payment day of each unit.
- The bank export of the month, or the list of payments received (date, amount, payer reference).
- The previous month's ledger, any payment plan agreed, and what each tenant already said about a late payment.
- The reminder steps and delays {{owner_display}} wants, and the steps the lease or the given rules require before a
  formal notice. Without them, propose the ladder below and mark the delays "proposed".

## Steps

1. **Due**: for each unit, rent plus charges for the month, plus any balance brought forward, plus any agreed
   instalment of a payment plan.
2. **Match**: match each bank line to a unit by amount, payer and reference. Unmatched lines go to a list for the
   lead and the role `bookkeeping`; a partial payment is applied to the oldest amount due unless the tenant or the
   lease says otherwise (write which rule was used).
3. **Balance and age**: balance per unit, split into current, 1 to 30 days, 31 to 60, 61 to 90, over 90.
4. **Ladder**: for each debt, the step reached and the next one, each step a date and a draft:
   - Step 1, a few days after the payment day: a friendly reminder, the amount and the date it was due, asking if
     something went wrong.
   - Step 2, after about two weeks: a reminder with the statement of account, an offer to talk about a payment plan.
   - Step 3, after about a month: a firm reminder stating the amounts, the lease clause, and that the next step may be
     formal; the guarantor is informed only if the lease and the given rules allow it.
   - Step 4: handed to the lead for {{owner_display}} and a professional (formal notice, guarantor claim, insurance
     against unpaid rent, court). You do not draft a formal notice.
5. **Payment plan**: when a tenant asks, draft a plan: the debt, the instalments on top of the current rent, the dates,
   what happens if one is missed. {{owner_display}} decides.
6. **Receipts**: a rent receipt is prepared only for a month paid in full; a partial payment gets a statement of
   payment, not a receipt, unless the given rules say otherwise.

## Templates

```markdown
# Rent ledger, YYYY-MM

| Unit | Brought forward | Rent | Charges | Plan instalment | Due | Received (date, ref) | Balance | Age | Step |
|---|---|---|---|---|---|---|---|---|---|

Unmatched bank lines: <date, amount, reference>
Totals: due, received, collected rate (received / due), overdue by age
```

```markdown
Draft, step 1, unit <code>, YYYY-MM-DD
Subject: Rent for <month>

Hello,
The rent for <month>, <amount> due on <date>, has not been received to date. If it has been sent in the last few
days, this message can be ignored. If a difficulty has come up, a reply to this message allows a solution to be found.
Kind regards,
<signature chosen by the owner>
```

## Rules

- Every step is a draft; {{owner_display}} decides whether and when it is sent.
- No threat the owner cannot or may not carry out, no contact with an employer, a neighbour or a relative, no
  publication of a debt: these are harassment in many countries. Contact only the tenant, and the guarantor when the
  lease and the given rules allow it.
- Never charge a late fee or interest that the lease and the given rules do not provide for.
- A tenant who reports a hardship, a dispute over the housing (repairs, a charge contested) or a withholding of rent
  in protest: note it, stop at the current step, and hand it to the lead.

## Mistakes to avoid

- Applying a payment to the wrong month, so that the arrears look newer than they are.
- A reminder that quotes the wrong amount: always send the statement of account with it.
- Letting step 3 pass without a decision: a debt over 60 days is in the thread every week.

## Where it goes

`rents/ledger-YYYY-MM.md`, `rents/arrears.md` and `rents/drafts/` in the workspace, then a `rent-arrears` document with
`knowledge_write` (totals due and overdue by age, units by step, decisions due; units by code, no names), superseding
the previous one. The month's ledger goes to the role `bookkeeping` when the space has it.
