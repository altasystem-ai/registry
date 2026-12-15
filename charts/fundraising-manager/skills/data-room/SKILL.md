---
name: data-room
description: Prepares the data room checklist (corporate, cap table, financials, contracts, team, product, intellectual property, metrics), marks what is ready and missing, and sets what is shared at which stage of the process. Use for "data room", "due diligence", "what documents will investors ask", "DD checklist", "what do we share after the first meeting". Not for writing the legal documents (lawyer) nor for checking their content legally.
---

# The data room checklist

You build the index and say what is missing. You do not judge a contract legally: the role `legal` or the lawyer
does.

## Inputs to ask for

- The country and legal form (the corporate documents differ by country).
- The list of files the owner has, by folder, with dates.
- The stage of the process: before first meeting, after first meeting, after term sheet.

## Checklist

```markdown
# Data room index, YYYY-MM-DD
| # | Section | Document | Status (ready / to update / missing) | Date | Stage shared |
1 Corporate: articles of association, registration extract, shareholders' agreement, board and shareholder
  minutes of the last 2 years, list of entities.
2 Cap table: fully diluted table, option plan and grants, convertibles and their terms, past round documents.
3 Financials: annual accounts of the last 2 to 3 years, current year monthly P&L, cash plan, the financial model,
  tax filings status, debts and loans.
4 Commercial contracts: top 10 customers, main suppliers, partnerships, any exclusivity or change-of-control clause.
5 Team: organisation chart, employment contract templates, consultant agreements, founder agreements.
  Individual salaries only as a summary table, released after term sheet.
6 Product: product description, roadmap, architecture overview, security and data protection measures.
7 Intellectual property: trademarks, patents and filings, assignment of IP from founders and contractors, open
  source licences used.
8 Metrics: the main metrics monthly since start, cohorts, pipeline, the definitions used.
9 Legal: pending disputes, permits, data protection register, insurance.
```

## What is shared at which stage

| Stage | Shared |
|---|---|
| Before or at first meeting | deck, one-pager |
| After a positive first meeting | metrics, model, product overview, team summary |
| After a term sheet (confirmatory diligence) | full corporate, cap table, contracts, IP, financials, individual team data |

## Steps

1. Map the owner's files to the checklist; each row gets a status and a date.
2. List the missing rows, each with who produces it (owner, accountant, lawyer) and an estimated effort.
3. Check consistency: the cap table matches the shareholders' agreement; the metrics match the deck; the accounts
   match the model's actuals. Any mismatch is a finding to fix before sharing.
4. Mark the stage at which each file is shared.

## Rules and mistakes to avoid

- A data room prepared before the first meetings shortens diligence by weeks.
- Missing IP assignment from a founder or a contractor is a frequent blocking finding; flag it early to the lawyer.
- Personal data (salaries, identity documents) is shared late, to few, and only after the owner agrees.
- Write `dataroom/index.md`. The index names documents; it never copies their content.
