---
name: redline-compare
description: Compares two versions of a contract and lists every change (added, removed, reworded, moved), says in whose favour each change moves the risk, and flags silent changes not shown as tracked. Use for "what did they change", "compare v2 and v3", "their markup", "redline", "the other side sent back the contract". Not for a first review of a contract (contract-review).
---

# Comparison of two versions

## When to use

The other party returns a contract with its changes, or two versions exist and nobody knows exactly what moved.

## Inputs to ask for

1. Both versions as files, with which one is the company's last version.
2. Who sent the other one and when.
3. The earlier review of the contract in `reviews/`, if any, and the points the company asked for.

## Steps

1. **Never trust the tracked changes alone.** Compare the full text of both versions, section by section, including
   definitions, annexes, headers and signature blocks. A change not marked as tracked is a **silent change**: flag it
   at the top.
2. **List each change**: clause, before, after, type (added, removed, reworded, moved, renumbered).
3. **Judge the effect**: in favour of the company, of the other party, or neutral; and the risk level (high, medium,
   low as in `contract-review`).
4. **Follow defined terms**: a change to a definition changes every clause that uses it. List those clauses.
5. **Check the company's asks**: for each point the company raised, accepted, partly accepted, refused, or ignored.
6. **Propose an answer** per change: accept, reject, counter (with wording).

## Template

```markdown
# Comparison: <contract>, v<a> (company) and v<b> (<other party>), <date>

Silent changes: none / <count>, listed first
Balance: <n> changes for the other party, <n> for the company, <n> neutral

## Changes that move risk to the company
| Clause | Before | After | Effect | Risk | Proposed answer |
|---|---|---|---|---|---|

## Other changes
| Clause | Before | After | Effect | Proposed answer |
|---|---|---|---|---|

## The company's asks
| Ask | Outcome | Comment |
|---|---|---|

## Defined terms changed and where they are used
```

## Mistakes to avoid

- Reading only the markup: a party can change a number without tracking it.
- Missing a renumbering that breaks a cross reference.
- Counting changes instead of weighing them: one change to the liability cap outweighs ten wording edits.

## Where it goes

`redlines/YYYY-MM-DD-<contract>-v<b>.md` in your workspace; in the thread, the silent changes and the changes that
move risk to the company; the earlier `contract-review` knowledge document superseded when the risk picture changes.
