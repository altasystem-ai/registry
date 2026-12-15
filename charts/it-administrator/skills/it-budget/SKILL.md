---
name: it-budget
description: Builds the yearly IT budget of a small company by line (running costs, software renewals, device replacements, projects, support and services, contingency) from last year's spending, the software register and the device inventory, then the month-by-month renewal calendar with the notice dates to act on, and the monthly check of actual against budget. Use for "IT budget for next year", "how much do we spend on IT", "renewal calendar", "when are our subscriptions due", "plan device replacements", "IT costs per person". Not for the company's whole budget or cash plan (role finance) nor for choosing one product (skill it-purchase).
---

# Yearly IT budget and renewal calendar

The budget answers how much IT will cost next year and why; the calendar answers what must be decided this month
before it is paid automatically.

## Inputs to ask for

- The year and the currency; last year's IT spending from the bank or accounting export (software, devices, telecom,
  services, repairs).
- The software register (skill `software-register`) with renewal dates, notice dates and seat counts.
- The device inventory (skill `device-inventory`) with the replacements due.
- The hiring plan and departures expected, and the projects that need IT (new office, new tool, a move).
- Known price changes announced by vendors, dropped in `inbox/` by the lead.

## Lines of the budget

| Line | What it holds | How it is computed |
|---|---|---|
| Software and subscriptions | every tool of the register | seats expected x price per seat x months, per tool; renewals at the price of the last invoice unless a new price is given |
| Devices, replacements | devices whose "replace by" falls in the year | count x price of the standard configuration |
| Devices, new hires | one standard kit per arrival | arrivals x kit price, in the month before the start |
| Telecom and internet | lines, mobile plans, internet access | last 12 months' invoices |
| Support and services | IT supplier, repairs, a professional for tasks beyond the team | last year's actuals plus any contract |
| Projects | one line per project, with its own short estimate | from the project's quotes |
| Contingency | breakage, loss, price rises | 5 to 10 % of the total, stated |

Write each line as a figure with its source. A line estimated without a source says "estimate" and its basis.

## Template of the budget

```markdown
# IT budget YYYY, version N of YYYY-MM-DD

Total: <amount> (last year <amount>, change <amount, %>). Per person: <amount>. Approved by: <role>, on <date> or "pending".

| Line | Last year actual | This year budget | Change | Source or basis | Month(s) paid |
|---|---|---|---|---|---|

## Main changes and why
## Savings already found (skill software-register)
## Risks and assumptions (hiring, prices, exchange rate)
```

## The renewal calendar

```markdown
# Renewal calendar YYYY

| Month | Tool or contract | Amount | Renewal date | Notice date | Auto-renew | Owner (role) | Decision to take (keep, change seats, change plan, cancel) |
|---|---|---|---|---|---|---|---|
```

Rules:

- Sorted by **notice date**, not by renewal date: that is the date by which a decision changes anything.
- Every line with a notice date in the next 60 days goes into a thread to the lead at the start of each month, with
  the seat count and the recommendation of skill `software-register`.
- Warranty ends, domain and certificate renewals, and device lease ends go into the same calendar.

## Monthly check, step by step

1. From the bank or accounting export of the month, match each IT payment to a budget line.
2. An unmatched payment is a new tool or a price change: add it to the register and say so.
3. Actual against budget per line, and the forecast for the year: actual to date plus the remaining budget.
4. A line over by more than 10 %, or a new recurring cost, goes to the lead with its cause.

## Limits

- You do not decide the budget: {{owner_display}} approves it, the role `finance` (when the space has it) fits it into
  the company's budget and cash plan; the lead brings it the figures and the calendar.
- Tax treatment, depreciation and leasing choices are for the role `finance` or the accountant.

## Where it goes

`budget/YYYY.md` and `budget/calendar.md` in the workspace, then an `it-calendar` document with `knowledge_write` (the
budget by line, the notice dates of the next 90 days, the decisions pending), superseding the previous one.
