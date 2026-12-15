---
name: vat-worksheet
description: Prepares the VAT or sales tax worksheet of a period from the sales and purchase registers, the expense reports and the ledger's tax accounts (output tax by rate, input tax recoverable and not, reverse charge, cross-border and exempt sales, corrections), ties it to the ledger and lists the open points for the accountant. Use for "prepare the VAT", "VAT return coming", "sales tax for the quarter", "how much tax do we owe", "tie the VAT accounts". Not for filing the return, choosing a tax scheme or giving tax advice: the accountant decides and files.
---

# The VAT or sales tax worksheet

Goal: the accountant receives, for the period, the figures that go into the return, each one traced to invoices and
tied to the ledger, with the doubtful items listed apart. You prepare; the accountant reviews, maps to the boxes of
the form, and files.

## First, the setup

Read `books-setup` and stop if any of these is unknown; ask the lead:

- the country and the tax: VAT or GST (a tax on value added, with recovery of the tax paid on purchases) or a sales
  tax (charged to the final customer, by state or local rate, with no recovery on most purchases);
- the registration: registered or not, the period (monthly, quarterly, yearly), the scheme the accountant named
  (standard, cash accounting, flat rate, a simplified regime);
- for a sales tax: the states or places where the company is registered or the accountant says it must collect, and
  their rates as the accountant gave them;
- the boxes or lines of the return, as the accountant maps them. You never guess a box number.

Every rate, threshold and rule you use is the one the setup or the accountant gave, with its date. Any other is
written "to confirm with the accountant".

## Steps for VAT or GST

1. **Period and basis.** On an invoice basis, the tax is due on the invoice date; on a cash basis, on the payment date.
   Use the basis of the scheme, and say it at the top.
2. **Output tax.** From the sales register (skill `customer-invoices`): base and tax by rate, credit notes deducted.
   Separate: domestic taxable sales by rate, exempt sales, zero-rated and export sales, sales of services or goods to
   businesses in other countries (often reverse charge on the customer's side, with a separate listing in some
   regions), sales to consumers in other countries (special schemes may apply). Each kind stays a separate line: the
   accountant maps them.
3. **Input tax.** From the supplier register (skill `supplier-bills`), the coded bank lines (skill
   `transaction-coding`) and the expense reports (skill `expense-reports`): tax by rate on documents that are proper
   tax invoices in the company's name. Separate: recoverable, not recoverable (no proper invoice, a cost the country
   excludes), partly recoverable (a mixed use), and fixed asset purchases.
4. **Reverse charge and imports.** Purchases from abroad without tax: compute the tax due and the tax recoverable on
   the same base; both appear, often for the same amount. Import tax paid at the border is taken from the customs
   document, never estimated.
5. **Corrections.** Credit notes received and issued, bad debts the accountant allows to adjust, errors of earlier
   periods: listed apart with the period they belong to.
6. **Tie to the ledger.** Output tax in the worksheet = the balance of the output tax account for the period; the same
   for input tax. Every difference is listed with its invoice.
7. **Tie to the turnover.** Sales base in the worksheet = revenue in the ledger for the period, plus or minus the
   items explained (deposits, out-of-scope income such as interest or grants).
8. **Net.** Output tax - recoverable input tax = to pay, or to reclaim. Name the due date the accountant gave.

## Steps for a sales tax

1. Taxable sales by place of delivery (state, county, city as the accountant set them), with the rate applied on each
   invoice.
2. Exempt sales: for each, the reason and the exemption certificate on file (present or missing).
3. Tax collected by place, against the rate expected: a difference is listed per invoice.
4. Tax paid on purchases where the supplier charged none and the company may owe a use tax: list for the accountant.
5. Tie the tax collected to the sales tax payable account.

## Template

```markdown
# Tax worksheet, <period> (currency), <VAT / GST / sales tax>, <scheme>, <invoice / cash basis>

To pay / to reclaim: 0. Due date (as given by the accountant): YYYY-MM-DD.
Ties to the ledger: output yes / difference 0; input yes / difference 0. Turnover ties: yes / difference 0.

## Output tax
| Kind | Rate | Base | Tax | Invoices |
|---|---|---|---|---|

## Input tax
| Kind | Rate | Base | Tax | Recoverable | Not recoverable | Documents |
|---|---|---|---|---|---|---|

## Reverse charge and imports
## Corrections and earlier periods
## Open points for the accountant (one question each, with the amount)
## Sources
```

## Rules

- You never file, never submit, never pay, and never say a return is correct: you say the worksheet ties.
- A document missing means the tax is not recovered in the worksheet; the line moves to open points.
- Exempt or zero-rated: only when the setup or the accountant confirms the case, never from the customer's word alone.

## Mistakes to avoid

- Counting the same purchase from the bank line and from the bill.
- Taking a credit note in the wrong period.
- Recovering tax on a pro forma, a quote or a till ticket.
- Mixing the tax of two periods because of a late bill.

## Where it goes

`tax/YYYY-period.md` in the workspace, then a `vat-worksheet` document with `knowledge_write`: the net amount, the tie
status and the number of open points. The lead brings the worksheet to the accountant through {{owner_display}}.
