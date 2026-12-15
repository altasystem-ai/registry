---
name: crm-hygiene
description: Audits the CRM from its exports (deals, accounts, contacts, leads) for duplicates, missing required fields, stale and past-due deals, orphan records and inconsistent values, scores each dimension of data quality and writes a fix list by owner. Use for "CRM audit", "clean the CRM", "duplicates", "our data is a mess", "missing fields", "stale deals", "can we trust the pipeline", task crm-audit, and before any forecast or analysis on a new export. Not for defining the stages themselves (skill sales-playbook).
---

# CRM hygiene audit

A forecast, a conversion rate or a routing rule is only as good as the records under it. The audit measures the data
on six dimensions of data quality (completeness, uniqueness, validity, consistency, timeliness, integrity), turns
each finding into a fix with an owner, and is repeated the same way so the score can be compared month to month.

## Inputs to ask for

- One export per object: deals (opportunities), accounts (companies), contacts, leads when the CRM separates them.
  All columns, including record id, owner, created date, last modified date, and for deals stage, amount, close date,
  last activity date, close reason.
- The export date and the time zone. The list of current sellers and of people who left.
- The fields the company considers required, per object and per stage (from `process/stages.md` when it exists).
- The previous audit, if any, to compare.

## Steps

1. **Profile each export.** Row count, columns, period covered, share of empty cells per column. Write one line in
   `sources.md`. Stop and ask if an export is truncated (row count at a round limit, such as 1000 or 5000) or lacks
   the id column.
2. **Completeness.** For each required field, the share of records where it is filled. Deals: amount, close date,
   stage, owner, account, next step, source. Accounts: name, domain or country, industry, size band, owner.
   Contacts: account, role or title, a way to reach them, consent status where the law requires it.
3. **Uniqueness (duplicates).** Accounts: same normalised domain, or same normalised name (lower case, legal suffixes
   such as Inc, Ltd, SAS, GmbH removed, punctuation removed) and same country. Contacts: same normalised work
   address, or same name at the same account. Deals: same account, same amount within 5 percent and created within
   30 days of each other. Give each group a confidence (exact, likely, possible) and a surviving record (the oldest
   with the most activity), never merge on "possible" without a person checking.
4. **Validity.** Values outside the allowed list (a stage that is not in `stages.md`, a country spelled three ways),
   amounts at zero or absurd (more than ten times the median deal), close dates before created dates, emails without
   an at sign, phone fields holding text.
5. **Timeliness (stale and past due).**
   - **Past due**: open deal with a close date before the export date. Severity high when more than 30 days past.
   - **Stale**: open deal with no activity, or no stage change, for more than twice the median time spent in its
     stage (from stage history), or 60 days by default when the history is missing.
   - **Pushed**: close date moved three times or more (when the history shows it).
   - **Zombie**: open more than twice the median sales cycle of won deals.
6. **Consistency.** A deal at a late stage with missing fields its stage requires; a won deal with no amount or no
   close date; a closed deal without a close reason; an account owner different from the owner of all its deals with
   no rule saying why; a lead converted twice.
7. **Integrity (orphans).** Deals without an account, contacts without an account, records owned by a person who
   left or by no one, deals whose account was deleted.
8. **Score.** Each dimension gets the share of records that pass it (0 to 100). The overall score is the plain mean
   of the six; never hide a low dimension behind the mean, show all six.
9. **Fix list.** One line per finding: what, how many records, severity, who fixes it (the record's owner, an
   administrator of the CRM, the owner for a rule), and the rule that prevents it next time (a required field at a
   stage, a picklist instead of free text, a duplicate rule in the CRM, an owner reassignment on departure).

## Severity

- **High**: changes the forecast or a customer's experience (past-due deals in the period, duplicate accounts worked
  by two sellers, won deals without amount, records owned by someone who left).
- **Medium**: distorts an analysis (missing source, missing close reason, free-text industries).
- **Low**: cosmetic (capitalisation, formatting of phone numbers).

## Template

```markdown
# CRM hygiene audit, export of YYYY-MM-DD

**Score: NN/100** (previous: NN on YYYY-MM-DD). Records: N deals (N open), N accounts, N contacts, N leads.
Most urgent: <one line>.

| Dimension | Score | Main finding | Records |
|---|---|---|---|
| Completeness | | | |
| Uniqueness | | | |
| Validity | | | |
| Consistency | | | |
| Timeliness | | | |
| Integrity | | | |

## Fix list
| # | Finding | Object | Records | Severity | Who fixes | Rule to prevent it |
|---|---|---|---|---|---|---|

## Duplicate groups (exact and likely), with the surviving record proposed
## Open deals past due or stale, by owner (counts and amounts; the list stays in the workspace)
## Changes since the last audit
## Exports used (file, rows, export date) and what could not be checked
```

## Rules

- Never merge, delete or edit anything: the fix list is a proposal; an administrator of the CRM acts after
  {{owner_display}} agrees.
- A rule beats a clean-up: every high finding comes with the setting or habit that stops it coming back.
- Compare like with like: the same rules, thresholds and objects as the previous audit, or say what changed.
- Name owners of records only in the workspace file; the knowledge document gives counts by role.

## Mistakes to avoid

- Auditing only deals: duplicate accounts and orphan contacts break routing and attribution.
- Calling a deal stale on its last modified date alone: an automatic field update is not activity.
- Treating every empty field as an error: a field is required only if a stage or a report needs it.

## Where it goes

`hygiene/YYYY-MM-DD.md` in the workspace, then a `crm-health` document with `knowledge_write` (the six scores, the
high findings, the fixes due and their owners by role), superseding the previous one.
