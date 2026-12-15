---
name: supporting-documents
description: Keeps the checklist of every document an application needs (forms, annexes, certificates of tax and social standing, statutes and registration extract, accounts, bank details, letters of partners and co-funders, signed declarations, CVs, quotes), each with its form, validity, signer and status, keeps the register of the structure's standing documents and their expiry dates, and runs the final check before the named person submits. Use for "documents checklist", "annexes", "supporting documents", "what is missing", "ready to submit", "pièces justificatives", "liste des annexes", "dépôt du dossier". Not for the content of the narrative (skill project-narrative).
---

# Supporting documents checklist

A strong project loses when one annex is missing, unsigned, out of date or in the wrong format. The checklist turns the
call's list into lines that are either done or not, and the register keeps the documents that are asked again and
again.

## Inputs to ask for

- The call text and its section on the content of the application, the portal or the address named by the funder,
  the formats and sizes accepted, the deadline with its time and time zone, the signature rules.
- The register of standing documents (`library/standing-documents.md`) and the current certificates.
- Who signs (setup block `grants-setup`), and the partners and co-funders who must send a letter.

## Steps

1. **List** every document the call asks for, quoted with its section, including those mentioned only in an annex or
   in the FAQ. Add the documents the form requires implicitly (a signed declaration on honour, a mandate of the
   signer, a partnership agreement).
2. **Describe** each: required form (funder's template or free), format and size, language, signer and kind of
   signature, maximum age (for example "less than three months" as the text says), who provides it, status
   (missing, asked, received, checked, signed).
3. **Ask early**: documents that depend on others (letters of partners, co-funders, a certificate from an
   administration, a bank's letter) are asked at least three weeks before the deadline, with a draft letter when the
   partner wants one; the lead sends the requests.
4. **Check each received document**: right structure name and registration number, right project title and amount,
   dated and signed as required, within its validity on the submission date (not only today), readable, in the
   format asked.
5. **Final check**, two working days before the deadline:
   - every line received and checked;
   - same project title, amounts, dates and partners in every document;
   - files named as the funder asks, sizes within limits;
   - the person who submits has access to the portal and knows the time zone of the deadline;
   - a copy of the whole file as submitted is planned in the workspace.
6. **After submission**: record the date, the time, the reference given by the portal and the proof of receipt (the
   lead drops it), and move the call to "submitted" in the calendar.

## The register of standing documents

```markdown
| Document | Issued by | Date | Valid until | File (name only) | Asked by (calls) |
|---|---|---|---|---|---|
| Certificate of tax standing | <administration> | YYYY-MM-DD | YYYY-MM-DD | inbox/... | <call> |
```

Typical lines: statutes and registration extract, list of directors or board, last approved accounts and annual
report, certificates of tax and social standing, bank details, insurance certificate, the signer's mandate, the
declaration of aid received over the period the funders ask. The register holds dates and file names, never the
content of an identity document or of bank access.

## Template

```markdown
# Documents: <call>, deadline YYYY-MM-DD HH:MM (time zone), portal <name as written>

Ready: n of N. Missing: n. Expiring before the deadline: n. Days left: n.

| # | Document (as written) | Section | Form / format | Signer | Valid until | Provided by | Status |

## Requests to send (drafts, the lead sends)
## Final check (date, by whom)
## Submission record: date, time, reference, proof of receipt
```

## Rules

- A document expiring between today and the submission date counts as missing.
- No document is signed or submitted by you; you say who signs and when, and the setup names who submits.
- A document that contains sign-in details or a full bank access is not copied: you note it and ask the lead to
  remove it.

## Mistakes to avoid

- Waiting for the narrative to be final before asking for partners' letters.
- A letter of support that names another project title or another amount.
- Submitting in the last hour on a slow portal.

## Where it goes

`calls/<call>/documents.md` and `library/standing-documents.md` in the workspace, and the count of missing documents
in the `grant-applications` document with `knowledge_write`.
