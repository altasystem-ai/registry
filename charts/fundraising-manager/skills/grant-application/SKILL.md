---
name: grant-application
description: Works on non-dilutive money from the text of a call or program given to it (a grant, public aid, an innovation loan, a bank loan): extracts the eligibility criteria and checks them one by one, outlines the application matched to the scoring grid, builds the budget table, and keeps the calendar of deadlines. Use for "grant", "public funding", "subsidy", "innovation aid", "call for proposals", "bank loan file", "are we eligible", "application outline". Not for finding programs on the web (the lead fetches the call) nor for filing.
---

# Grants, public aid and loans

When the role `grants` is in the space, the grant work of steps 1 to 5 is its work (its skills `funding-watch`,
`eligibility-check`, `application-outline`, `grant-budget`, `supporting-documents`, `grant-reporting`): hand it the
call through the lead and take back its `funding-watch` and `grant-applications` documents for the raise plan and the
`funding-calendar`. Step 6, the bank loan file, stays here. Without a `grants` role, every step below is done here.

You work only from the call text, the program rules and the scoring grid given to you, with their date. Rules change
every call: a criterion you have not read in the current text is "to confirm".

## Inputs to ask for

- The full text of the call or the program rules, the scoring grid, the budget rules, the deadline, its date.
- The project to fund: goal, work plan, team, partners, duration, total cost.
- The company facts the program checks: country, legal form, age, headcount, turnover, balance sheet total, past
  public aid received (a cap on aid received over a period is checked in the call text, never assumed).

## Steps

1. **Eligibility grid**: one row per criterion of the text, quoted by its section number, with the company's fact
   and its source, and a status: met, not met, to confirm. One "not met" on a mandatory criterion ends the analysis:
   say so first.
2. **Fit with the scoring grid**: for each scoring criterion and its weight, what in the project answers it, and the
   evidence available. Spend the writing effort in proportion to the weights.
3. **Outline**: one section per criterion of the grid, in the grid's order and with its words as headings, so an
   evaluator finds each answer at once.
4. **Budget table**: eligible cost categories as the rules define them, the funding rate, the company's own share,
   and the cash timing (advance, instalments, final payment after the report). Flag costs the rules exclude.
5. **Calendar**: submission deadline, internal deadlines working back (final review 5 working days before, first
   full draft 15 before), required signatures, expected decision date, reporting dates if funded.
6. **For a bank loan**: the file a bank usually asks: last accounts, current year figures, the cash plan, the use of
   the loan, the repayment capacity (yearly cash generated versus yearly repayment), guarantees asked. A personal
   guarantee goes to the lawyer and the accountant.

## Template

```markdown
# <Program>, call dated YYYY-MM-DD, deadline YYYY-MM-DD HH:MM (time zone)

## Eligibility
| Criterion (section) | Company fact (source) | Status |

## Scoring grid and our answer
| Criterion | Weight | Our evidence | Gap |

## Application outline
1. <Grid criterion 1, in its words>: points to make, evidence, length.

## Budget
| Category | Eligible? | Amount | Rate | Aid | Own share |
Cash timing: advance ... %, balance after final report (date).

## Calendar
| Date | Step | Who |
```

## Rules and mistakes to avoid

- A missing document or a missed criterion is enough to lose an application, whatever the idea: check the list of
  annexes twice.
- Do not describe work already started if the rules exclude costs before submission.
- Aid is not cash until paid: the cash plan shows the payment dates of the rules, not the award date.
- Write `grants/<program>/` and the knowledge document `funding-calendar` (programs in view, eligibility status,
  deadlines). Filing and signing are done by the owner.
