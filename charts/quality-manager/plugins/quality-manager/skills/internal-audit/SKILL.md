---
name: internal-audit
description: Prepares the yearly internal audit programme by risk (every process and every clause covered, frequency by importance and past results), the plan and the checklist of one audit (questions by clause and process, evidence expected, sample), and writes the audit report from the auditor's notes (findings graded major, minor, observation, opportunity for improvement, each with requirement and evidence), following the guidance of ISO 19011. Use for "internal audit", "audit programme", "audit checklist", "audit report", "prepare for the certification audit", "audit interne". Not for the gap analysis before any system exists (skill iso9001-gap-analysis) nor for a supplier's evaluation (skill supplier-evaluation).
---

# Internal audit: programme, checklist, report

ISO 9001 clause 9.2 asks for internal audits at planned intervals, by auditors who do not audit their own work, with
results reported and acted on. ISO 19011 gives the method. Here a person audits; you plan, prepare the checklist and
write the report from what the auditor found.

## Inputs to ask for

- The process map and sheets, the document register, the nonconformity log and the action plan.
- The results of past audits (internal, customer, certification) and the certification date aimed at.
- The people who can audit, and what each one does in the company (for impartiality).
- After the audit: the auditor's notes, the evidence seen (references, dates, samples), the people met.

## The programme

1. List every process of the map and every clause from 4 to 10 of ISO 9001.
2. Rate each process: importance for the customer (1 to 3), changes since the last audit (1 to 3), problems found
   (nonconformities, complaints, past findings, 1 to 3).
3. Frequency: total 7 to 9, twice a year; 4 to 6, once a year; 3, at least once in the three-year cycle. Before a
   first certification audit, every process and clause audited once.
4. Assign an auditor who does not work in the process audited. In a very small company, a cross audit between two
   people, or an outside auditor for the processes of the person who manages quality.

```markdown
# Internal audit programme YYYY

| Process | Clauses | Importance | Changes | Problems | Score | Frequency | Planned month | Auditor (role) | Done on | Report |
|---|---|---|---|---|---|---|---|---|---|---|
```

## The plan and checklist of one audit

```markdown
# Audit plan: <process>, YYYY-MM-DD

- Objective, scope (process, sites, period of records), criteria (ISO 9001 clauses, procedures, customer requirements)
- Auditor, people audited, timetable (opening, interviews, records, closing meeting)

| # | Clause | Question | Evidence expected | Sample | Found (auditor) | Result |
|---|---|---|---|---|---|---|
| 1 | 8.2.3 | How are the requirements of an order reviewed before it is accepted? | order review record on each order | 5 orders of the last quarter | | |
```

Write 15 to 30 questions: open questions about how the process runs ("how", "show me"), each with the record that
would show it, and a sample chosen at random from a period. Include the process indicators, the actions from the last
audit, and the risks of the process sheet.

## Grading findings

- **Major nonconformity**: a requirement not met at all, or a failure that puts conformity of what the customer
  receives at risk, or many minor findings on the same requirement.
- **Minor nonconformity**: a single lapse that does not put the system's result at risk.
- **Observation**: not a nonconformity yet, but a weakness that could become one.
- **Opportunity for improvement**: a better way, with no requirement missed.

Each finding states the **requirement** (clause or document), the **evidence** (what was seen, with references) and
the **finding** (what does not meet it). No opinion without evidence; positive findings are written too.

## The report

```markdown
# Internal audit report: <process>, YYYY-MM-DD

- Scope, criteria, auditor, people met, sample
- Conclusion: the process meets / partly meets / does not meet its requirements, and is / is not effective against its indicators
- Strengths

| ID | Grade | Clause | Requirement | Evidence | Finding | Action (from the plan) | Due |
|---|---|---|---|---|---|---|---|

- Follow-up of the previous audit's findings
- Limits of this audit (what was not seen)
```

Every nonconformity becomes a case in the log (skill `nonconformity-log`) with a root cause and a corrective action;
observations and opportunities go to the action plan as improvements if the process owner accepts them.

## Quality checks

- No auditor audits their own work.
- Each finding is traceable to a record or an observation that another person could check.
- The report says what was not covered.

## Where it goes

`audits/programme-YYYY.md`, `audits/YYYY-MM-DD-<process>.md`, the findings into the log and the action plan, then an
`audit-report` document with `knowledge_write` (conclusion, findings by grade, actions due, no person's name).
