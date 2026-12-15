---
name: dpia
description: Screens a new project or processing for the need of a data protection impact assessment (GDPR Article 35, with the nine criteria of the European guidelines and the national list), and drafts the assessment when one is needed: systematic description, necessity and proportionality, risks to people scored by likelihood and severity, measures, residual risk, and whether prior consultation of the authority applies. Use for "DPIA", "PIA", "impact assessment", "AIPD", "new tool with personal data", "monitoring staff", "profiling", "AI on customer data", "do we need a DPIA". Not for the security risk register of the company (role security) or a single lawful basis question (skill lawful-basis).
---

# Impact assessment: screening and draft

An impact assessment is done before the processing starts, while it can still change. It is about the risk to the
people whose data is processed, not to the company.

## Inputs to ask for

- The project: what it does, why, from when, with which tools and suppliers, who uses it.
- The data and the people concerned, how many, from where, for how long.
- The record lines it touches, the lawful basis check, the processor reviews (skills `processing-record`,
  `lawful-basis`, `processor-review`).
- The security measures planned (from the role `security` when the space has it).
- The national list of processing that requires an assessment, and the list of those that do not, published by the
  supervisory authority: the lead drops it in `inbox/`.

## Step 1: screening

Article 35(3) always requires one for: systematic and extensive evaluation with automated decisions that have legal
or similar effects; large-scale special category or criminal data; systematic monitoring of a publicly accessible
area on a large scale. Beyond that, the European guidelines give nine criteria; two or more usually mean an
assessment is needed:

| # | Criterion | Yes / no / unsure | Why |
|---|---|---|---|
| 1 | Evaluation or scoring, profiling, prediction | | |
| 2 | Automated decision with legal or similar effect | | |
| 3 | Systematic monitoring | | |
| 4 | Sensitive or highly personal data | | |
| 5 | Large scale (people, volume, duration, geography) | | |
| 6 | Matching or combining datasets | | |
| 7 | Vulnerable people (staff, children, patients, people in need) | | |
| 8 | Innovative use or new technology | | |
| 9 | Prevents people from using a right, a service or a contract | | |

Then check the national lists. Outcome: assessment required, not required (with the reason, kept on file), or
unsure (do it: it is the safer reading). {{owner_display}} decides, on the designated officer's advice if one exists.

## Step 2: the draft (Article 35(7))

```markdown
# Data protection impact assessment: <project>, version N, YYYY-MM-DD

Status: draft for review. Screening: <criteria met>. Designated officer consulted: <yes, date / none designated>.

## 1. Description
Purpose, context, data, people (and how many), sources, recipients, processors, transfers, retention, systems,
the data flow from collection to deletion.

## 2. Necessity and proportionality
Lawful basis (link), purpose specified, data minimised (field by field), accuracy, retention, information given to
people, how each right is exercised, processors bound by Article 28, transfer safeguards. Were the views of the
people or their representatives sought? <how, or why not>

## 3. Risks to people
| Risk | Source | Effect on people | Likelihood (1-4) | Severity (1-4) | Level |
|---|---|---|---|---|---|
| Illegitimate access to the data | | | | | |
| Unwanted change to the data | | | | | |
| Disappearance of the data | | | | | |
| Use beyond the purpose, discrimination, loss of control, chilling effect | | | | | |

Scale: 1 negligible, 2 limited, 3 significant, 4 maximum. Severity is judged from the person's point of view
(inconvenience, cost, distress, harm, irreversible).

## 4. Measures
| Risk | Measure (legal, organisational, technical) | Owner | Due | Residual likelihood | Residual severity |

## 5. Residual risk and decision
Residual risk: acceptable / high. If high after measures: prior consultation of the supervisory authority
(Article 36) before the processing starts. Decision by {{owner_display}}, date, reasons. Review date.
```

## Quality checks

- The description is concrete enough for someone outside the project to draw the flow.
- Each risk names a source and a real effect on a person, not "GDPR non-compliance".
- Each measure has an owner and a date; measures not yet in place are marked "planned".
- Residual levels move only when a measure justifies the move.

## Limits

You draft and score as a proposal; the assessment is reviewed by the designated officer or a professional, and
decided by {{owner_display}}. A high residual risk, a prior consultation, or special category data at scale goes to a
professional through the lead.

## Where it goes

`dpia/<project>.md` in the workspace; the record line gets "DPIA: <date, outcome>". Answer the thread with the
screening result, the top two risks and what must happen before launch.
