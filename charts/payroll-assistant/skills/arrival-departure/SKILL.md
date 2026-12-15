---
name: arrival-departure
description: Prepares the administrative checklist of an arrival (documents to collect, information for the payroll provider, declarations the provider files, personnel file opened, first payroll) and of a departure (last day, leave balance, documents to issue as the provider lists them, accesses and equipment flagged to their owners, last payroll), with dates and who does each step. Use for "new hire paperwork", "starter checklist", "leaver checklist", "end of contract paperwork", "final pay documents", "what does the provider need". Not for the onboarding plan or the offboarding conversation (role people) nor for computing final pay (the provider).
---

# Administrative checklists for arrivals and departures

The paperwork side of a move, step by step and dated, so that the person is declared and paid on time when they
arrive and leaves with the right documents. The human side (welcome, first weeks, exit conversation, handover of
work) belongs to the role `people`.

## Inputs to ask for

- The role, contract type, working time, start date or last day, and for a departure the reason as {{owner_display}}
  states it (resignation, end of fixed term, mutual agreement, dismissal, retirement, other).
- The provider's own list or form for starters and leavers. When there is none, ask the lead to request it: the
  declarations and documents depend on the country and are named by the provider.
- The payroll calendar (cut-off and pay date) and the leave register.

## Arrival checklist

```markdown
# Arrival <code>, start YYYY-MM-DD (contract <type>)

| Step | Who | Due | Done |
|---|---|---|---|
| Contract signed by both parties | owner | before start | |
| Information for the provider, per its form (sent separately, not copied here) | lead | <provider's delay> | |
| Declarations before or at hire, as the provider lists them | provider | <provider's date> | |
| Right-to-work check where required, record kept (type, expiry) | owner | before start | |
| Medical visit or other required appointment, as the setup says | owner | <date> | |
| Personnel file opened (skill personnel-file) | Suzanne | start | |
| Line added to staff.md, expiries entered (trial end, contract end) | Suzanne | start | |
| Arrival in the variables sheet of the month | Suzanne | cut-off | |
| First payslip checked (skill payslip-check) | Suzanne | pay date | |
| Hand-over to role people for the onboarding plan | lead | before start | |
| Accounts and devices asked to role it, desk and badge to role office, when the space has them | lead | before start | |
```

## Departure checklist

```markdown
# Departure <code>, last day YYYY-MM-DD (reason as stated: <reason>)

| Step | Who | Due | Done |
|---|---|---|---|
| Written basis of the departure held (letter, agreement, contract end) | owner | <date> | |
| Notice dates confirmed with the provider or a lawyer | owner | <date> | |
| Leave balance at the last day (skill leave-register) | Suzanne | last day - 10 days | |
| Pending variables: last overtime, bonus, advance to recover | Suzanne | cut-off | |
| Departure in the variables sheet | Suzanne | cut-off | |
| End-of-contract documents the provider issues, as it lists them | provider | last day | |
| Accounts, devices and accesses flagged to their owners (role it, role security, role people) | lead | last day | |
| Final payslip checked against the variables (skill payslip-check) | Suzanne | pay date | |
| Personnel file closed, review date for retention set | Suzanne | last day + 1 month | |
| staff.md updated with the end date | Suzanne | last day | |
```

## Step by step

1. **Open** the checklist as soon as the move is known; dates are worked back from the provider's delays.
2. **Ask the provider's list** when the file does not have it; do not fill the declarations column from memory.
3. **Track** each step in the thread's answer: what is done, what is late, who acts.
4. **Close** the checklist when every line is done or explicitly "not required (source)".

## Rules

- Identity, bank and social security details go from the person to the provider by the channel the owner uses;
  they are never copied into the checklist.
- The final pay amount, the notice length, any indemnity: computed or confirmed by the provider or a lawyer, never
  by the agent.
- A dismissal, a disputed departure or a departure during sick leave goes to the lead at once, for a professional.

## Where it goes

`moves/YYYY-MM-DD-<code>-arrival.md` or `-departure.md` in the workspace, a line in `log.md`, and the moves of the
month in the `payroll-status` document (count only).
