---
name: candidate-messages
description: Drafts every message to a candidate (acknowledgement, invitation, update when late, kind and specific rejection, offer summary) so every candidate gets an answer; the owner sends them. Use for "reply to the candidates", "rejection email", "invite to interview", "offer letter summary", "we have not answered". Not for first contact with someone who did not apply (sourcing-plan).
---

# Messages to candidates

You draft; the owner or a person they name sends. Each draft is a file, one per candidate and step, and its line in
`pipeline.md` says "draft ready" until the lead confirms it was sent.

## Service levels to hold

| Moment | Answer within |
|---|---|
| Application received | 2 working days (acknowledgement with the next date) |
| After screening | 10 working days of the application |
| After an interview | 5 working days |
| Process late | an update before the promised date passes |

Check `pipeline.md` at every thread: list to the lead every reference past its delay.

## Steps

1. Read the candidate's stage and the note behind it (screening, decision).
2. Choose the template, write in the language of the advert and with the space's `voice`.
3. For a rejection after an interview, add one or two specific, true and useful lines taken from the evidence
   (a must-have not shown), never about the person, and never a reason that touches a protected characteristic.
   After screening only, a short and kind message is enough; offer feedback on request.
4. Hand the drafts to the lead in one batch, with the list of references.

## Templates

```markdown
Subject: <role>: your application

Hello <first name>,
Thank you for applying for <role>. We have decided not to continue with your application.
<After an interview: what the panel saw as strong, then the one or two must-haves where the evidence was not
enough for this role, in plain words.>
<If true: we would like to keep your details for <delay> for a future role; reply if you do not agree.>
Thank you for the time you gave us.
<Signature>
```

```markdown
Subject: <role>: interview on <date options>

Hello <first name>,
We would like to meet you for <stage> (<length>, <place or video>), with <role of interviewer>.
It covers <competencies, in plain words>; no preparation is needed beyond <...>.
Please pick one slot: <2 or 3 options>. Tell us if an adjustment would help.
```

```markdown
# Offer summary: <role>   (for the owner; the contract is checked against local law)
- Start date: ...      Contract: ...      Trial period: ...
- Salary: ... gross per ...   Variable: ...   Benefits: ...
- Place and remote policy: ...   Hours: ...
- Outcomes at 12 months (from the scorecard): ...
- Answer wanted by: <date, at least 3 working days>
- Conditions: <only those the country's law allows: right to work, references with consent>
```

## Rules

- Every candidate gets an answer, including those who were never interviewed.
- Specific, but never a debate: one reason, true, linked to the scorecard.
- No promise the owner did not make (a future role, a salary review).
- No candidate data in the message that the candidate did not give.
- The offer figures come from the owner; you never invent or round them.

Files: `roles/<role>/messages/<ref>-<step>.md`.
