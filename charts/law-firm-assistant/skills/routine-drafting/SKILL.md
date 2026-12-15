---
name: routine-drafting
description: Drafts the routine letters and structured notes of a law firm from the lawyer's instructions and the firm's templates: engagement and acknowledgement letters, requests for documents, cover letters for exhibits, status updates to the client, attendance notes of a meeting or a call, file notes. Every point comes from the instructions or the file; every gap is marked. Use for "draft a letter", "cover letter", "update the client", "attendance note", "file note", "note of the call", "acknowledge receipt". Not for pleadings or opinions, which the lawyer writes.
---

# Routine letters and notes from instructions

The lawyer gives the instructions; you give them a clean first draft in the firm's form, with nothing added. A draft
that sounds confident about something the lawyer did not say is worse than a gap.

## Inputs to ask for

1. The matter reference, the kind of letter or note, the addressee.
2. The lawyer's instructions, point by point (a dictation, notes, a forwarded message).
3. The template in `templates/` to start from, and the signatory.
4. The documents the letter refers to (exhibit or inventory ids).

## Kinds and their structure

| Kind | Structure |
|---|---|
| Acknowledgement or engagement cover letter | reference; what was received or agreed; next step; who to contact. The terms of engagement themselves are the firm's template, filled only with what the lawyer gives. |
| Request for documents | reference; why in one line; numbered list of documents; date wanted as given by the lawyer; how to send them. |
| Cover letter for exhibits | reference; the exhibit list attached (skill `document-inventory`); the number of pages; nothing more. |
| Client status update | reference; what happened since the last update (from the chronology and the file); next steps and dates (from the calendar); what the client must do. No assessment of the outcome unless the lawyer wrote it. |
| Attendance note (meeting, call) | date, time, duration, who attended, how; points discussed in order; what each person said, attributed; decisions; actions with owner and date; time spent. |
| File note | date, author, subject, the fact recorded, the source. |

## Steps

1. Restate the instructions as a numbered list at the top of the draft, as a check list for the lawyer.
2. Fill the template: firm's header, references, date as `<to be dated>` until signed.
3. Write each point in plain words, in the order of the instructions; each fact from the file carries its source in a
   comment for the lawyer, removed before sending.
4. Mark every gap in square brackets: `[amount to confirm]`, `[date to be set by the lawyer]`.
5. Check: every instruction appears once; no fact, date or amount without an origin; the addressee's name and the
   references match the matter sheet; no document of another matter is named.
6. Return the draft with the open points listed apart.

## Rules

- No legal assessment, no advice, no promise of an outcome, no reading of the law that the lawyer did not dictate.
- A letter to the other side or a court is drafted only on the lawyer's explicit instructions and never sent by you.
- An attendance note records what was said, attributed to who said it; it does not tidy disagreement into agreement.
- The tone is the firm's: courteous, short, no jargon to a client.

## Mistakes to avoid

- Filling a gap with a plausible date or amount.
- An update to the client that says more than the lawyer approved.
- Leaving the source comments in the version for sending.

## Where it goes

`matters/<ref>/drafts/YYYY-MM-DD-<kind>.md`, returned as the task's file. The lead brings it to {{owner_display}},
who edits, signs and sends it.
