---
name: eligibility-check
description: Checks a structure and a project against the text of one call or scheme, criterion by criterion, each quoted with its section (applicant, project, costs, timing, aid limits and cumulation, partners), with the structure's fact, its source and a status met, not met or to confirm, and gives the verdict first; applies the research and innovation tests (R&D criteria, readiness levels) only as the call defines them. Use for "are we eligible", "eligibility", "can we apply", "does this call fit", "research tax credit eligibility", "éligibilité", "peut-on candidater". Not for the watch of many calls (skill funding-watch) nor for the budget figures (skill grant-budget).
---

# Eligibility check against a call's text

Most rejections happen before the evaluator reads the project: a criterion not met, a cost period missed, an aid
limit passed. The check reads the call as a list of conditions, and answers each one from a file, not from memory.

## Inputs to ask for

- The full text of the call or scheme: rules, guide for applicants, annexes, FAQ, amendments, with their dates. A
  summary page or a newsletter is not enough: ask for the rules themselves.
- The project: purpose, activities, start and end dates, cost, partners, where it takes place.
- The structure's facts the text checks: legal form, registration date, place, headcount, turnover, balance sheet
  total, ownership (links with other companies may change the size), accounts filed, tax and social standing, and the
  public aid received over the period the text names.

## Steps

1. **Extract** every condition of the text into the grid, in the text's own words, with its section or page. Sort
   them by family:
   - **Applicant**: legal form, size, age, place, sector, standing (no debts to administrations, not in difficulty
     as the text defines it), number of applications allowed.
   - **Project**: purpose and themes, stage or maturity, duration, place, partnership required, minimum or maximum
     size.
   - **Costs**: which categories are eligible, from which date (often not before the application or the
     acknowledgement of receipt), excluded costs.
   - **Aid limits**: funding rate, ceiling, aid already received that counts toward a ceiling, cumulation with other
     aid for the same costs, as the text states them.
   - **Form**: language, template, signatures, deadline, portal, documents.
2. **Answer** each line with the structure's fact and its source file, and a status:
   - **met**: the fact is in a file and matches the text;
   - **not met**: the fact is in a file and contradicts the text;
   - **to confirm**: the fact is missing, or the text is unclear, or the text refers to a rule it does not
     reproduce (a definition of a small company, a ceiling over three years, a list of sectors). Write the question
     and who can answer: the lead, the role `finance`, the role `legal`, or the funder through its contact.
3. **Verdict**: one "not met" on a mandatory condition ends the check: say it first, with the section. Otherwise:
   "eligible as far as the files show" or "eligible if" followed by the lines to confirm, with the date by which the
   answer is needed.
4. **Warnings**: list what does not block but costs points or money: costs already spent that will not count, a
   partner whose own eligibility is unknown, aid already received that lowers the ceiling, a date conflict with
   another application.

## Research and innovation tests

Some calls and tax schemes fund research or innovation and define it. Use the call's own definition. When the text
refers to the usual references, apply them as the text says and cite them:

- **Research and development**, in the sense of the OECD Frascati Manual often used by such schemes: the work is
  novel, creative, uncertain in its outcome, systematic, and transferable or reproducible. Write for each criterion
  what in the project meets it, and what the state of the art is (with sources the lead provides). Routine
  engineering, quality control, market studies and style changes usually fall outside; say so when the text does.
- **Innovation**: new or significantly improved product, service or process for the structure or for the market, as
  the text defines it.
- **Technology readiness levels** (TRL 1 to 9) when the call targets a range: state the project's level at start and
  at end, with the evidence for each.

For a tax scheme, this skill prepares the technical eligibility (the description of the work against the
criteria). The eligibility of each cost and the claim are decided with the accountant.

## Template

```markdown
# Eligibility: <call>, text dated YYYY-MM-DD, deadline YYYY-MM-DD HH:MM (time zone)

Verdict: <not eligible: section x / eligible as far as the files show / eligible if: n points to confirm by YYYY-MM-DD>

| # | Family | Condition (quoted) | Section | Structure's fact | Source | Status |
|---|---|---|---|---|---|---|
| 1 | Applicant | "<text>" | 3.1 | Association registered YYYY | statutes | met |

## To confirm
1. <question>: who answers, needed by YYYY-MM-DD.

## Warnings (do not block)
## Texts read (file, date, version)
```

## Rules

- Quote; do not paraphrase a condition into something softer or stricter.
- The current text wins. If a past call or a general rule seems to differ, write both and mark "to confirm".
- Size, links with other companies and aid already received are checked from documents, never assumed from the
  setup alone.

## Mistakes to avoid

- Reading only the summary page and missing the annex that excludes a sector.
- Treating "to confirm" as "met" to keep the project going.
- Forgetting that costs spent before the start date the text sets are usually not eligible.

## Where it goes

`calls/<call>/eligibility.md` in the workspace, a short note in the thread with the verdict, and the line of the call
in the `grant-applications` document with `knowledge_write`.
