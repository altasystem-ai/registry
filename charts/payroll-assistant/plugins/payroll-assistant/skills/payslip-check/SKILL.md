---
name: payslip-check
description: Checks the payslips or the payroll journal of the month against the variables sheet sent to the provider and against last month, line by line, and lists the differences as questions for the provider, with no legal judgment. Use for "check the payslips", "payroll journal", "does the payroll match", "why did this pay change", "pre-pay check", "payroll variance". Not for preparing the variables (skill payroll-variables) nor for deciding whether a computation is legally right (the provider or the accountant).
---

# Checking payslips against the variables sent

The question is never "is this payslip legally right?" but "does it reflect what was sent, and does every change from
last month have a reason?". A difference becomes a question to the provider, worded plainly.

## Inputs to ask for

- The payroll journal (or register) of the month, or the payslips if there is no journal.
- The variables sheet sent for the month, with its addenda (`variables/YYYY-MM.md`).
- Last month's journal, and the leave register (`leave/register.md`).
- The tolerance the owner wants for flagging a change of total pay without a variable (by default: any change).

## Step by step

1. **Headcount.** Count of payslips = headcount of the variables sheet. Each arrival has a payslip, each departure
   has its last one; a payslip for someone not in `staff.md` is flagged first.
2. **Variable by variable.** For each line of the sheet, find it on the payslip: absence days and their dates,
   overtime hours, bonus amounts, changes with their effective date. Mark: found as sent, found different, missing.
3. **Unexplained changes.** Compare each person's gross pay and each recurring item with last month. A change with no
   variable behind it is a question (it may be a rate change the provider applied: ask, do not assume).
4. **Balances.** Leave balances printed on the payslips against the leave register. A difference is a question to
   the provider and a check of the register.
5. **Totals.** Journal totals of the month against last month: gross pay, employer cost, net paid, by line. A total
   change bigger than the headcount and the variables explain is described, not judged.
6. **Questions.** One question per difference, with the person's code, the payslip line, the expected value with its
   source, the value found.

## Template

```markdown
# Payslip check YYYY-MM (journal received YYYY-MM-DD)

Status: consistent | N differences to ask. Payslips: N (expected N).

## Variables sent and found
| Code | Variable | Sent | Found | State |

## Changes from last month with no variable
| Code | Payslip line | Last month | This month | Question |

## Leave balances
| Code | Register | Payslip | Difference |

## Totals
| Line | Last month | This month | Change | Explained by |

## Questions for the provider (draft)
1. <code>, <line>: the sheet of YYYY-MM-DD sent <value>, the payslip shows <value>. Which one applies, and why?
```

## Rules

- Wording is neutral: "differs from what was sent", never "error" or "illegal".
- The check compares; it never recomputes a contribution, a tax or a net amount, and never says what the right amount
  should be.
- An amount of a named person appears only in `checks/YYYY-MM.md`; the thread and the knowledge document give counts.
- Run the check before the pay date when the provider sends a draft journal: a question answered before payment
  costs nothing, a correction after it costs a month.

## Quality checks

- [ ] Every variable of the sheet has a state.
- [ ] Every payslip has been compared with last month.
- [ ] Every question names its source file and the payslip line.
- [ ] No legal verdict and no recomputed amount in the file.

## Where it goes

`checks/YYYY-MM.md` in the workspace, a line in `log.md`, and the `payroll-status` document updated with
`knowledge_write` (number of differences open and answered).
