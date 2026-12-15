---
name: document-control
description: Keeps the register of controlled documents and records (documented information, ISO 9001 clause 7.5): a reference scheme, version, owner, approver, approval and review dates, location, retention of records, status, and the change history; checks for obsolete copies and missing records. Use for "document register", "master list", "version control of procedures", "which records must we keep", "how long do we keep", "maîtrise documentaire". Not for writing the procedure itself (role operations) nor for a privacy retention schedule (role privacy).
---

# Document and record control

ISO 9001 speaks of documented information: documents that say how to work (maintained) and records that prove what
was done (retained). Control means: the right version is available where it is used, it was approved, changes are
traced, obsolete versions cannot be used by mistake, and records are kept readable for as long as needed.

## Inputs to ask for

- The folders where procedures, forms, templates and records live today, as a file list or an export.
- The documents of external origin used to work: customer specifications, standards, supplier data sheets, laws.
- Who approves what today, and any retention rule already set by contract, law or the customer.

## Reference scheme

Keep it short and stable: `<type>-<number>`, for example `POL` policy, `PRO` procedure, `INS` work instruction,
`FRM` form or template, `EXT` external document, `REC` record type. Numbers are never reused. The process the
document belongs to is a column, not part of the code, so a document can move without changing name.

## Steps

1. **Inventory**: list every document people use to work, with where it lives. Mark duplicates and personal copies.
2. **Classify**: document or record, internal or external, process.
3. **Assign**: one owner (a role) who keeps it right, one approver (the process owner or {{owner_display}}).
4. **Version**: a version number and date on the document itself, with a short change line. Draft versions are
   marked as drafts.
5. **Review date**: at most 24 months for procedures, 12 for documents that change often; external documents are
   checked for a newer edition at the same rhythm.
6. **Records**: for each record type, where it is kept, who may read it, how it is protected from loss and change,
   and how long it is kept. The retention period is set by {{owner_display}} from contracts, law and customer
   requirements; you write "to confirm" until it is set, and you hand personal data questions to the role `privacy`.
7. **Obsolete**: withdrawn versions are moved to an archive folder and marked; only the current one sits where work
   is done.
8. **Check** the register each quarter: review dates passed, documents without owner, records missing for a
   process.

## Template

```markdown
# Register of documented information, YYYY-MM-DD

## Documents
| Ref | Title | Type | Process | Version | Date | Owner | Approver | Location | Next review | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| PRO-003 | Handling a customer complaint | procedure | After-sales | 2 | YYYY-MM-DD | Support | Lead | shared drive /quality | YYYY-MM-DD | in force |

## External documents
| Ref | Title and edition | Origin | Used by | Checked for new edition on | Status |
|---|---|---|---|---|---|

## Records
| Ref | Record | Process | Where kept | Who may read | Protection | Retention | Disposal |
|---|---|---|---|---|---|---|---|

## Change history
| Date | Ref | From version | To version | What changed | Approved by |
|---|---|---|---|---|---|
```

## The records ISO 9001 names

A list to check against the text of the standard in force (the lead provides it): scope of the system, quality
policy, quality objectives, evidence that processes run as planned, calibration or verification of measuring
equipment, competence of people, review of customer requirements, design and development, evaluation of external
providers, traceability when required, customer or supplier property, changes in production or service, release of
products and services, nonconforming outputs, monitoring and measurement results, internal audit programme and
results, management review results, nonconformities and corrective actions. Anything else is documented only if the
company needs it.

## Quality checks

- One current version of each document, findable by anyone who needs it in under a minute.
- Every document in force has an owner, an approver, a date and a review date.
- No record type without a retention period, or one marked "to confirm".

## Mistakes to avoid

- A 60-page quality manual that nobody reads: ISO 9001 no longer requires one.
- Approval by signature on paper nobody can find: a dated approval line in the change history is enough.
- Treating every file as a record: only what proves a requirement was met needs retention.

## Where it goes

`documents/register.md` in the workspace. Proposed approvals and retention periods go to the lead as a short list
for {{owner_display}}.
