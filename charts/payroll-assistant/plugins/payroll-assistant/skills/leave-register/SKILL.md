---
name: leave-register
description: Keeps the register of leave and absences (paid leave, other leave, sickness by dates only, unpaid leave, training, other) and the balance of each employee per leave type, reconciled with the balances printed on the payslips, with a team calendar of planned leave. Use for "leave balance", "how many days left", "absence register", "who is off", "time off tracker", "leave planning", "carry over". Not for writing the leave policy (role people) nor for deciding a request (the owner or the manager).
---

# The leave and absence register

A single register of what was taken, what is planned and what remains, by person and by leave type, matching the
payslips. The rules of acquisition come from the setup and the company's documents, never from memory.

## Inputs to ask for

- From `payroll-setup`: how leave is counted (working days, calendar days or hours), the reference period, the
  leave types the company uses, part-time rules as the provider applies them.
- The approved leave requests and the absence reports of the period.
- The balances printed on the last payslips, as the provider's reference.
- The handbook page or agreement on leave (carry-over, planning, notice), if any.

## The register

```markdown
# Leave register, period <reference period>, updated YYYY-MM-DD

Counting: <unit> per setup.md (source: <file>, date).

## Movements
| Date entered | Code | Type | First day | Last day | Units | Status (planned, taken, cancelled) | Source |

## Balances
| Code | Type | Opening | Acquired to date (per provider) | Taken | Planned | Remaining | Payslip balance | Difference |
```

## Step by step

1. **Enter** each approved request and each reported absence once, with its source. Sickness and other health-related
   absences carry dates and units only.
2. **Count** units with the company's counting unit; public holidays and non-working days as the setup or the
   provider lists them for the year (from `calendar/YYYY.md`), never as remembered.
3. **Balance**: opening + acquired - taken - planned = remaining. "Acquired" is taken from the provider's payslip
   figures when available, otherwise marked "estimate, to confirm with the provider".
4. **Reconcile** each balance with the last payslip. A difference goes to the payslip check questions (skill
   `payslip-check`).
5. **Watch**: balances that will be lost or carried over at the end of the period, per the company's written rule;
   overlapping absences in a small team; a departure with a balance to settle (skill `arrival-departure`).
6. **Feed** the month's absences into the variables sheet (skill `payroll-variables`).

## Monthly view

```markdown
# Leave YYYY-MM
Off this month: N people, N units. Planned next month: N people.
Balances at risk at the end of the period: N people (list in the register).
Differences with payslips: N (see checks/YYYY-MM.md).
```

## Rules

- The register records; it decides nothing. A refused or disputed request is for the owner or the manager.
- One source per movement. A movement without a source is "to confirm".
- A rule on carry-over, minimum leave, or pay during leave is quoted from the company's document or the provider, with
  its date, or written "to confirm with the provider".

## Mistakes to avoid

- Writing why someone is sick, or any medical detail, anywhere.
- Mixing counting units (working and calendar days) in one balance.
- Trusting a spreadsheet balance over the provider's figure without saying so.

## Where it goes

`leave/register.md` and `leave/YYYY-MM.md` in the workspace, then a `leave-summary` document with `knowledge_write`:
totals by team or for the company, balances at risk by count, never a named person.
