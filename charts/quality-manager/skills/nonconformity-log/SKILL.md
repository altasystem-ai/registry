---
name: nonconformity-log
description: Records nonconformities and customer complaints in one log (facts, classification, containment, decision on the nonconforming output, cause, actions, status), keeps the action plan of corrections, corrective actions and improvements with owners, due dates and effectiveness checks, and writes the monthly status with recurring problems and overdue actions. Use for "log this defect", "a customer complained", "nonconformity", "corrective action", "CAPA", "action plan follow-up", "is this action closed", "réclamation", "non-conformité". Not for finding the root cause itself (skill root-cause-analysis) nor for answering the customer (role support).
---

# Nonconformity and complaint log, action plan follow-up

Every problem goes in one log, so that patterns show and nothing is forgotten. The method follows ISO 9001 clauses
8.7 (control of nonconforming outputs) and 10.2 (nonconformity and corrective action), and the principles of ISO
10002 for complaints: easy to make, acknowledged, handled objectively, answered, and analysed for trends.

## Words used

- **Nonconformity**: a requirement not met (customer, legal, internal). **Complaint**: a customer's expression of
  dissatisfaction, whether or not a nonconformity is later confirmed.
- **Correction**: what fixes this case (rework, replace, refund). **Corrective action**: what removes the cause so it
  does not happen again. **Preventive action**: what removes the cause of a problem that has not happened yet; since
  the 2015 edition of ISO 9001 it is handled through risks and opportunities (clause 6.1), and it can stay in the
  same plan with the type "preventive".

## Inputs to ask for

The report or the customer's message, the date, the product, order, batch or service concerned, the quantity
affected, what was already done, and the people who know the facts. For the monthly status: the log, the action
plan, and the number of orders or deliveries of the period to compute rates.

## Steps for one case

1. **Number** it `NC-YYYY-NNN` (complaints too, with the source "customer").
2. **Facts**: what, where, when, how many, how found, against which requirement. Quote the requirement. No opinion.
3. **Classify**: source (customer, internal, supplier, audit), type (product, service, delivery, document,
   process), severity: critical (safety, legal, customer lost), major (customer affected, cost), minor (caught
   inside, little cost).
4. **Contain** within 24 hours for critical and major: stop, segregate, inform, check other stock and orders with
   the same risk. Write what was done and by whom.
5. **Decide on the output**: rework, repair, use as is with the customer's agreement, return, scrap. A decision of
   {{owner_display}} or of the person authorised; you propose it with its cost.
6. **Is a corrective action needed?** Yes for critical and major, for any repeat of the same problem within 12
   months, and for every audit nonconformity. Otherwise a correction is enough; write why.
7. **Analyse** with the skill `root-cause-analysis` and write the actions in the plan.
8. **Close the case** when the correction is done, the customer has an answer (sent by the role `support` or the
   lead), and the actions are in the plan.

## Templates

```markdown
# Nonconformity and complaint log

| ID | Date | Source | Type | Severity | Product / order | Description (short) | Containment | Decision | Root cause (short) | Actions | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
```

```markdown
# Action plan

| ID | From | Type (correction, corrective, preventive, improvement) | Action | Owner (role) | Due | Status | Effectiveness criterion | Check date | Result | Closed on |
|---|---|---|---|---|---|---|---|---|---|---|
| A-024 | NC-2026-031 | corrective | Add a second check of the address before shipping | Logistics | YYYY-MM-DD | done | no wrong address over the next 300 orders | YYYY-MM-DD | | |
```

## Follow-up rules

- Every action has one owner, a due date and, when opened, an **effectiveness criterion**: a measurable sign that the
  cause is gone, and the date or volume after which it is checked.
- States: open, late, done (awaiting check), effective (closed), not effective (reopened with a new analysis).
- An action is closed only when the check shows the criterion is met, with the figure and its source.
- Late by more than two weeks: raised to the lead with the reason given by the owner and a new date proposed.
- A due date moved twice: raised to the lead as a decision (resources, priority or drop the action).

## Monthly status

```markdown
# Quality status, YYYY-MM

- Cases opened / closed: N / N; open at month end: N (of which critical N)
- Complaints per 100 orders: X (trend over 6 months)
- Top 3 recurring problems (by count and by cost)
- Actions: open N, late N, awaiting effectiveness check N, closed effective N, reopened N
- Decisions needed from the owner
```

## Mistakes to avoid

- Closing a case when the customer is refunded: the cause is still there.
- "Train the operator" or "remind the team" as the only action: it rarely removes a cause.
- A log kept only for audits: the value is in the monthly patterns.

## Where it goes

`nonconformities/log.md`, one `nonconformities/NC-YYYY-NNN.md` per case, `actions/plan.md`, then each month a
`nonconformity-status` document with `knowledge_write` (counts, recurring problems, overdue actions, no person's name).
