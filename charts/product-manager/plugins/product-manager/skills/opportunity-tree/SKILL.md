---
name: opportunity-tree
description: Frames problems against one measurable outcome with an opportunity solution tree (outcome, opportunities, solutions, assumptions to test) and picks the smallest test for the riskiest assumption. Use for "what should we work on to reach X", "frame this problem", "too many ideas", "which assumption is riskiest". Not for writing the spec itself (product-spec) or for scoring a backlog (prioritisation).
---

# Opportunity tree and problem framing

## When to use

When there is one goal and many ideas, or when an idea arrives before its problem. The tree makes visible why a
solution is on the table and what must be true for it to work.

## Inputs to ask for

- The outcome: one metric the team can move, from `goals` or agreed with the lead ("trial to paid from 8% to 12% by
  end of quarter"). A business outcome (revenue) is broken down into a product outcome (a behaviour).
- The problems in `problems/` and the feedback log.
- The ideas already circulating, and who brought them.

## Steps

1. **Outcome at the root.** One only. If the lead brings two, ask which wins in a conflict.
2. **Opportunities**: needs, pains or desires heard in discovery, phrased from the user's side ("I can't tell if my
   setup worked"), never as features. Group them; break a large one into smaller ones a single team can address.
3. **Compare opportunities** on: how many users, how often, how painful (evidence counts), and the fit with the
   offer and positioning. Pick one target opportunity; say why the others wait.
4. **Solutions**: at least three for the target opportunity, of different shapes (a change of copy, a feature, a
   service done by hand). Ideas from the owner go in as equals.
5. **Assumptions** under each solution, by type: desirable (they want it), viable (it pays), feasible (we can build
   it), usable (they can use it). Rate each on importance and on evidence (have / weak / none).
6. **Riskiest assumption** = most important with least evidence. Design the smallest test: a fake door, a concierge
   run, five usability sessions, a one-question survey to people who did the behaviour.
7. **Success criterion written before the test**: "at least 6 of 20 visitors click", decided and dated.

## Template (`opportunity-tree.md`)

```markdown
# Outcome: <metric> from <now> to <target> by <date>   (goal: <goals block item>)

## Opportunities
- O1 <user need>  evidence: <k/n interviews, m feedback>  [target]
  - S1 <solution>
    - A <assumption> (desirable, important, no evidence) -> test: <test>, pass if <criterion>
  - S2 ...
  - S3 ...
- O2 <user need>  evidence: ...  waits because: ...

## Decisions asked of the owner
- Target opportunity: O1, because ...
- Test to run first: ..., cost: <days>
```

Update the status in each `problems/<slug>.md` to "framed".

## Rules

- No solution without a parent opportunity; no opportunity without evidence or the label "guess".
- Three solutions minimum before choosing one: the first idea is rarely the best.
- A test that cannot fail is not a test.
- Revisit the tree when a test result lands or each month, whichever comes first.

## Mistakes to avoid

- An outcome that is an output ("ship the dashboard").
- Opportunities written as features in disguise ("users need a dashboard").
- Testing the easy assumption instead of the risky one.
