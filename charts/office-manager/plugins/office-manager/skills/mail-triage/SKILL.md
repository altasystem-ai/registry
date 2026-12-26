---
name: mail-triage
description: Triages incoming mail and administrative documents (letters, scans, notices from tax and social bodies, insurers, landlord, utilities, courts, registered letters, invoices on paper) into a register with type, deadline, owner and status, extracts the deadline and the action of each, and writes the list of what is due. Use for "sort the mail", "what is this letter", "administrative deadline", "registered letter", "courrier", "échéance", "relance". Not for paying invoices or booking them (the finance role), nor for the owner's own e-mail inbox (the assistant role).
---

# Incoming mail and administrative documents

Paper and official letters carry deadlines that cost money when missed. Each document gets a line, a deadline, an
owner and a status the day it arrives.

## Inputs to ask for

- The scans or photos of the documents, or the export of the scanning service, with the date of arrival (the date on
  the envelope or of the registered-letter receipt when it matters).
- Who is in charge of what (`office-setup`, and the roles of the space).

## Steps

1. **Register** each document on arrival: number, date received, sender, type, subject in a few words, file name.
2. **Classify** into one type: to pay (invoice, contribution, tax), to answer (request, formal notice, survey from a
   public body), to sign or return (contract, form), to file (statement, certificate, receipt), to watch (renewal
   notice, price change, notice of works). One document may be "to pay" and "to answer".
3. **Find the deadline**: the date written in the document, or the period it states counted from the date it gives
   (date of the letter, of receipt, of notification). Write the computation: "30 days from receipt on 2026-03-02 =
   2026-04-01, as written in paragraph 3". When the start of the period is unclear, take the earliest reading and
   mark it "to confirm".
4. **Owner**: a role, not a name: `bookkeeping` for supplier invoices to check and pay when the space has it,
   `finance` for other payments and tax, `people` for staff matters, the lead for legal or
   formal notices, `office` for the premises and providers.
5. **Priority**: urgent (deadline within 7 days, or any formal notice, court or authority letter), soon (within 30
   days), routine. Urgent lines open the answer to the thread.
6. **Draft** a reply when asked and when the matter is routine (a change of address, a request for a missing
   document, a contest of a duplicate invoice). A formal notice, a tax adjustment, a claim or anything from a court
   gets no draft: it goes to the lead for a professional.
7. **Follow up**: each week, the open lines by deadline; closed lines keep the date and how they were closed.

## Template

```markdown
# Mail register, updated YYYY-MM-DD

Urgent: <n>. Due within 30 days: <n>. Next deadline: <subject>, YYYY-MM-DD (<owner>).

| # | Received | Sender | Type | Subject | Deadline (how computed) | Owner | Priority | Status | File |
|---|---|---|---|---|---|---|---|---|---|

## Handed to a professional (through the lead)
## Closed this month
```

## Quality checks

- Every deadline shows its source and computation; no deadline is guessed.
- A registered letter or an official notice is never "routine".
- Amounts and references are copied exactly; bank details are not copied, the line says "bank details in the file".

## Mistakes to avoid

- Counting from the day the scan was made instead of the date the document gives.
- Filing a renewal notice without updating the contracts register (skill `premises-contracts`).
- Paying twice: an invoice already in the finance export is marked as such.

## Where it goes

`mail/register.md`, and the knowledge document `admin-deadlines` each month with the open deadlines and their owners.
Payments go to the role `finance` through a thread with the file named.
