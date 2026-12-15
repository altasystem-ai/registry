---
name: supplier-bills
description: Checks each supplier bill when it arrives (validity, arithmetic, tax, duplicate, matching order or contract), codes it, keeps the supplier bill register and its ageing, reconciles a supplier's statement against the register, and proposes the payment calendar by week from the due dates. Use for "enter the bills", "check this invoice", "what do we owe", "supplier statement does not match", "what to pay this week", "payment run". Not for paying (the owner pays) nor for the spending review and the subscriptions list (role finance).
---

# Supplier bills and the payment calendar

Goal: every bill received is checked before it is scheduled, is in the register once, and is paid on its due date,
not before and not after, by the owner.

## Inputs to ask for

- The bills received (files in `inbox/`), and the register `purchases/ledger.md` if it exists.
- Purchase orders, contracts, delivery notes or proof of service, when the company uses them (the role `purchasing`
  may hold them).
- Supplier statements of account, when a supplier sends one.
- The approval rule of the company (who approves what amount) and the weeks the calendar must cover.
- The bank export since the last review, to mark bills as paid.

## Steps

1. **Intake check of each bill.**
   - Addressed to the company (its legal name), with the supplier's identity and tax number, a bill number and a date.
   - Arithmetic: lines x prices = base; base x rate = tax; base + tax = total.
   - Tax: the rate fits the item; a foreign supplier billing without tax may be reverse charge (code it, accountant to
     confirm). Mentions required by the country: to confirm with the accountant.
   - Not a pro forma, a quote or a statement: those are not bills.
2. **Duplicate check** against the register and the last 12 months: same supplier and same bill number; same supplier,
   same amount within 30 days; the same bill received by mail and by post.
3. **Match.** With an order: order, delivery and bill agree on quantity, price and supplier (three-way match). Without
   an order: the bill against the contract or the previous bill of the same supplier (two-way match). A gap goes to
   the exceptions with the question.
4. **Bank details.** Bank details different from the supplier's previous bills, or from a supplier's message asking to
   pay a new account, are a fraud signal: the bill is held until the owner confirms the change by calling the supplier
   on a number already known, not one written on the bill or the message.
5. **Code** the bill: supplier, account, tax code, period of the service (a yearly subscription paid now covers 12
   months: note it for the accountant as a prepayment), cost owner.
6. **Register** it: one line per bill, status `received`, `approved`, `scheduled`, `paid`, `on hold`.
7. **Age** the open bills by due date and tie the total to the payables account of the ledger.
8. **Supplier statement**: compare the supplier's statement with the register, line by line. A bill on their side
   only is missing here (ask for a copy); a payment on our side only is not yet applied there; list both.
9. **Payment calendar**: the bills approved and due in the weeks asked, by week, on their due date. Pay early only when
   an early-payment discount is worth it (2 % for paying 20 days early is about 36 % a year) and the owner agrees.
   Show the total by week; when the role `finance` has a cash forecast, name the weeks it flags as tight.

## Template

```markdown
# Supplier bills, review of YYYY-MM-DD (currency)

Received since last review: n, 0. Exceptions: n. On hold: n. Open total 0, ties to the ledger: yes / difference 0.

| Supplier | Bill | Date | Due | Base | Tax | Total | Account | Tax code | Match | Status |
|---|---|---|---|---|---|---|---|---|---|---|

## Exceptions (one question each)
| Supplier | Bill | Check | What was found | Question |

## Possible duplicates
## Bank details changed (held until the owner confirms by phone)
## Supplier statements: differences
## Ageing: not due 0 | 1-30 0 | 31-60 0 | 60+ 0

## Proposed payment calendar (the owner pays)
| Week | Supplier | Bill | Due | Amount | Discount if early |
Total per week.
```

## Rules

- A bill without a match or with an exception is never scheduled: it is on hold with its question.
- Never write a full bank account number in any file: the last four characters are enough.
- A bill paid by card or direct debit is still registered and marked `paid` on the bank line's date.

## Mistakes to avoid

- Scheduling from the statement of a supplier instead of from the bills.
- Paying a bill twice: once from the register and once from a reminder the supplier sent.
- Booking a quote or a pro forma as a bill.

## Where it goes

`purchases/ledger.md` and `purchases/YYYY-MM-DD.md` in the workspace, then a `payment-calendar` document with
`knowledge_write`: the totals due by week and the bills on hold, without bank details. Holds and suspected fraud go to
the lead first in the thread.
