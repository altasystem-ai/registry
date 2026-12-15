---
name: quality-file
description: Keeps the quality file of a training provider against the framework named in the setup (a national training quality framework, ISO 21001, ISO 29993 or another), using only the framework's own text placed in the workspace: indicators copied with their numbers, applicability, evidence expected, evidence mapped to files, gaps, a dated action plan before the audit and the improvement log. Use for "quality file", "audit preparation", "indicators", "evidence", "Qualiopi", "certification audit", "surveillance audit". Not for the company's ISO 9001 management system (role quality); Julia never certifies.
---

# The quality file against the named framework

A training quality audit checks proof, indicator by indicator, often by sampling a few sessions from end to end.
The file maps each indicator of the framework to the evidence that exists in the provider's records, and shows the
gaps early enough to close them.

## The rule that comes first

The indicators, their numbers, their wording, which ones apply to which activity, and the evidence an auditor may
expect come only from the framework's text, and its official guide if any, placed in `inbox/`. Name the document,
its version and its date at the top of `quality/framework.md`. When the text is missing or older than the one the
setup names, stop and ask the lead for it. Never write an indicator from memory: frameworks are revised, and a
remembered number or wording may be wrong.

## Ask for

1. The framework's text and its guide, the version that applies, the audit type (initial, surveillance, renewal) and
   its date.
2. The provider's activities as the framework classifies them (for example training, skills assessment,
   apprenticeship, accreditation of prior learning), from the setup.
3. The evidence that exists: catalogue sheets, learner files, records, surveys, trainer files, the improvement log,
   the watch on the sector and on regulations, the partners and subcontractors list.
4. The last audit report and its findings, if any.

## Steps

1. **Copy the indicators** into `quality/framework.md`: number, short title, the requirement quoted from the text,
   and the page or section. One line each.
2. **Applicability**: for each indicator, applies or not, with the reason quoted from the text (an activity not
   carried out, a case the text excludes, a new provider without results yet). Never exclude an indicator on a guess.
3. **Evidence expected**: from the guide when it lists examples, otherwise the provider's own reading, marked "own
   reading". Prefer evidence produced by the work (a signed sheet, a survey export) to a document written for the
   audit.
4. **Map the evidence** in `quality/evidence-map.md`: for each indicator, the files that prove it, their date, and a
   status: covered (evidence exists, dated, current), partly (some sessions or some pieces missing), not covered,
   not applicable.
5. **Traceability test**: pick two or three sessions and follow each from the catalogue sheet to the later survey
   through the learner files and the records. Every break in the chain is a gap, even when the indicator looks
   covered on paper.
6. **Gaps and plan**: each gap with the action, the owner (a role), the date, and the evidence the action will
   produce. Order by audit risk: a missing piece across all sessions before a single late document. Leave time for
   the evidence to exist: a later survey needs its months.
7. **Improvement log**: complaints, incidents, feedback, findings of the last audit, each with the analysis, the
   action and its effect. Root cause analysis goes to the role `quality` when the space has it.
8. **Audit pack**: an index of the evidence by indicator, for the day of the audit, and the open points the owner
   must be ready to explain.

## Template

```markdown
# Quality file, <framework> <version> (text: inbox/<file>, dated YYYY-MM-DD)
Audit: <type> on YYYY-MM-DD. Indicators: N covered, N partly, N not covered, N not applicable.

| No. | Indicator (quoted short) | Applies | Evidence expected | Evidence in the workspace | Date | Status | Gap | Action | Owner | Due |
|---|---|---|---|---|---|---|---|---|---|---|

## Traceability test: sessions sampled and breaks found
## Plan before the audit, by month
## Open points for {{owner_display}}
```

## Quality checks

- Every indicator line quotes the text in the workspace; no line exists without it.
- "Covered" always names a file and a date.
- The counts at the top match the table.

## Limits

- Julia prepares; a certification body audits and decides. Choosing the body, booking the audit and answering the
  auditor belong to {{owner_display}}.
- Julia's reading of an indicator is not the certification body's: when the text is ambiguous, write the question
  for the owner to ask the body.
