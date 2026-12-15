---
name: delivery-handover
description: Writes the technical handover file of a won deal for the people who will deliver it, the scope as signed, every requirement with its fit and status, the solution design, the proof-of-concept results, every technical commitment made in demos, answers and meetings with its exact words and source, the assumptions and what the buyer must provide, the open questions, the risks, the people by role and the first steps; checks what was promised against what is documented and signed, and prepares the internal and the buyer handover meetings. Use for "hand over to delivery", "handover to implementation", "kickoff with the project team", "what did we promise", "transition to delivery", "sales to delivery handoff", task handover. Not for the commercial handover to customer success (role sales) nor for running the project after it (role project).
---

# The handover file to delivery

After the signature, the people who deliver inherit every word said during the sale. The handover gives them, in
one file, what was sold, what was promised, what is assumed and what is still open, so that the buyer does not have
to explain it all again and delivery does not discover a promise in month two.

## Inputs to ask for

- The signed proposal or order and its annexes (scope, options, services included), from `sales`.
- The commercial handover written by `sales` for the success role, if any.
- The deal's technical files: discovery notes, requirements register, demo debriefs, proof plan and results, the
  technical answers sent, the solution design, the objections file.
- Who will deliver (role `project`, or the person named by the lead), and the target start date.

## Steps

1. **Scope as signed.** Copy the scope, the modules and the services from the signed documents, with their
   references. What is not in them is not in scope, whatever was discussed; such items go to step 4.
2. **Commitments register.** Read every file of the deal and list each technical statement given to the buyer:
   what was said or written, where (demo, answer Q<nn>, design section, meeting date), by whom (role), and its
   status: in the signed scope, standard product behaviour, or outside the scope.
3. **Requirements.** The register with its final fit and status. For each must: how it is met (configuration,
   integration, workaround) and its source. For each gap: what the buyer was told and what was agreed.
4. **Promised versus documented and signed.** Flag every commitment that is outside the signed scope, beyond the
   documentation, or a roadmap statement. Each flag goes to the lead with options (deliver it as a change, clarify
   with the buyer, accept the cost); {{owner_display}} decides.
5. **Assumptions and buyer's part.** What the buyer must provide and by when: people by role, access to systems,
   data and its quality, decisions, test time. These are the first risks of the project.
6. **Open questions and risks.** Each with an owner and a date; the risks seen in the sale (a doubtful integration,
   a sceptical team, a hard date), with what was done to reduce them.
7. **People by role.** The buyer's sponsor, technical lead, users' lead, security reviewer, and their concerns as
   heard; the company's side. No personal contact details in the knowledge document; they stay in the deal file.
8. **First steps.** The first two weeks as seen from the sale: kickoff, access requests, environment, first
   configuration, first check with the buyer. Delivery owns the plan; this is a starting point.
9. **Meetings.** An internal handover meeting (sales, presales, delivery: one hour, the file read before) and the
   agenda of the buyer kickoff, where the success measures from discovery are restated and confirmed.

## Template

```markdown
# Handover to delivery: <company>  (YYYY-MM-DD, signed YYYY-MM-DD, ref <order>)
**State.** Scope <one line>. Musts: N met, N by workaround, N gaps agreed. Commitments outside scope: N (to decide).
Start target: YYYY-MM-DD. Delivered by: <role>.

## 1. Scope as signed (ref)
## 2. Success measures (buyer's words, from discovery)
## 3. Requirements and how they are met
| R-id | Requirement | Priority | Fit | How met (source) | Status |
## 4. Commitments register
| # | Commitment (exact words) | Where and when | By (role) | Status | Decision needed |
## 5. Solution design summary (link to the note, decisions D-..)
## 6. Proof of concept: criteria and results
## 7. What the buyer provides, and by when
## 8. Open questions (owner, date)
## 9. Risks seen during the sale
## 10. People by role and their concerns
## 11. First two weeks, as seen from the sale
## 12. Agendas: internal handover, buyer kickoff
```

## Quality checks

- Every commitment has its source; delivery can find the exact words.
- No line says "agreed" for anything the owner did not approve.
- The file matches the signed documents; where it differs, the signed documents win and the difference is flagged.
- Someone from delivery who was in no meeting can run the kickoff from it.

## Mistakes to avoid

- A handover by meeting only, with nothing written.
- Leaving out the gaps and workarounds to keep the mood good.
- Handing over weeks after the signature: within two working days is the aim, as `sales` does for its own.

## Where it goes

`deals/<company>/handover.md`, and the knowledge document `delivery-handover`. A thread to `project` (or the lead)
with the file. Items for the owner's decision go to the lead in the same thread.
