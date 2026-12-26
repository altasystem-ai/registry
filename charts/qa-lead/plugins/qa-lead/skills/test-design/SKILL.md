---
name: test-design
description: Designs the test cases of a feature with named techniques, equivalence classes, boundary values, decision tables, state transitions, pairwise for combinations, negative and error paths, each case with preconditions, steps, expected result and data. Use for "write test cases", "test scenarios", "what should we test for this feature", "regression cases". Not for an unscripted session (skill exploratory-session).
---

# Designing test cases

## Inputs to ask for

The feature, its spec or acceptance criteria (review it first with skill `spec-review` if it has none), the roles
that use it, the environments and devices.

## Steps

1. **List the inputs and conditions** of the feature: fields, options, roles, states, settings.
2. **Equivalence classes.** For each input, split valid and invalid classes; one case per class is enough.
   Example, age 18 to 65: below 18, 18 to 65, above 65, not a number, empty.
3. **Boundary values.** For each range, test min-1, min, max, max+1 (and min+1, max-1 when the rule is subtle).
   Also: 0, empty string, one character, maximum length, maximum + 1, leading or trailing spaces, accents, emoji.
4. **Decision table** when the result depends on several conditions together (discount if member AND cart over 50
   AND not on sale): one column per combination that changes the result; collapse the ones that do not.
5. **State transitions** when an object has a life (order: draft, paid, shipped, refunded, cancelled): one case per
   valid transition, and at least the invalid ones that matter (refund a draft, ship a cancelled order).
6. **Pairwise** when there are many independent parameters (browser x OS x language x plan): cover every pair of
   values rather than every combination; 4 parameters of 3 values drop from 81 to about 9 to 12 cases.
7. **Negative and error paths**: wrong input, missing permission, timeout of a provider, duplicate submit, back
   button, session expired, two tabs.
8. **Prioritise** each case P1 (critical journey, run every release), P2 (main paths), P3 (rare).
9. **Mark automation candidates**: stable, repeated, one clear expected result.

## Template of one case

```markdown
### TC-<feature>-NN  <what is checked, in a short phrase>
- Priority: P1 | P2 | P3   Technique: boundary | class | table | state | pairwise | error
- Covers: AC2
- Preconditions: <account, role, data, setting>
- Data: <exact values>
- Steps:
  1. ...
  2. ...
- Expected result: <one observable result>
- Automate: yes | no (why)
```

## Rules

- One case checks one thing and has one expected result.
- Every acceptance criterion is covered by at least one case; write the coverage table at the top of the file
  (criterion, cases).
- Data are exact values, never "a valid email".
- No real person's data: use invented names and reserved example domains.

## Mistakes to avoid

- Only happy paths. Aim for at least as many negative cases as positive ones.
- Steps that depend on the previous case's leftovers.
- Expected results copied from the current behaviour instead of from the spec.

## Where it goes

`cases/<product>/<feature>.md`. The P1 cases feed the regression suite of skill `release-check`.
