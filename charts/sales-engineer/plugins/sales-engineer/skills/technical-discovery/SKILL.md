---
name: technical-discovery
description: Turns discovery meetings and the buyer's documents into technical discovery notes (current state, systems and data flows, constraints, people by role, the buyer's own success measures) and a requirements register where each requirement has an id, a source, a type, a MoSCoW priority, a fit status against the documented product and a next action; prepares the technical questions of the next meeting. Use for "technical discovery", "what do they run today", "capture the requirements", "requirements register", "fit gap", "what must we integrate with", "questions for their IT team", task discovery. Not for preparing the commercial discovery or qualifying the deal (role sales) nor for reading a formal tender file into a compliance matrix (role tenders).
---

# Technical discovery and the requirements register

Discovery finds out how the buyer works today, what the product must fit into, and how the buyer will judge
success. Everything that follows (demo, proof, design, answers, handover) is built on it. A requirement that is not
written here is a surprise later.

## Inputs to ask for

- The deal file from `sales`: company, people met, the business problem, the stage, the next meeting.
- The notes of every meeting held, in the words used; the buyer's documents (current architecture, process
  descriptions, an RFI, a list of needs).
- The product documentation in force (`docs-index.md`) and the block `presales-setup`.

## Steps

1. **Current state.** From the notes, describe how the buyer does the job today: the process in steps, the systems
   used at each step, who does what (by role), the volumes and frequencies the buyer gave, what fails or costs time.
   Only what the notes say; each line carries the meeting date it came from.
2. **Technical landscape.** List the systems the product must live with: identity and sign-in, data sources and
   targets, files and formats, hosting and network constraints, devices and browsers, languages. For each: name,
   version if given, owner by role, how the product would connect (documented integration, standard interface,
   file exchange, unknown).
3. **Constraints.** Hosting and data location, security and compliance requirements stated by the buyer,
   availability and recovery expectations, accessibility, internal standards, budget or timing limits that change
   the solution. Mark which are hard (a "must" from the buyer) and which are preferences.
4. **Success measures.** In the buyer's words: what must be true in six or twelve months for the project to be a
   success, and how they will measure it. These become the proof-of-concept criteria and the handover goals.
5. **People.** Who decides technically, who will use it, who will run it, who can block it (security, architecture
   board, procurement), by role. Who must attend the demo and the proof.
6. **Requirements register.** Split every need into single, testable requirements. Classify each:
   functional, integration, data, non-functional (performance, availability, scale, usability, accessibility),
   security, operations and support, commercial or legal (handed to `sales`). Give each a MoSCoW priority (must,
   should, could, won't this time) as the buyer stated it, never as convenient.
7. **Fit.** For each requirement, read the documentation and set the fit:
   - **standard**: documented, works as shipped (source: document, section, version);
   - **configuration**: documented, needs settings or setup work (say what, and who does it);
   - **integration**: needs a connection to another system (documented interface, or partner);
   - **workaround**: met another way (say how, and what the buyer gives up);
   - **gap**: not met by the documented product;
   - **to confirm**: the documentation does not say; question sent to `cto` through the lead.
8. **Next questions.** Write the questions for the next meeting, the most decisive first: every "to confirm" on the
   buyer's side, every must with no measure, every system with no owner. Ask about what happens today and in the
   past (how did the last migration go, what broke last time), not about wishes.

## Template of the register

```markdown
# Requirements: <company>  (updated YYYY-MM-DD, product version <x.y>)

Musts: N (standard N, configuration N, integration N, workaround N, gap N, to confirm N).
Gaps on musts: <list of ids>. Decision needed: <yes or no, what>.

| ID | Requirement (buyer's words) | Type | Priority | Source | Fit | Evidence or note | Next action |
|---|---|---|---|---|---|---|---|
| R-01 | Users sign in with the company directory | Security | Must | meeting YYYY-MM-DD | standard | Admin guide v3.2, §4.1 | none |
| R-02 | Nightly export of orders to the ERP | Integration | Should | RFI §2.3 | to confirm | ERP version unknown | ask the buyer's IT lead |
```

## Template of the discovery notes

```markdown
# Discovery: <company>  (YYYY-MM-DD, meetings: <dates>)
**State.** <fit in one line>; <main gap or unknown>; next meeting <date>, goal <goal>.
## Current process
## Systems and data flows
| System | Role in the process | Version | Owner (role) | Connection | Source |
## Constraints (hard / preference)
## Success measures (buyer's words)
## People by role
## Questions for the next meeting
```

## Quality checks

- One requirement, one line, one test: "fast and secure" is two requirements and neither is testable yet.
- Every priority and every measure comes from the buyer; none is guessed.
- Every "standard" or "configuration" fit names its document, section and version.
- Gaps on musts are said in the thread the day they are found, not at the proposal.

## Mistakes to avoid

- Turning discovery into a product tour: questions about the buyer's process first.
- Writing what the product does instead of what the buyer needs, so every requirement looks met.
- Losing the source: a requirement whose origin nobody knows cannot be negotiated or closed.
- Treating "won't this time" as forgotten: it goes to the handover and to `product-gaps.md`.

## Where it goes

`deals/<company>/discovery.md` and `deals/<company>/requirements.md`. The state of fit goes to `sales` in the thread.
Gaps heard are counted in `product-gaps.md`.
