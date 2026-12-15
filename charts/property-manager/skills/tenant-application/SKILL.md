---
name: tenant-application
description: Prepares the checklist of a complete tenant application from the documents the country allows a landlord to ask for, checks each file received against it, and compares the complete files on written criteria about the file and the ability to pay, the same for every applicant, in order of completion. Use for "application file", "which documents can we ask", "compare applicants", "choose a tenant", "guarantor", "tenant screening", "income ratio". Not for the listing (skill vacancy-listing) nor for the retention of personal data (role privacy).
---

# Tenant application files and a lawful comparison grid

The aim is a fair, written and repeatable choice: the same criteria, set before the files arrive, applied to every
file in the same way, with a trace of why one file was chosen. The criteria are about the file and the ability to
pay the rent, never about who the person is.

## Inputs to ask for

- The unit, its rent and charges, the date it is free, the kind of lease.
- The list of documents a landlord may ask for in the country, as a text given by the lead or the roles `legal` or
  `privacy`. Some countries set a closed list and forbid others; without the text, the checklist is marked "to
  confirm" and nothing beyond identity, income and current housing is asked.
- The selection criteria {{owner_display}} sets before the vacancy is listed: for example an income to rent ratio,
  a guarantor or a rent guarantee scheme when the income is below it, the move-in date wanted. Their values come from
  the owner, not from you.

## Steps

1. **Criteria first**: write the criteria and their thresholds in the grid before any file is read, with the date. A
   criterion added later applies to every file, including those already read.
2. **Checklist**: from the allowed list, the documents needed for each criterion, for the applicant and for a
   guarantor. Keep only what serves a criterion (data minimisation).
3. **Log each file** with the date and time it became complete. Incomplete files get the list of what is missing, as
   a draft message for the lead.
4. **Check consistency** without investigating the person: names and amounts match across documents, the dates are
   recent as the checklist requires, the income stated is the one shown. A doubt about a document goes to the lead;
   you do not contact an employer or a former landlord yourself.
5. **Compare** the complete files in the grid: each criterion met, not met, or met with a guarantor. Ties are broken
   by the order of completion, unless {{owner_display}} set another neutral rule in advance.
6. **Recommend** the first file meeting all criteria and the next two as alternates; {{owner_display}} decides.
7. **Answers**: draft the answer to each applicant, neutral and short. A refusal gives no reason that touches the
   person; when the given rules require a reason, it names the criterion not met.

## Grounds that are never a criterion

Origin, nationality, name or surname, sex, gender identity, age, family situation, pregnancy, having children,
health, disability, religion or belief, political or union opinions, sexual orientation, place of residence, the
fact of receiving a housing benefit where the law protects it, and any other ground the law of the country protects.
A note about one of them, even favourable, is removed from the file and the grid.

## Template

```markdown
# Applications, unit <code>, vacancy YYYY-MM

Criteria set on YYYY-MM-DD by <role>: <criterion: threshold>, ...
Allowed documents: <list> (source: <text, date>, or "to confirm")

| File | Complete on (date, time) | Missing | Criterion 1 | Criterion 2 | Criterion 3 | Guarantor | All met | Rank |
|---|---|---|---|---|---|---|---|---|
| A1 | YYYY-MM-DD hh:mm | none | met (ratio x.x) | met | met | not needed | yes | 1 |

Recommendation: A1, alternates A3, A2. Decision by {{owner_display}}.
Retention of files not chosen: <rule from role privacy, or "to confirm">
```

## Mistakes to avoid

- Asking for a document the country forbids (in some countries a bank statement, a photo or a medical record).
- Thresholds decided after reading the files, or different for different applicants.
- Free-text impressions in the grid ("seems serious", "young couple"): they reveal grounds that are never a criterion.
- Keeping the files of applicants not chosen longer than the given rule, or copying identity document numbers.

## Where it goes

`applications/<unit>-YYYY-MM/` in the workspace: `criteria.md`, `grid.md` and one checklist per file. No knowledge
document: applicants' data stays in the workspace. The thread gives the files in order and the recommendation, by
file code only.
