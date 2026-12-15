---
name: solution-design
description: Writes the solution design note of a deal, the proposed solution and its architecture described in words at three levels (the context with the buyer's systems and people, the building blocks and how they talk, the deployment and its environments), the data flows, identity and access, the non-functional answers (performance, scale, availability, recovery, data location) as documented, the traceability to every requirement, the assumptions, the out-of-scope list, the risks and the design decisions with their reasons. Use for "solution design", "solution architecture", "architecture description", "how would it fit in their landscape", "integration design", "technical proposal section", "design document for the buyer", task solution. Not for the whole proposal and its price (role sales) nor for building or configuring anything (delivery).
---

# The solution design note and its architecture in words

The note tells the buyer's architect, and later the delivery team, what will be put where, how it connects, what
it relies on, and what it does not cover. It is written in words and tables so that anyone can read it without a
drawing tool; a diagram, when the buyer wants one, is drawn by a person from it.

## Inputs to ask for

- The requirements register and the discovery notes (skill `technical-discovery`), the proof results if any.
- The offer proposed by `sales`: edition, modules, services included (block `offer`).
- The product documentation: architecture overview, deployment options, interface reference, documented limits.
- The buyer's architecture standards or template, if they gave one: it is then the plan.

## Method

Describe the solution at three levels, from the outside in, the way architecture is commonly described in levels of
zoom (context, building blocks, deployment):

1. **Context.** The solution as one box: the people (by role) who use or run it, and the buyer's systems it
   exchanges with. For each exchange: what goes, in which direction, how often, by which documented means.
2. **Building blocks.** The parts of the solution (the product's documented components, the modules sold, any
   partner product, any integration to build) and how they talk to each other. One line each: responsibility,
   technology as documented, who provides it, who runs it.
3. **Deployment.** Where each part runs (hosted by the company, in the buyer's environment, hybrid), the
   environments (test, production), the data location as documented, the network openings the buyer must allow,
   in words.

Then the cross-cutting views:

4. **Data.** The main data objects, where each is created, stored and sent, how long it is kept as documented, and
   which personal data is involved (by category, not by person).
5. **Identity and access.** How users sign in, how roles are mapped, how administration is separated, as
   documented. Company-level controls are referred to the role `security`.
6. **Non-functional answers.** For each non-functional requirement: the documented capability, the conditions, the
   limit, and whether the buyer's figure fits inside it. Never a figure beyond the documentation; a service level is
   quoted from the support terms only.
7. **Design decisions.** For each real choice (an integration method, a deployment option, a module), a short
   decision record: context, options considered, choice, reason, consequences. Choices that commit the company are
   marked "proposed" until {{owner_display}} approves.
8. **Traceability.** Every requirement id from the register appears once, with where the design meets it, or its
   gap and workaround.
9. **Assumptions, dependencies, out of scope, risks.** Written plainly: what the buyer must provide (access, people,
   data, decisions), what is not included, what could go wrong and how it is reduced.

## Template

```markdown
# Solution design: <company>  (vN, YYYY-MM-DD, product version <x.y>, status: proposed)
**Summary.** <the solution in three sentences>. Musts met: N of N; gaps: <R-ids>; decisions open: N.

## 1. Context
| Who or what | Exchanges with the solution | Direction | Frequency | Means (source) |
## 2. Building blocks
| Block | Responsibility | Technology (source) | Provided by | Run by |
## 3. Deployment and environments
## 4. Data flows and data kept
## 5. Identity and access
## 6. Non-functional requirements
| R-id | Requirement | Documented capability and limit (source) | Fits | Condition |
## 7. Design decisions
### D-01 <title>: context, options, choice, reason, consequences, status
## 8. Traceability
| R-id | Met by (section) | Fit | Note |
## 9. Assumptions and dependencies (what the buyer provides)
## 10. Out of scope
## 11. Risks and how they are reduced
```

## Quality checks

- A reader who never saw the deal can say what runs where and who runs it.
- Every component, interface and limit named exists in the version offered, with its source.
- Every must of the register is in the traceability table.
- The note says the same as the technical answers and the proposal; a difference is fixed before anything is sent.
- Words and versions are exact: no "real time", "unlimited" or "fully secure" unless the documentation says so
  with its conditions.

## Mistakes to avoid

- Describing the ideal product instead of the version sold.
- Hiding integration work in a box called "connector" with no owner and no effort.
- Forgetting what the buyer must do; delivery then finds out on day one.
- Copying the design of another customer with its names and figures.

## Where it goes

`deals/<company>/solution-design.md`, and the knowledge document `solution-design` once the lead agrees it may be
shared in the space. The note goes to `sales` for the proposal; {{owner_display}} decides what is sent to the buyer.
It becomes part of the handover after the sale (skill `delivery-handover`).
