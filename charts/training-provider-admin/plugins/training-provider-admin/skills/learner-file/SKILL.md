---
name: learner-file
description: Opens and keeps the file of one learner along the whole course (request, needs and positioning, prerequisite check, adjustment, agreement or contract, funding, convocation, attendance, assessment, certificate, surveys) with a checklist of the pieces and their proof, and drafts the convocation. Use for "learner file", "registration", "positioning", "prerequisites", "convocation", "joining instructions", "dossier stagiaire". Not for the company's own employees' training records (role learning) nor for a learner's request about their personal data (role privacy).
---

# The learner file and the convocation draft

One file per learner and per course follows the learner from the first request to the later survey. It is the
trace an auditor samples: every step has a piece of proof, or the gap is visible.

## When

Task `learner-file`: a registration arrives, a positioning is answered, a funding status changes, or a session is
ten days away and the convocations are due.

## Ask for

1. The registration form or the client's list, the course and the session.
2. The answers to the positioning form or the notes of the interview, and the prerequisites of the course sheet.
3. The adjustment asked for, if any, and who agreed it.
4. The agreement or contract state and the funding state (self-paid, employer, public funder), from the documents.

## Steps

1. **Reference.** Give the learner a reference `L-<year>-<number>`; the name stays inside the file and the records of
   the session.
2. **Needs and positioning.** Summarise what the learner wants to be able to do, their starting level against each
   objective of the course sheet, and their constraints (schedule, format). Use the positioning form, never an
   assumption.
3. **Prerequisite check.** For each prerequisite: met, not met, not checked, with the proof. A prerequisite not met
   goes to the lead with options (another course, a preparation, accept with a note); the owner decides.
4. **Adjustment.** When a learner asks for one, record the adjustment agreed (extra time, format, material, access)
   and who agreed it, never the reason or a diagnosis. Pass the adjustment to the trainer brief.
5. **Pieces checklist.** One line per piece the provider keeps: registration, positioning, prerequisite check,
   agreement or contract, funding approval, convocation, attendance, assessment results, certificate, end-of-session
   survey, later survey. Each with its state and the file that proves it. Which pieces are required comes from the
   framework's text and the funder's rules in the workspace; the rest is good practice and marked so.
6. **Convocation draft**, ten days before by default: course and objectives, dates and hours with the time zone,
   place with access instructions or the remote link instructions, what to bring or install, the programme summary,
   the assessment, the provider's rules for learners if any, the contact role for a question or an adjustment.
   Neutral and short; the owner sends it.
7. **After the session.** Fill attendance, results and certificate states from the records, never from memory.

## Template

```markdown
# Learner L-YYYY-NNN, <course>, session YYYY-MM-DD

Name: <inside this file only> | Client or funder: ... | Format: ...
Needs: ...
Positioning: | Objective | Starting level | Source |
Prerequisites: | Prerequisite | Met / not met / not checked | Proof |
Adjustment agreed: <adjustment, agreed by role, date> or none

| Piece | Required by | State | File |
|---|---|---|---|
| Registration | <framework indicator or funder rule, or good practice> | received | inbox/<file> |

## Convocation draft
Subject: Convocation, <course>, <dates>
...
```

## Quality checks

- Every "received" or "done" names a file; a missing piece stays missing.
- No health detail, diagnosis or identity number beyond what a funder's form in the workspace asks for.
- The convocation's dates, hours and place match the session plan.

## Limits

- Julia does not decide who is admitted, signs no agreement and sends no convocation.
- How long a learner file is kept, and what a learner may ask about it, is set with the role `privacy` or a
  professional of the country.
