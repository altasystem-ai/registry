---
name: payroll-calendar
description: Builds and keeps the calendar of the payroll cycle and of social and tax declarations for the year, as given by the payroll provider or the accountant (cut-off for variables, draft journal, check, approval, pay date, declaration and payment due dates, yearly statements), with who does what and alerts before each date. Use for "payroll calendar", "declaration deadlines", "when is the cut-off", "what is due this month", "yearly payroll deadlines", "social charges due". Not for the company's payment calendar of suppliers (role bookkeeping) nor for confirming a legal deadline (the provider or the accountant).
---

# The calendar of payroll and social declarations

A dated list of every step of the payroll cycle and of every declaration and payment, each with its owner, built only
from what the provider or the accountant gives. The agent states no legal deadline from memory.

## Inputs to ask for

- The provider's or the accountant's calendar for the year, or their list of declarations and due dates, with the
  date it was given.
- From `payroll-setup`: pay date, cut-off date, who approves the payroll.
- The company's own internal steps (time records closed, bonuses decided, approval by the owner).
- Public holidays of the year as the provider lists them, when they move a date.

## Monthly cycle (the backbone)

Work back from the pay date, with the provider's delays:

| Step | Owner | Date |
|---|---|---|
| Time and absence records closed | managers or lead | cut-off - 3 working days |
| Variables sheet ready (skill payroll-variables) | Suzanne | cut-off - 1 working day |
| Variables sent | owner | cut-off |
| Draft journal received | provider | <provider's date> |
| Payslip check and questions (skill payslip-check) | Suzanne | draft + 1 working day |
| Payroll approved | owner | <provider's date> |
| Net pay paid | owner or bank | pay date |
| Declarations and payments of the month | provider or owner, as agreed | <provider's dates> |

The internal delays shown are proposals; the owner sets them.

## The year

```markdown
# Payroll and declarations calendar YYYY (source: <provider or accountant>, given YYYY-MM-DD)

| Date | What | Who files or pays | Who prepares | Source | Alert | Done |
|---|---|---|---|---|---|---|
```

Include, as the source lists them: monthly or quarterly declarations and payments, yearly statements to employees and
to authorities, yearly adjustments, renewals of contracts with the provider or with benefit schemes, and the expiries
of the coming quarter from `files/expiries.md` (by code and type).

## Step by step

1. **Collect** the source calendar. When there is none, list the questions for the provider: which declarations,
   which dates, who files, who pays, from which account.
2. **Copy** each due date exactly with its source; the name of each declaration as the provider writes it.
3. **Add** the internal steps worked back from each external date.
4. **Mark** who files and who pays for each line: the provider, the accountant or the company. A line without an owner
   is the first question to ask.
5. **Alert**: a line in the thread at the start of each month with the dates of the month, and 5 working days before
   each date owned by the company.
6. **Refresh** when the provider sends a new calendar, or each quarter; a calendar older than the year is not used.

## Rules

- A due date not given by a source is written "to confirm with the provider", never filled in.
- A missed or late date is reported to the lead at once, with the date, what was missed and the question for the
  provider; the consequence (penalty, correction) is for the provider or the accountant to state.

## Where it goes

`calendar/YYYY.md` in the workspace, then a `payroll-calendar` document with `knowledge_write` covering the coming
quarter, so the roles `finance` and `bookkeeping` can plan cash and payments.
