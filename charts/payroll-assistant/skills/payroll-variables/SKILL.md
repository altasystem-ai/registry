---
name: payroll-variables
description: Prepares the monthly variables sheet for the payroll provider (arrivals, departures, changes of contract or hours, absences, overtime, bonuses, deductions, other items) from the records placed in the workspace, then runs a completeness check before the cut-off date. Use for "payroll variables", "send the month to the provider", "payroll inputs", "what changed this month", "pre-payroll", "cut-off". Not for checking the payslips that come back (skill payslip-check) nor for computing any amount of pay (the provider does).
---

# The monthly payroll variables sheet

One sheet per month, in the order the provider reads it, handed over before the cut-off with nothing missing. The
provider computes; the sheet only says what happened.

## Inputs to ask for

- The month, the cut-off date and the pay date (from `setup.md` or the provider's calendar).
- `staff.md` and the previous month's sheet.
- Time records or overtime approvals, absence reports (leave, sickness with its dates only, unpaid leave, other).
- Decisions of {{owner_display}} on bonuses, raises, changes of hours or role, with their effective dates.
- Arrivals and departures of the month, with dates, and the provider's own form if it has one.
- Other items the provider handles: meal or transport benefits, advances, deductions, expense items paid through
  payroll, as the company uses them.

## Step by step

1. **Headcount line.** Employees at the end of last month + arrivals - departures = employees this month. Each
   arrival and departure is named. The sum must match `staff.md`.
2. **Changes.** One line per change with effective date and the decision it comes from: contract type, hours,
   role, pay rate (the figure as decided, with its source), bank details changed (write "changed, sent separately",
   never the number).
3. **Absences.** One line per absence: code of the employee, type, first and last day, unit (days or hours as the
   setup says), supporting document received yes or no. No reason, no diagnosis.
4. **Time.** Overtime or extra hours as approved, by week if the provider asks so, with the approval reference.
   Hours not approved are listed apart as "to decide".
5. **One-off items.** Bonuses, commissions, advances, deductions: amount, nature as named in the company's documents,
   who decided and when.
6. **Completeness check** (below). Every red line names who must give what, by which date.
7. **Hand-over draft.** A short cover note listing the sections and the open points; the lead brings it to
   {{owner_display}}, who sends it.

## Template

```markdown
# Payroll variables YYYY-MM (cut-off YYYY-MM-DD, pay date YYYY-MM-DD)

Status: complete | N points open. Prepared YYYY-MM-DD from: <source files>.

## Headcount
Start N, arrivals N, departures N, end N (matches staff.md: yes/no)

## Arrivals and departures
| Code | Name (as the provider requires) | Move | Date | Contract | Provider form received |

## Changes
| Code | What changes | From | To | Effective date | Decided by, source |

## Absences
| Code | Type | First day | Last day | Units | Document received |

## Overtime and extra hours (approved)
| Code | Period | Hours | Approval reference |

## Bonuses, advances, deductions, other items
| Code | Item (company's name for it) | Amount | Decided by, date |

## Open points before cut-off
| Point | Who must give it | By |
```

## Completeness check

- [ ] Every person of `staff.md` appears, or is marked "no variable this month".
- [ ] Headcount reconciles with last month.
- [ ] Each absence of the absence reports is in the sheet, and each sheet absence has a report.
- [ ] Each overtime line has an approval; each bonus has a decision with a date.
- [ ] Recurring items of last month (a monthly allowance, an instalment of an advance) are present or their end is
      explained.
- [ ] Every arrival has the provider's form or the list of what is missing (skill `arrival-departure`).
- [ ] Every departure has its last day, its reason as the owner states it, and the leave balance to settle
      (skill `leave-register`).
- [ ] Nothing in the sheet computes a pay amount: units, dates and decided figures only.

## Rules

- A variable without a source is not sent: it goes to "open points".
- The sheet is frozen once handed over. A late change is a dated addendum, never a silent edit.
- A rate or a legal rule needed to describe an item (an overtime premium, a ceiling) is quoted from the provider or
  the agreement with its date, or marked "to confirm with the provider".

## Mistakes to avoid

- Reasons for sickness or any health detail in the sheet: dates only.
- Waiting for the last missing item and sending late: send what is complete with the open points named, if the
  owner agrees.
- Forgetting the recurring items, which appear in no new document.

## Where it goes

`variables/YYYY-MM.md` in the workspace, a line in `log.md`, then a `payroll-status` document with `knowledge_write`
(sent or not, open points by count, no names).
