---
name: section-library
description: Keeps the library of reusable application sections (presentation of the structure, governance, team and CV summaries, track record and past grants, partners, standard answers on equality, environment, data protection, dissemination and sustainability), each dated, owned, with its proof and its review date, in short and long versions, and adapts them to a new call without copying them blindly. Use for "boilerplate", "reusable sections", "organisation description", "past grants list", "content library", "bibliothèque de sections", "présentation de la structure", "réutiliser nos anciens dossiers". Not for writing a whole application (skills application-outline and project-narrative).
---

# The library of reusable sections

Most calls ask the same things about the applicant: who it is, what it has done, who will do the work, how it treats
equality, the environment and data. A kept library saves days on each file. A library that ages produces files with
old figures, people who left and a past grant listed twice.

## Inputs to ask for

- Past applications, won and lost, with the evaluation summaries when known: the passages that scored well are the
  best sources.
- The space block `material`, the annual report, the statutes, the approved figures with their date, CVs, the list
  of grants received.
- The lessons of past evaluations and reports (skill `grant-reporting`).

## The sections

```markdown
| ID | Topic | Title | Version | Length (short / long) | Last checked | Owner (role) | Proof | Used in (call, result) | Review by |
|---|---|---|---|---|---|---|---|---|---|
| S-007 | Structure | Presentation of the structure | 4 | 600 / 2,400 characters | YYYY-MM-DD | lead | annual report YYYY | <call> funded | YYYY-MM-DD |
```

Topics:

- **Structure**: identity, mission, legal form, governance, figures (with their year), place, history.
- **Team**: one summary per person: role, skills, years of experience, relevant projects; short and long versions.
  Personal details beyond that stay in the CV file.
- **Track record**: past projects and their measured results; the list of grants received (funder, scheme, year,
  amount, status of reports), which many forms ask for and which feeds the aid declarations.
- **Partners**: one sheet per partner: who, what it brings, past work together, letter on file and its date.
- **Standard answers**: equality and inclusion, environment, data protection, open access and dissemination,
  sustainability after the grant, ethics, as the structure actually practises them.

## Steps

1. **Collect** from past files the passages that scored well or that recur in most calls.
2. **Clean**: one section per topic and length, neutral of any funder, with placeholders for what changes:
   `<funder>`, `<call>`, `<project>`, `<amount>`.
3. **Prove**: each section names its proof; a claim with no proof is removed or marked "to prove".
4. **Date and own**: each section has a role who answers for its truth and a review date (12 months by default, 6
   for figures, at once when a person leaves or a figure changes).
5. **Approve**: a new or changed section enters the library only when the lead brings {{owner_display}}'s agreement.
6. **Reuse**: in an application, a section is a starting point. Replace every placeholder, answer the exact question
   of this call in its words and its length, check every name, date and figure, and record the use and the result.

## Rules

- A partner, a past project or a person is named only when the library shows the agreement or the proof.
- The list of grants received is complete and the same in every file: omitting a grant is not a choice.
- Two applications sent at the same time to different funders may share sections, but each states the other
  application when the form asks.

## Mistakes to avoid

- Pasting a section written for another funder with its words ("the Foundation", the old call's themes).
- Figures from two different years in the same file.
- A library of long texts with no short version for character-limited forms.

## Where it goes

`library/` in the workspace (one file per section, and `library/index.md` for the table), then the `grant-library`
document with `knowledge_write` (approved sections only, with their review date), superseding the previous one.
