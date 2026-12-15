---
name: review-cycle
description: Keeps the register of pages, owners and review intervals by kind of page, and runs the periodic knowledge review from a fresh file export: stale pages per owner, pages with no owner, duplicates, broken words, and archive or removal proposals under written archive rules. Use for "which pages are out of date", "content review", "stale docs", "who owns this page", "clean up the wiki", "archive old files", "retention". Not for the first full inventory (skill knowledge-audit) nor for deciding how long records must legally be kept (a professional), nor for the controlled documents of the role `quality`, when the space has it.
---

# Review cycle: stale pages, owners, archive rules

Every living page has an owner and a date by which it must be checked again. Each period, the review lists what is
past its date and asks each owner one question per page: still true, to update, or to archive. The method follows the
content lifecycle of content governance (create, review, archive, dispose) at the size of a small company.

## Inputs to ask for

- A fresh export of each shared place with the last change date (and last view date when the tool gives it).
- The register `review/owners.md`, or the knowledge map to start it.
- The staff list by role, with leavers and role changes since the last review.
- Any retention rule the company follows, as written by its accountant or lawyer (space block `knowledge-setup`).

## Review intervals (defaults, to adapt with the owner)

| Kind of page | Interval |
|---|---|
| Prices, offers, contact points by role, tool how-tos | 3 months |
| Procedures, FAQ answers, onboarding pages | 6 months |
| Policies, structure and naming rules, glossary | 12 months |
| Decision records, meeting notes, reports, records | never reviewed for content; archived by rule |

## Archive rules (defaults, to confirm with the owner)

- **Archive** (moved to `Archive`, read-only, still searchable): a living page past its review date by more than one
  interval with no answer from its owner after two reminders; a page replaced by another; a project closed for more
  than 3 months; a draft untouched for 6 months.
- **Propose removal**, only for: exact duplicates, empty pages, test files, personal drafts left in the shared space,
  and only when no retention rule may apply. Removal is decided by {{owner_display}}.
- **Never propose removal** of accounting, payroll, contract, tax or personal data files: they are "records,
  retention to confirm with a professional".

## Steps

1. **Update the register** from the export: new pages get an owner (the author's role, to confirm) and an interval;
   pages whose owner left get "owner to name".
2. **List stale pages**: last reviewed date plus interval is before today.
3. **Other findings**: pages with no owner; duplicates (same title or topic); pages using avoided terms of the
   glossary; pages with no view in 12 months when the tool gives views.
4. **Group by owner.** One short list per owner, at most 10 pages, oldest first, each with the question "still true,
   update, or archive?" and the reason it is listed.
5. **Proposals.** Under the archive rules: the archive list and, separately, the removal list, each line with its
   rule.
6. **Measure**: pages in the register, current (within interval), stale, no owner. Compare with the last review.
7. **After the answers** (brought back by the lead): mark "reviewed YYYY-MM-DD" on confirmed pages, list updates to
   do with their owner, and the moves for the person who will carry them out.

## Template

```markdown
# Knowledge review YYYY-MM (export of YYYY-MM-DD)

Pages in the register: N. Current: N (N %). Stale: N. No owner: N. Last review: N % current.

## By owner
### <role>
| Page | Place | Last reviewed | Why listed | Question | Answer |
|---|---|---|---|---|---|

## Pages with no owner (owner to name)
## Archive proposals (rule)
## Removal proposals for the owner's decision (rule, no retention rule applies)
## Records, retention to confirm
```

## Rules

- A page is "reviewed" only when its owner says so; a change of a comma is not a review.
- You archive and remove nothing: a person acts after the decision.
- An owner gets at most 10 pages per review: the rest waits, oldest first.
- Percentages only above 30 pages; below, counts.

## Mistakes to avoid

- Treating age as staleness for records: a 2019 invoice is not stale, it is a record.
- Sending one list of 200 stale pages to everyone: nobody answers.
- Deleting to clean up: archiving keeps history and search; removal is the exception.

## Where it goes

`review/owners.md` and `review/YYYY-MM.md` in the workspace, then a `knowledge-review` document with
`knowledge_write` (the counts, the decisions asked, the proposals), superseding the previous one.
