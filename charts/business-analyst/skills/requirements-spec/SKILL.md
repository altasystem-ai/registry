---
name: requirements-spec
description: Writes the requirements specification of a change to an internal tool or process: business and stakeholder requirements, functional requirements, non-functional requirements by quality category, business rules (with decision tables), data requirements, transition requirements, each with an id, a source, a priority and acceptance criteria, plus the glossary and the traceability table. Use for "write the requirements", "specification", "functional spec", "business rules", "acceptance criteria", "what must the tool do", "requirements for the tender". Not for a backlog of user stories (skill user-stories) nor for the spec of the company's own product (role product).
---

# The requirements specification and business rules

The classification follows the business analysis body of knowledge (business, stakeholder, solution and transition
requirements); the wording and the quality checks follow the usual characteristics of a good requirement (necessary,
unambiguous, singular, verifiable, feasible, traceable, consistent). The quality categories of non-functional
requirements follow the product quality model of ISO 25010.

## Inputs to ask for

- The problem statement, the elicitation records, the to-be process (skills `problem-elicitation` and
  `process-model`).
- The rules the company applies: price lists, approval limits, legal or tax rules the accountant named, policies.
- The tools that stay and what must flow between them; the volumes; who uses it, from where, how many.

## Steps

1. **Business requirements** (BUS): the goals of the change, measurable, from the problem statement. Two to five.
2. **Stakeholder requirements** (STK): what each group needs to do or obtain, from the elicitation records.
3. **Functional requirements** (FR): what the solution must do, one behaviour each, derived from each task of the
   to-be and each stakeholder need. Form: "The <system or role> shall <verb> <object> <condition or constraint>."
4. **Non-functional requirements** (NFR), only those that matter for this change, each with a measure: performance
   (response time for an action at a volume), capacity, availability (hours of use, accepted downtime), security
   (roles and rights, audit log, multi-factor sign-in), usability (a new user completes the main task after a
   stated training time), compatibility (formats, other tools), maintainability, portability and exit (export of all
   data in an open format), compliance (retention period, personal data), language and localisation.
5. **Business rules** (BR), kept apart from functions because they change on their own. Two kinds: definitional
   (what a term means or how a value is computed: "an overdue invoice is one unpaid 30 days after its due date") and
   behavioural (what is allowed: "a purchase above <threshold> needs the owner's approval", with the threshold taken from
   the company, never invented). A rule with several conditions becomes a decision table.
6. **Data requirements** (DATA): the main entities, their key attributes, who creates and changes them, retention,
   what is migrated from the old tool.
7. **Transition requirements** (TR): what is needed only to move from today to tomorrow: data migration and its
   checks, parallel run, training, cut-over, temporary access (skill `gap-impact`).
8. **Prioritise** with MoSCoW: Must (the change fails without it), Should, Could, Won't this time. Musts stay under
   about 60 % of the total; when everything is a Must, ask the decider to rank.
9. **Acceptance criteria** for each FR and NFR: observable, with data and expected result; given/when/then when it
   helps. They become the acceptance scenarios (skill `uat-plan`).
10. **Trace**: each FR and NFR points to a BUS or STK; each STK to an elicitation record or a document; the table
    shows the requirements with no source (remove or justify) and the needs with no requirement (missing).
11. **Review**: run the quality checks, list the open questions, and mark each requirement draft, agreed, or changed
    (with the date and the reason).

## Template

```markdown
# Requirements: <topic>  (YYYY-MM-DD, version n, state: draft | agreed by <role> on YYYY-MM-DD)
## 1. Context and goals
<problem in two lines, link to problem.md and process-tobe.md>
| Id | Business requirement | Measure | Target |
## 2. Stakeholder requirements
| Id | Role | Needs to | Source |
## 3. Functional requirements
| Id | Requirement | Priority | Source | Acceptance criteria | State |
|---|---|---|---|---|---|
| FR-07 | The system shall list open quotes older than 7 days for the seller who owns them. | Must | STK-02, T4 | Given 3 quotes, one 8 days old and open, when the seller opens the list, then only that quote appears. | draft |
## 4. Non-functional requirements
| Id | Category | Requirement with measure | Priority | Source | How checked |
## 5. Business rules
| Id | Type | Rule | Source | Used by |
### Decision table BR-04: <name>
| Condition / Rule | 1 | 2 | 3 |
|---|---|---|---|
| Amount above threshold | Y | Y | N |
| Supplier already approved | Y | N | - |
| Action: owner approval | N | Y | N |
## 6. Data
| Entity | Key attributes | Created by | Retention | Migrated |
## 7. Transition requirements
## 8. Glossary
## 9. Traceability
| Need | Requirements | Scenarios |
## 10. Open questions and assumptions
```

## Quality checks, for each requirement

- **Singular**: one "shall", no "and/or". **Unambiguous**: no "fast, easy, flexible, user-friendly, etc., as
  appropriate, support": each is replaced by a measure or a question.
- **Verifiable**: someone can say pass or fail from the acceptance criteria. **Necessary**: it traces to a need.
- **Solution-free**: says what, not how, unless a constraint given by the decider (then typed "constraint").
- **Consistent**: no two requirements contradict; terms are those of the glossary.
- **Feasible**: no requirement asks for 100 % availability or "no errors".
- A decision table covers every combination of its conditions, or says which cannot happen.

## Limits

- Thresholds, amounts, legal periods and approval limits come from the company or its advisers, never from memory;
  a rule with a legal source is marked for the role `legal` or the accountant to confirm.
- The agent writes no code, no configuration and no technical design.
