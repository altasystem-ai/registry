---
name: spec-review
description: Reviews a spec or user story for testability before it is built, finds ambiguities and missing states, rewrites the acceptance criteria in given/when/then, and lists the questions to send back. Use for "review this spec", "is this story ready", "acceptance criteria", "what is missing in this ticket", "definition of ready". Not for writing the full test cases (skill test-design).
---

# Reviewing a spec for testability

A defect found in a spec costs a sentence; the same defect found in production costs a release. Read the spec as the
person who will have to prove it works.

## Inputs to ask for

The spec or story, the designs if any, the product, the date it is due to be built, who answers the questions
(usually the product role, through a thread).

## Steps

1. **Restate the goal** in one sentence: who, does what, to get what. If it cannot be written, that is finding 1.
2. **Hunt the ambiguities.** Mark every vague word: "fast", "easy", "some", "usually", "etc.", "appropriate",
   "should", "and/or", "user" (which one?). Each needs a number, a list or a rule.
3. **Find the missing states.** For each screen or object, check: empty, one, many, maximum; loading; error; no
   network; no permission; expired session; first use; deleted or archived; concurrent edit by two people.
4. **Check the inputs.** For each field: type, required or not, minimum and maximum, format, what happens on a wrong
   value and with what message.
5. **Check the rest of the system.** Notifications, emails, reports, exports, permissions by role, old data
   (migration), other languages, mobile.
6. **Write the acceptance criteria** in given/when/then, one behaviour each, observable from outside.
7. **INVEST check**: independent, negotiable, valuable, estimable, small, testable. Flag what fails.
8. **Write the questions**, numbered, each answerable by one sentence or a choice.

## Template

```markdown
# Spec review: <feature>  (YYYY-MM-DD)

Verdict: ready | ready once questions 1-3 are answered | not ready

## Goal as understood
## Ambiguities
| # | Text in the spec | Why it is ambiguous | Proposal |
## Missing states and paths
## Acceptance criteria
- AC1. Given <context>, when <action>, then <observable result>.
- AC2. ...
## Questions for <product / CTO>
1. ...
## Testability notes
<what will need test data, a fake service, a feature flag, a log>
```

## Rules

- At least one negative criterion (an error path) for every positive one.
- "Then" is observable: a message, a value, a state, a record. Never "then it works".
- More than 8 criteria: suggest splitting the story.
- Questions go to the product role or the lead by thread; never guess the answer and build cases on the guess.

## Where it goes

`reviews/YYYY-MM-DD-<feature>.md`, and a line in `products.md` under the product.
