---
name: technical-objections
description: Prepares the answer to a technical objection raised by a buyer (it does not integrate with, it will not scale, it is not secure enough, it is too hard to run, the competitor does it better, we could build it ourselves) by listening, acknowledging, exploring what lies under it and responding with evidence; classifies the objection (misunderstanding, real gap, risk or fear, condition, smoke screen), gives the evidence, the workaround or the honest no, the question to ask back, and counts the gaps heard for the product team. Use for "they say it cannot", "technical objection", "pushback from their IT", "their architect says", "concern about scale", "build versus buy", task objection. Not for price, discount or terms (role sales) nor for the company's security controls (role security).
---

# Technical objection handling

A technical objection is a buyer telling what still blocks the decision. Most are a missing fact, some are a real
gap, some hide another concern. The answer is never stronger than the evidence, and a real gap is said plainly:
trust lost on one answer is lost on every other.

## Inputs to ask for

- The objection in the buyer's exact words, who said it (role), when, in which meeting or document.
- What was already answered, and the deal's requirements register and solution design.
- The documentation that bears on it; the battlecard if a competitor is named.

## The method: listen, acknowledge, explore, respond

1. **Listen.** Write the objection exactly as said. Do not answer the objection one expected.
2. **Acknowledge.** One line that shows the concern is understood and legitimate, without agreeing to the claim.
3. **Explore.** The questions to ask back before answering: what happened that makes them think so, which
   requirement it touches, what "enough" means in figures, who else shares the concern. Many objections change
   shape here.
4. **Classify.**
   - **Misunderstanding**: the product does it; the buyer lacks the fact. Answer with the source.
   - **Real gap**: the product does not do it. Say so, then the workaround and its cost, or the partner, or the
     honest "not for this need". Never a roadmap date without the owner.
   - **Risk or fear**: it works, but the buyer fears failure (scale, migration, adoption). Answer with evidence of
     reduction: the documented limits, a reference from the block `material`, a proof of concept with a criterion.
   - **Condition**: a hard constraint (hosting, a standard, a language). Check it against the documentation; it is
     met or it is a gap.
   - **Smoke screen**: the technical words hide a commercial or political concern (budget, a sponsor who prefers a
     competitor, timing). Say so to `sales` in the note; the answer is theirs.
5. **Respond.** A short spoken answer (three to five sentences), the evidence to send after, and the check question
   ("does that answer the concern for your team?").

## Common objections and where the evidence is

| Objection | First question back | Evidence to look for |
|---|---|---|
| It does not integrate with X | Which data, which direction, how often? | interface reference, documented connectors, file formats |
| It will not scale | Which volume, at what peak, measured how? | documented limits, proof criterion |
| It is not secure enough | Which requirement or standard? | product security features as documented; company controls via `security` |
| Too hard to run for our team | Who would run it, with which skills? | admin guide, support terms, delivery services in the offer |
| We can build it ourselves | What would it cost to build and keep? | total effort of build and maintenance compared, as questions, never as invented figures |
| The competitor does it better | Better on which point, for which need? | battlecard, the buyer's own requirement |

## Template of the note

```markdown
# Objection: <company>, YYYY-MM-DD, raised by <role>
Words: "<exact words>"
Type: <misunderstanding | real gap | risk | condition | smoke screen>. Requirement: R-..
Answer to say: <three to five sentences>
Evidence to send: <document, section, version> or <reference, from material>
Question back: <...>
If it is a gap: workaround <...>, cost <who, effort>, decision needed from <owner> by <date>.
For sales: <commercial concern seen, if any>
```

## Product gaps

Each real gap is counted in `product-gaps.md`: requirement, buyers who asked (company and date), deal amount if
`sales` gives it, workaround used. The list goes to `cto` through the lead each month, as heard, without asking for
a promise.

## Quality checks

- The answer can be checked against its source by the buyer.
- No disparaging word about a competitor; only facts with their public source and date.
- A gap stays a gap in every file: the register, the design, the answers, the handover.

## Mistakes to avoid

- Answering before exploring; the real concern stays hidden.
- Arguing to win the point; the goal is the decision, not the debate.
- "We can do anything with a custom development": a development is a decision of the owner, with a cost.

## Where it goes

`deals/<company>/objections.md`, the requirements register updated, `product-gaps.md` for gaps. The note answers
the thread; the spoken answer is used by the person in the meeting.
