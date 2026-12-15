---
name: submission-checklist
description: Builds the submission checklist of a tender from its rules (application documents, administrative certificates with their validity, the offer's documents, signatures, file names and formats, the platform, the deadline with its time zone), keeps the register of the company's certificates and their expiry dates, and runs the final check before the person named submits. Use for "submission checklist", "what documents are required", "pièces administratives", "DC1 DC2 DUME", "is the bid complete", "deadline of the tender", "certificates to renew", task submission. Never submits and never signs.
---

# Administrative documents and the submission checklist

A missing or expired document can exclude an offer before anyone reads it. Some buyers allow a missing application
document to be completed on request, others do not, and the offer itself can rarely be completed after the deadline.
The checklist is built from this tender's rules, never from the last one.

## Inputs to ask for

- The rules of the tender: the list of documents for the application and for the offer, the signature required,
  the platform, the deadline with its time and time zone, the rules on file names, formats and sizes.
- The register of the company's certificates (`library/certificates.md`) and the documents themselves when the
  rules require them with the offer.
- For a group of companies or a subcontractor: the same documents for each member, and the group agreement.

Typical documents, to be replaced by the list of this tender (names differ by country). In a French public tender,
for example: the application letter and the group declaration (DC1), the bidder's declaration (DC2) or the European
single procurement document (DUME), the declaration of subcontracting (DC4) when needed, the tax and social security
certificates, the company registration extract, the insurance certificates, the declaration on the honour of no
exclusion ground, the deed of commitment, the price forms, the technical proposal and its annexes. In a private RFP:
the cover letter, the signed forms, the insurance and registration proofs, the offer documents, the signed
confidentiality agreement if asked.

## Steps

1. **List** from the rules every document asked, for the application and for the offer, for the company and for
   each member of a group or subcontractor. Note for each: original form or free form, signed or not, by whom.
2. **Validity**: for each certificate, the date it was issued and the date it expires, against the deadline and the
   likely date of award. A certificate expiring before the award is renewed in advance.
3. **Owners and dates**: who provides each document and by which date of the back-planning.
4. **Signature**: what must be signed, with which kind of electronic signature the rules ask, and by whom (a person
   with authority to bind the company, or a delegation of authority to attach). Plan the signatures two working
   days before the deadline.
5. **Files**: names, formats, size limits, folder structure as the rules say; one final file per document, no draft
   version in the folder submitted.
6. **Platform**: the person who submits has an account that works, has tested an upload, and knows that a large
   upload takes time. Plan the submission at least one working day before the deadline; a late file is refused,
   whatever the cause.
7. **Final check**, the day before: every line ticked, every file opened once, the matrix at "checked", the pricing
   check "ready", the same company name, identification number and totals everywhere.
8. **After submission**: ask the lead for the receipt of submission and file it; note the validity of the offer
   (the date until which the company is bound).

## Template

```markdown
# Submission checklist: <buyer>, ref <ref>
Deadline: YYYY-MM-DD HH:MM (time zone). Platform: <name>. Submission planned: YYYY-MM-DD by <role>.
Signature: <kind>, by <role>. Offer valid until: <date or "N days after the deadline">.

| # | Document | Required by (doc, art.) | Form | Signed by | Provided by | Due | Valid until | Status |
|---|---|---|---|---|---|---|---|---|

Status: missing, requested, received, checked, signed, in the final folder.

## Blocking points
1. ...

## Final check (day before)
- [ ] every document in the final folder, opened once
- [ ] names and formats as required, sizes under the limit
- [ ] matrix all "checked", pricing check "ready"
- [ ] same company name, number and totals in all documents
- [ ] signatures valid
- [ ] receipt of submission filed (after)
```

## The certificate register

`library/certificates.md`: one line per certificate (kind, issued on, expires on, where it is kept, who renews it).
Each month, list what expires within 60 days and ask the lead for renewals. The register holds dates, never the
content of the certificates, and never anything that grants access to an administration account.

## Rules

- The agent never submits, never signs and never uses an account on a platform: the person named in the setup does.
- A document is "checked" only when its content was read against the requirement, not when the file exists.
- When the rules are unclear on a document, it is a question for the buyer (skill `buyer-questions`) before the
  question deadline, not a guess.

## Mistakes to avoid

- A certificate valid at the deadline but expired at the award.
- A signature by a person without authority, or a signature on a scanned page when an electronic signature is asked.
- Submitting in the last hour.

## Where it goes

`tenders/<ref>/submission.md` and `library/certificates.md`. The checklist goes to the lead; {{owner_display}} or the
named person signs and submits.
