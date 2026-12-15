---
name: iso9001-gap-analysis
description: Measures how far a small company is from ISO 9001 certification, clause by clause from 4 to 10 (requirement, current practice, record seen, gap rated 0 to 3), turns the gaps into a dated plan to certification (scope, policy and objectives, processes, records, a full internal audit cycle and a management review before the certification audit), and explains how certification works (accredited body, stage 1, stage 2, surveillance, three-year cycle). Use for "are we ready for ISO 9001", "gap analysis", "a customer asks for ISO 9001", "how long to get certified", "plan to certification", "analyse d'écarts". Not for an internal audit of a system already running (skill internal-audit) nor for ISO 27001 or SOC 2 (role security).
---

# Gap analysis toward ISO 9001

The gap analysis says, with evidence, what is already in place, what is missing, and the shortest honest path to a
certification audit. It gives no promise of a result: only an accredited certification body certifies, after its own
audit.

## Inputs to ask for

- Why certification: a customer's requirement (which, by when), a tender, or the company's own choice.
- What is made or delivered, the sites, the people, what is outsourced (`qms-setup`).
- Every existing quality document and record, the process map if one exists, the complaint and error records.
- The text of the standard in the edition the certification body will audit against: ISO 9001:2015 with its 2024
  amendment on climate change at the time of writing, and a revision was in preparation. Ask the lead to confirm the
  edition and its transition dates with the certification body; until then write "edition to confirm".

## Scale

0 nothing in place; 1 done in practice but not defined or recorded; 2 defined and partly applied or recorded;
3 applied, recorded and reviewed. A rating of 2 or 3 names the record seen.

## Steps

1. **Scope**: what products, services and sites the system covers, and any requirement claimed as not applicable
   with its reason (clause 4.3). Most often design (8.3) is the one discussed.
2. **Clause by clause** with the table below, from what is in the workspace. Ask the lead for what is unclear rather
   than guessing.
3. **Rate and sum** per clause: the profile shows where the effort goes.
4. **Plan**: group the gaps into work packages, in this order: scope, policy and objectives, process map and
   sheets, document and record control, operational records (orders, purchasing, production, release, nonconforming
   outputs), measuring and competence, then the system loop (indicators, internal audits of every process,
   management review, corrective actions closed).
5. **Dates**: the certification audit can be booked once the system has run long enough to leave records, usually
   a few months, with one full internal audit cycle and one management review done. The certification body sets its
   own rules: ask the lead to get them.

## Template

```markdown
# ISO 9001 gap analysis, YYYY-MM-DD, edition: ...

Scope proposed: ...   Requirements claimed not applicable: ... (reason)

| Clause | Requirement (short) | Current practice | Record seen | Rating 0-3 | Gap | Action | Owner | Due |
|---|---|---|---|---|---|---|---|---|
| 4.1-4.2 | Context and interested parties | | | | | | | |
| 4.3 | Scope | | | | | | | |
| 4.4 | Processes and their interactions | | | | | | | |
| 5.1-5.3 | Leadership, customer focus, policy, roles | | | | | | | |
| 6.1 | Risks and opportunities | | | | | | | |
| 6.2-6.3 | Quality objectives, planning of changes | | | | | | | |
| 7.1 | Resources, infrastructure, environment, measuring resources, knowledge | | | | | | | |
| 7.2-7.4 | Competence, awareness, communication | | | | | | | |
| 7.5 | Documented information | | | | | | | |
| 8.1-8.2 | Operational planning, customer requirements | | | | | | | |
| 8.3 | Design and development (or not applicable, why) | | | | | | | |
| 8.4 | External providers | | | | | | | |
| 8.5 | Production and service provision, traceability, property, changes | | | | | | | |
| 8.6-8.7 | Release, nonconforming outputs | | | | | | | |
| 9.1 | Monitoring, customer satisfaction, analysis | | | | | | | |
| 9.2 | Internal audit | | | | | | | |
| 9.3 | Management review | | | | | | | |
| 10 | Nonconformity, corrective action, continual improvement | | | | | | | |

## Profile: rating by clause group
## Plan to certification
| Milestone | Content | Due | Owner | Done |
|---|---|---|---|---|
## Decisions needed from the owner
```

## How certification works (to explain plainly)

- The company chooses a certification body **accredited** for its sector by the national accreditation body; the
  lead checks the accreditation. A certificate from a body that is not accredited is worth little to most customers.
- **Stage 1** reviews the documented system and readiness; **stage 2** checks on site that it runs. Findings must be
  answered with corrections and corrective actions before the certificate is granted.
- The certificate lasts three years, with **surveillance audits** each year and a recertification audit in the third.
- The cost and the number of audit days depend on the body, the size and the scope: ask for quotes, do not estimate.
- A consultant may not also certify the same company; the agent is neither.

## Mistakes to avoid

- Writing a full set of procedures before mapping the processes.
- Rating 3 on intentions: no record, no rating above 1.
- Promising a date to a customer before the plan has been agreed by {{owner_display}}.

## Where it goes

`certification/gaps.md`, actions into `actions/plan.md`, then each quarter an `iso9001-gaps` document with
`knowledge_write` (profile, milestones, decisions needed).
