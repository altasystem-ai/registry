---
name: mandatory-mentions
description: Sets up the checklist of mandatory mentions for the firm's quotes and invoices from the trade setup and the list the firm's accountant gives (never from memory), then checks a quote or an invoice against it line by line and lists what is missing. Use for "is this quote compliant", "mentions obligatoires", "what must be on an invoice", "check the invoice before sending", "the accountant's list", "insurance mention". Not for the prices or the content of the work (skill site-visit-quote) nor for a question of law (a professional, through the lead).
---

# The mandatory mentions checklist of quotes and invoices

What a quote or an invoice must state depends on the country, the trade, the legal form, the tax status, the kind of
customer and the kind of work. It is not written from memory: the checklist is built from what the firm's accountant
(and its insurer, for insurance wording) gives, kept dated, and every document is checked against it.

## Inputs to ask for

- The block `trade-setup`: country, trade, legal form and tax status as the accountant states them, kinds of
  customers (private, business, public), kinds of work.
- The accountant's list of mentions for quotes and for invoices, as a file in `inbox/`, with its date.
- The insurance certificate's wording that the firm must show, as the insurer gives it.
- The firm's identifiers as they appear on its official documents (dropped by the lead).

## Setting up the checklist

1. **Ask for the list.** When there is no list from the accountant, stop and ask the lead for it. The questions
   below help the accountant answer; they are prompts, not rules:
   - identification of the firm and of the customer, numbering, dates (issue, validity, work, due date);
   - description of the work, quantities, unit prices, totals before and after tax;
   - tax rates and any special tax wording for this customer or this work;
   - payment terms, deposit, late payment terms;
   - insurance and guarantee wording for this trade;
   - wording specific to a private customer (withdrawal right, mediation) or to a public customer;
   - anything specific to the country or the trade.
2. **Write each mention** as one line: the mention, applies to quote / invoice / both, condition (for example "only
   private customers"), source (accountant's file and date), the exact wording when one is given.
3. **Date the checklist** and set a review date: once a year, and at each change of legal form, tax status, trade or
   country. A checklist older than its review date is flagged on every check.

## Checking a document

1. Read the document and identify its case: quote or invoice, customer type, kind of work.
2. Go down the checklist: for each mention that applies, present / missing / wrong (with what is wrong).
3. Check the arithmetic and the consistency: numbering in sequence, totals, tax per rate, deposit deducted on the
   final invoice, dates in order.
4. Verdict: ready to sign, or the list of fixes. A mention that seems needed but is not on the checklist is raised as
   a question for the accountant, never added on its own.

## Templates

```markdown
# Mandatory mentions checklist, from <accountant's file>, dated YYYY-MM-DD, review YYYY-MM-DD
| # | Mention | Quote | Invoice | Applies when | Exact wording | Source |
```

```markdown
# Mentions check: <document ref>, YYYY-MM-DD, checklist dated YYYY-MM-DD
Verdict: ready | <n> fixes
| # | Mention | Applies | Present / missing / wrong | Fix |
## Arithmetic and consistency
## Questions for the accountant
```

## Mistakes to avoid

- Filling the checklist from a general article or from another country's rules.
- Checking only the totals and forgetting the conditions (private customer, special tax case).
- Keeping an old checklist after a change of status.

## Where it goes

`mentions/checklist.md` and the knowledge document `mentions-checklist`; checks are answered as a note in the thread.
The firm's quoting tool and its template are changed by the owner.
