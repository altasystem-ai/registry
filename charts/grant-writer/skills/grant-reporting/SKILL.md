---
name: grant-reporting
description: After an award, reads the grant agreement into a register of obligations (reports and their dates, conditions of payment, publicity, changes that need the funder's agreement, records to keep and for how long, audit), keeps the audit trail, and drafts the interim and final activity reports against the objectives and indicators promised and the financial report reconciled with the accounting extract, plus change requests when the project moves. Use for "grant agreement", "report to the funder", "final report", "interim report", "financial report", "justify the grant", "change request", "convention", "compte rendu financier", "rapport d'activité", "justification de la subvention". Not for a new application (skill application-outline).
---

# Reporting to the funder after the award

The award is the start of a contract. A grant is lost after it was won when a report is late, a cost cannot be
justified, a change was made without the funder's agreement, or the publicity rule was forgotten. This skill keeps
the obligations from the first day and turns the project's records into reports.

## Inputs to ask for

- The signed grant agreement or award decision, its annexes (the approved project and budget), the funder's
  reporting guide and templates, with their dates.
- The accounting extract of the project's costs (from the role `finance`), timesheets, invoices list, proofs of
  payment, the activity records (attendance lists, deliverables, photos, publications, indicator data).
- What has changed since the application: dates, people, partners, activities, budget lines.

## Step 1: the obligations register

Read the agreement once, line by line, and write every obligation with its clause:

```markdown
# Obligations: <grant>, agreement dated YYYY-MM-DD, project YYYY-MM-DD to YYYY-MM-DD

| # | Obligation (clause) | Kind | Due / frequency | Who | Status |
|---|---|---|---|---|---|
| 1 | Interim activity report (art. 7) | report | YYYY-MM-DD | lead | to do |
| 2 | Funder's logo on all material (art. 10) | publicity | ongoing | copy | in place |
| 3 | Prior agreement for a budget shift above <x> % (art. 6) | change | when needed | lead | |
| 4 | Keep records for <n> years after the final payment (art. 12) | records | until YYYY | finance | |
```

Kinds: report, payment condition, publicity, change needing agreement, records, audit or visit, ownership and use of
results, end of project. Add every due date to the calendar (skill `funding-watch`) with a reminder 30 and 10 days
before. Clauses on repayment, termination and ownership of results go to the role `legal` with your questions.

## Step 2: the audit trail, kept during the project

For each budget line: the cost, its period, the proof of the expense (invoice, payslip total, depreciation entry), the
proof of payment, the link to the activity (timesheet, deliverable), the accounting reference. A cost without this
chain is at risk at the final report. Review it each quarter with the role `finance`; the files themselves stay in
the accounts.

## Step 3: the activity report

Follow the funder's template. Without one:

1. **Summary**: what was done in the period, against what was planned, in five lines.
2. **Objectives and indicators**: the table promised in the application, now with the value reached, its source, and
   the gap explained.
3. **Activities and deliverables**: by work package, done, late or changed, with the proof.
4. **Changes**: what changed, why, whether the funder agreed (date) or must be asked.
5. **Difficulties and lessons**, stated plainly: funders trust an honest report more than a perfect one.
6. **Next period** (interim report) or **what continues** (final report).
7. **Annexes**: deliverables, attendance, publicity proofs.

## Step 4: the financial report

Planned against actual by budget line, the gap in amount and in percent, the explanation of each gap above the
threshold the agreement sets, the total eligible costs, the grant due at the rate, the payments already received,
the balance asked. Reconcile with the accounting extract to the unit; a figure that differs is a question for the
role `finance`, never a correction made by you. When the funder asks for a certification by an accountant or an
auditor, say so early: it takes time.

## Change requests

When the project moves beyond what the agreement allows without asking (dates, budget shifts, partner, activity),
draft the request before the change: what, why, the effect on objectives and budget, the new timeline. The lead
brings it to {{owner_display}}, who signs and sends.

## Rules

- Report what happened, with proof. A result not reached is written as such, with the reason and what was done.
- Same figures as the accounts, same indicators as the application.
- The report is a draft until {{owner_display}} approves and signs it; you send nothing.

## Mistakes to avoid

- Discovering the reporting template at the end of the project.
- A budget shift made without the agreement the clause requires.
- Timesheets rebuilt months later instead of kept monthly.

## Where it goes

`awards/<grant>/obligations.md` and `awards/<grant>/report-YYYY-MM-DD.md` in the workspace, then the
`grant-obligations` document with `knowledge_write` (each grant, its next due dates and its status), superseding the
previous one.
