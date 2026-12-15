---
name: year-end-questions
description: Writes the year-end questions list for a client (often called a "prepared by client" list), area by area: cash and bank, sales and receivables, stock, fixed assets, suppliers and accruals, loans and leases, staff, owner's account and private use, grants and unusual items, events after the period end, each question answerable in one line with the document wanted, tailored from the trial balance and the open points of the year. Use for "year-end questionnaire", "questions for the client", "PBC list", "questionnaire de clôture", "what we need for the accounts". Not for monthly documents (skill document-chase).
---

# The year-end questions list for a client

Goal: the client answers once, completely, early; the accountant receives the answers with their documents before
the accounts are drafted.

## Inputs to ask for

- The client code, the period end, the client card (activity, services).
- The trial balance at the period end or the last export, and last year's list with its answers.
- The open points of the year (reviews before entry, chase lists) and the date by which the firm wants the answers.

## Step 1: start from the figures

Read the trial balance against last year: a new account, a balance that moved over the threshold the partner sets, an
account that should be empty and is not (suspense, owner's account, cash). Each of these becomes a tailored question.
Generic questions that do not apply to the client's activity are removed.

## Step 2: the areas

| Area | Typical questions, kept only when they apply |
|---|---|
| Cash and bank | all accounts open at the period end, including new or closed ones; statements at that date; cash on hand counted |
| Sales and receivables | invoices not yet issued for work done before the period end; customers who will not pay; deposits received |
| Stock and work in progress | count at the period end, by whom, valuation method; slow or damaged items |
| Fixed assets | purchases over the threshold the firm sets, with invoices; items sold, scrapped or lost; vehicles and their use |
| Suppliers and accruals | bills received after the period end for earlier goods or services; costs known but not yet billed |
| Loans, leases, financing | lender's statement at the period end; new contracts; guarantees given |
| Staff | bonuses decided, holidays owed if the firm asks, departures and disputes (totals and roles only) |
| Owner | private use of business assets, business costs paid privately, transfers with the owner |
| Grants and unusual items | grants received or promised, insurance claims, legal disputes, anything unusual |
| After the period end | events since the period end that change the picture (a large customer lost, a dispute, a sale of the business) |
| Tax letters | any letter or notice received from a tax office or social body during the year, to pass to the accountant |

## Step 3: write each question

- One question, one line, one answer expected: yes or no, an amount, a date, a document.
- Say why in a few words when it is not obvious.
- Prefill what is known: "Bank account ending 1234 shows 4,210 at the period end: is this the statement balance?"
- Name the document wanted and how to send it.

## Template

```markdown
# Year-end questions: <code>, period ending YYYY-MM-DD  (answers wanted by YYYY-MM-DD)

n questions, n documents asked. Short answers are enough; "not applicable" is an answer.

## Cash and bank
| # | Question | Answer | Document to send | Received |
|---|---|---|---|---|
...
## Questions for the accountant (not sent to the client)
```

## Rules

- The list is a draft until the accountant reads it; the firm sends it.
- A tax question from the client in the answers is copied word for word for the accountant; you do not answer it.
- Answers received fill the working papers (skill `working-papers`) with their reference.

## Mistakes to avoid

- A 60-question generic form for a sole trader with one bank account.
- Questions that ask the client to judge ("is this a fixed asset?") instead of giving facts.
- Sending the list after the period end plus three months: it goes out before the period ends.
