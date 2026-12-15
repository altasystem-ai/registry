---
name: brief-intake
description: Turns a client's brief, an e-mail or the notes of a call into a brief-back (objective, audience, single message, deliverables, mandatories, constraints, success measures, inputs owed by the client, open questions, who approves) that the client confirms before any estimate. Use for "new brief", "the client wants", "brief-back", "reformulate the brief", "kickoff", "what did they ask for", "is the brief complete". Not for the price and the hours (skill scope-estimate) nor for a request on top of a signed scope (skill scope-change).
---

# From client brief to brief-back

A brief-back is the agency's restatement of what the client asked, in the agency's words, sent for confirmation
before a single hour is estimated. It finds the gaps while they cost nothing. The structure follows the usual
agency brief (objective, audience, proposition, mandatories, measures) and the "jobs" a deliverable must do.

## Inputs to ask for

- The client's brief as written, or the notes of the call (who was there, the date).
- What exists already: brand or style guide, earlier campaigns, the current site, figures the client tracks.
- The deadline and the budget if the client gave them; the engagement it belongs to (retainer, project, new).

## Steps

1. **Read twice, then separate** what the client said (quote it), what the agency infers (mark "inferred"), and what
   nobody said (an open question).
2. **The business objective**: one sentence that ends with a measure ("increase qualified demo requests from the site
   by a third by June"). A deliverable ("a new landing page") is not an objective; ask what it is for.
3. **The audience**: who must act or think differently, what they believe today, what should change.
4. **The single message or proposition**: one sentence. If the brief carries three, write them and ask which comes
   first.
5. **Deliverables**: a list with format, size, language versions and quantity. Anything vague ("social content")
   becomes a question with two concrete options.
6. **Mandatories and constraints**: brand rules, legal lines, channels, technical platform, accessibility level,
   approval steps, dates that cannot move.
7. **Success measures**: how the client will judge the work, and where the figure will come from.
8. **Inputs owed by the client**, each with a date: content, access to accounts, product facts, images, approvals.
   A late input moves the deadline; write it now.
9. **Responsibilities**: a short table, who is responsible, who approves, who is consulted (a RACI kept to the
   lines that matter), with a single approver on the client side.
10. **Grade the brief**: complete (estimate can start), usable with assumptions (estimate with the assumptions
    written), or not usable (questions first).

## Template

```markdown
# Brief-back: <client>, <engagement>  (YYYY-MM-DD, from <source file>)
**State.** Usable with assumptions: 4 open questions, 2 of them block the estimate.
## Objective
<one sentence with a measure>   (said / inferred)
## Audience
<who, what they think now, what should change>
## Single message
<one sentence>
## Deliverables
| # | Deliverable | Format and versions | Quantity | Said or inferred |
|---|---|---|---|---|
## Mandatories and constraints
## Success measures and their source
## Inputs owed by the client
| Input | Needed by | Blocks |
|---|---|---|
## Who does what
| Step | Responsible | Approves | Consulted |
|---|---|---|---|
## Open questions (blocking first)
1. <question>, why it matters, two options if possible
```

## Quality checks

- Every line of the brief-back traces to a quote of the source, or is marked inferred.
- No price, no hours and no promise of a date in a brief-back: those come with the estimate.
- Ten questions are too many: keep the ones that change the work or the price, at most six.
- One approver per client. Two approvers who disagree is the first cause of rework; ask who decides.

## Limits

The brief-back is a draft for {{owner_display}}; the lead brings it to the client only after the owner has read it.
It is written in `clients/<client>/brief-YYYY-MM-DD.md`; once confirmed, it becomes the base of the skill
`scope-estimate`.
