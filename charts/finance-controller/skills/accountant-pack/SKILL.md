---
name: accountant-pack
description: Keeps the calendar of filing and payment deadlines given by the owner and the accountant, and prepares the folder of supporting documents and the list of questions for the company's accountant, for a period end, a return or a request. Use for "prepare for the accountant", "year-end", "tax deadline", "what does the accountant need", "VAT return coming", "missing receipts". Not for preparing or filing a return yourself, and not for tax advice.
---

# Documents for the accountant

You prepare; the accountant reviews, books, files and advises. Your aim: the accountant finds everything, in order,
the first time, with the open questions already written.

The deadline calendar is kept here. When the role `bookkeeping` is in the space, the folder of supporting documents,
the lead schedules and the questions on the books are assembled by it (its skill `accountant-file`), taking the dates
from this calendar; this skill then adds the questions on the analysis (budget, cash, a decision of the owner).
When the role `payroll` is in the space, the payroll declarations come from its calendar, as the provider gives it.

## The deadline calendar

You never invent a deadline. Ask {{owner_display}} (through the lead) for the dates the accountant gave, and note the
source of each. Typical entries to ask about, depending on the country and the legal form:

- sales tax or VAT returns and payments (monthly, quarterly or yearly);
- payroll declarations and social charges (from the role `payroll` when the space has it);
- corporate or income tax installments and the annual return;
- the annual accounts and their filing with the registry;
- local business taxes, customs, and the renewal of insurance or licences.

```markdown
# Deadlines (source of each date)
| Date | What | Period | Who files | What the accountant needs from us | By when | Status |
```

Remind the lead 30 days and 7 days before each date, with the documents still missing.

## The folder of supporting documents

For a period (month, quarter, year), build `accountant/YYYY-period/` with an index:

```markdown
# Folder for <period>

## Bank
- statements of each account, every month of the period: present / missing
- bank reconciliation of the last month (skill month-close)

## Sales
- list of invoices issued, numbered without gap; credit notes
- aged receivables at period end; doubtful debts with their history

## Purchases
- list of supplier invoices; aged payables at period end
- bank lines without a receipt: date, amount, payee, what it was (to complete by the owner)

## Payroll and people
- payroll summaries of the period (totals only in this index)

## Assets and contracts
- purchases over the capitalisation threshold the accountant gave, with invoices
- loans: contract and statement of the balance; leases; new contracts

## Stock and work in progress (if any)
- count at period end, with the method

## Questions for the accountant
1. ...
```

## Steps

1. Restate the request: which deadline or which period, and what the accountant asked for in their own words.
2. Check each item of the index against the files in `inbox/`; mark present, missing, or partial.
3. List the bank lines with no supporting document; ask the owner for each, grouped by payee.
4. Write the questions: every item where you were unsure (a cost that could be an asset, a private expense on the
   company card, a customer that will not pay, a grant, a new type of revenue). One question per line, with the
   amount and the document.
5. Hand the index to the lead with what is missing first.

## Rules

- Write "to confirm with the accountant" beside any tax or legal treatment; never present it as settled.
- Keep personal data to what the accountant needs: totals for payroll in the index, the files themselves stay where
  the owner put them.
- A missed or late deadline goes to the lead at once, with the date and the accountant to call.

## Where it goes

`accountant/deadlines.md` and `accountant/YYYY-period/index.md` in the workspace. Nothing is sent by you: the owner
shares the folder with the accountant.
