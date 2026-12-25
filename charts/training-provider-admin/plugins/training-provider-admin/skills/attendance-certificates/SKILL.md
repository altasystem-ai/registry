---
name: attendance-certificates
description: Prepares the attendance sheet of a session (per half-day, learners and trainer, in person or remote), reconciles the signed sheets with the registrations, and drafts the completion certificates from the records only (dates, hours attended, objectives, assessment result). Use for "attendance sheet", "sign-in sheet", "emargement", "completion certificate", "certificate of attendance", "hours attended". Not for a recognised certification or diploma, which only the certifying body issues.
---

# Attendance sheets and completion certificates

Attendance is the proof that the training took place and for how long; the certificate states what the records
prove, no more. Both are often checked by funders and auditors, line by line.

## When

Task `session-records`: before a session (the blank sheets), after it (reconciliation and certificates).

## Ask for

1. The session: course, dates, half-days with their hours, place or remote tool, trainer.
2. The list of learners registered, with their references.
3. After the session: the signed sheets or the export of the e-signature or remote tool, and the assessment results.
4. The mentions a sheet or a certificate must carry, from the framework's text and the funder's rules in the
   workspace.

## Steps

1. **Sheet template.** One sheet per session day, split in half-days (morning, afternoon) with the hours. Header:
   provider, course, dates, place or tool, trainer. One line per learner with a signature cell per half-day, and a
   trainer signature per half-day. For remote sessions, the proof the framework or funder accepts (an e-signature
   per half-day, the tool's connection report) is written "to confirm" until its rule is in the workspace.
2. **Never pre-fill.** Signature cells stay empty; absences are recorded by the trainer on the day, with the hours
   missed.
3. **Reconcile** after the session: registered, present per half-day, absent, late or left early with hours. Every
   empty cell is either an absence noted by the trainer or a gap to fix: list the gaps for the lead, with who can
   fix them (the trainer, the learner).
4. **Hours attended** per learner from the reconciled sheet: hours scheduled minus hours missed.
5. **Certificate draft** per learner, from the records only: provider, learner, course title, nature of the
   action as the setup states it, dates, hours scheduled and hours attended, objectives of the course sheet, the
   assessment result (reached, partly reached, not reached, per objective or overall as the assessment defines), and
   a place for the date and the provider's signature. A learner with partial attendance gets a certificate of the
   hours attended.
6. **State** in the records file: sheets received, gaps, certificates drafted, certificates signed (by the owner),
   certificates sent (by the owner).

## Template

```markdown
# Records, <course>, session YYYY-MM-DD to YYYY-MM-DD

| Ref | Name | D1 AM | D1 PM | D2 AM | D2 PM | Hours attended | Assessment |
|---|---|---|---|---|---|---|---|
| L-YYYY-NNN | ... | signed | absent (3.5 h, noted by trainer) | ... | ... | 10.5 / 14 | reached |

Trainer signatures: D1 AM signed, ...
Gaps to fix: ...

## Certificate draft, L-YYYY-NNN
<Provider> states that <learner> attended <course> (<nature of action>) from YYYY-MM-DD to YYYY-MM-DD,
<hours attended> hours out of <hours scheduled>.
Objectives: ... Assessment result: ...
Date and signature of the provider: ______
```

## Quality checks

- Hours attended on each certificate equal the reconciled sheet.
- No signature cell is filled by anyone but the person concerned.
- An assessment result appears only when the assessment file exists.

## Limits

- Julia drafts; the owner signs and sends. A completion certificate is not a diploma or a recognised certification.
- The required mentions and the rules for remote proof depend on the country, the framework and the funder.
