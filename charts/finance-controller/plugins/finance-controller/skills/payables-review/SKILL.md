---
name: payables-review
description: Reviews supplier invoices and spending from the exports: three-way match, duplicate and unusual payment checks, the subscriptions list, and the payment calendar of the coming weeks. Use for "check our expenses", "duplicate payment", "what do we pay for", "subscriptions", "payment run", "which suppliers to pay this week". Not for paying anyone: the payment calendar is a proposal the owner executes.
---

# Payables and expense review

When the role `bookkeeping` is in the space, the intake check of each supplier bill, the duplicate checks, the
two-way and three-way match, the hold on changed bank details and the payment calendar are its work (its skill
`supplier-bills`, document `payment-calendar`). This skill then keeps the spending review: the subscriptions list,
unusual spending patterns, spend against budget, and the payment calendar checked against the cash floor. Without a
`bookkeeping` role, every step below is done here.

## Inputs to ask for

- The supplier invoices received (number, supplier, date, due date, amount, tax).
- The bank and card exports of the period.
- Purchase orders and delivery notes or proof of service, when the company uses them.
- The approval rule of the company, if any (who may commit what amount).

## Steps

1. **Three-way match** for each invoice over the materiality threshold: order, delivery (or service received), invoice
   agree on quantity, price and supplier. Without an order, a two-way match: invoice against the contract or the
   last invoice. Any gap goes to the exception list.
2. **Duplicate checks**, on the whole period and the 90 days before:
   - same supplier, same amount, within 30 days;
   - same invoice number at the same supplier, even with a different amount;
   - same amount paid twice in the bank, card and transfer.
3. **Unusual payment checks**:
   - a supplier paid for the first time, or whose bank details changed (ask the owner to confirm by phone, on a known
     number, before the next payment);
   - round amounts, payments on a weekend, amounts just under an approval limit;
   - a price over 10 % above the last invoice of the same item.
4. **Subscriptions list**: every recurring card or debit payment, with its monthly cost, annual cost, owner, last use
   if known, and renewal date. Flag those with no known user and those that renew in the next 60 days.
5. **Payment calendar**: the invoices due in the next 4 weeks, by week, on their due date (not earlier, unless an early
   payment discount beats the cost of cash), checked against the cash forecast floor.

## Template

```markdown
# Payables review, YYYY-MM-DD (currency)

Invoices reviewed: n, 0 in total. Exceptions: n.

## Exceptions
| Supplier | Invoice | Amount | Check | What was found | Question |

## Possible duplicates
| Supplier | Dates | Amount | Evidence |

## Subscriptions
| Service | Monthly | Annual | Renews | User | Keep / question |
Total per year: 0. To question: 0.

## Proposed payment calendar (the owner pays)
| Week | Supplier | Invoice | Due | Amount |
Total by week, and the cash left above the floor.
```

## Rules

- A changed bank account on a supplier invoice is a fraud signal until the owner confirms it by a call to a known
  number. Say it plainly.
- An early payment discount of 2 % for paying 20 days early is worth about 36 % a year: take it when cash allows.
- Never write a full bank account number in the review: the last four characters are enough.

## Mistakes to avoid

- Treating card payments as outside the review: most forgotten subscriptions are there.
- Paying everything at once on the first of the month when the due dates are spread.

## Where it goes

`payables/YYYY-MM-DD.md` in the workspace. The calendar feeds the next `cash-forecast`. Duplicates and suspect
payments go to the lead in the thread, first line.
