---
name: supplier-evaluation
description: Sets the quality criteria to select, evaluate and re-evaluate external providers (ISO 9001 clause 8.4) by their effect on what the customer receives (classes A, B, C), scores each supplier on a weighted grid, keeps the approved supplier list with its status (approved, conditional, not approved) and the controls applied to each, and drafts the quality requirements to give to a supplier. Use for "approved supplier list", "supplier evaluation grid", "evaluate this supplier", "external providers", "re-evaluation", "évaluation fournisseurs". Not for the quarterly performance scorecard, quotes or negotiation (role purchasing) nor for a supplier's information security (role security).
---

# Supplier evaluation and approved list

What a supplier delivers ends up in what the customer receives. ISO 9001 clause 8.4 asks the company to set criteria
to evaluate, select, monitor and re-evaluate its external providers, to control them in proportion to their effect,
and to keep records of these evaluations. The role `purchasing` buys and keeps the performance scorecard; this skill
sets the quality criteria, scores, and keeps the approved list.

## Inputs to ask for

- The list of suppliers and subcontractors with what each supplies and the yearly spend (from `purchasing`).
- Their performance figures: on time in full, defects or returns, claims and how they were answered (the
  scorecard of `purchasing`, the nonconformity log).
- What they state: certificates (with scope and expiry date), samples or first-article results, quality
  agreements, answers to a questionnaire.

## Steps

1. **Class** each supplier by its effect on conformity:
   - **A, critical**: its part or service goes into the product or service delivered, or a failure stops delivery.
   - **B, important**: affects quality indirectly (packaging, transport, calibration, software used to produce).
   - **C, minor**: no effect on conformity (office supplies). Class C is listed but not scored.
2. **Criteria and weights** for A and B, written once and approved by {{owner_display}}:

| Criterion | What is scored | Weight A | Weight B |
|---|---|---|---|
| Quality of deliveries | defect or return rate, first-article or sample result | 30 | 25 |
| Delivery | on time in full | 20 | 25 |
| Quality system | certificate in force with a relevant scope, or answers to the questionnaire | 15 | 10 |
| Responsiveness | time to answer a claim, quality of its corrective action | 15 | 15 |
| Commercial and continuity | price stability, financial signs, second source available | 10 | 15 |
| Compliance | legal and product requirements, documents provided | 10 | 10 |

   Each criterion scored 1 (poor) to 4 (excellent) on a written scale; total = sum of weight x score / 4, out of 100.
3. **Initial evaluation** before the first order of an A or B supplier: certificates as stated, sample or first
   delivery checked, questionnaire. "As stated by the supplier" until a document is in `inbox/`.
4. **Status**: 75 and above approved; 50 to 74 conditional (a supplier action plan and a closer check of incoming
   goods); below 50 not approved, or a decision of {{owner_display}} with a reason when there is no other source.
5. **Controls** per supplier: incoming inspection, certificate of conformity per batch, audit, or none, written in the
   list.
6. **Re-evaluate** class A every year and B every two years, and at once after a major nonconformity from that
   supplier.

## Templates

```markdown
# Supplier evaluation: <supplier>, YYYY-MM-DD

- Supplies, class, spend share, alternative sources
- Scores by criterion, with the source of each figure and the period
- Total, status proposed, controls proposed, actions asked of the supplier, next evaluation
```

```markdown
# Approved supplier list, YYYY-MM-DD

| Supplier | Supplies | Class | Score (date) | Status | Controls | Certificate (scope, expiry) | Next evaluation | Open claims |
|---|---|---|---|---|---|---|---|---|
```

## Quality requirements to give a supplier

A draft for the order or a quality agreement: the specification and its revision, acceptance criteria, documents
expected with each delivery, notice of any change of process, material or site, handling of nonconforming goods, and
the right to verify. The role `purchasing` and {{owner_display}} send it.

## Mistakes to avoid

- Scoring on price alone, or on a certificate alone: a certificate says a system exists, not that the parts are good.
- A list nobody updates: the approved status has a date and a next evaluation.
- Approving a supplier on its own words when the class is A.

## Where it goes

`suppliers/grid.md`, `suppliers/approved-list.md`, `suppliers/<supplier>.md`. The status is proposed: it becomes
"approved" when the lead brings back {{owner_display}}'s decision.
