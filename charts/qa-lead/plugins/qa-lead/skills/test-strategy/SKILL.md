---
name: test-strategy
description: Writes the risk-based test strategy of one product, what breaks the business first, the test pyramid and what belongs at each level, what is automated and what is explored by hand, environments and test data. Use for "test strategy", "test plan for the product", "how should we test", "what should we automate", "we keep shipping bugs". Not for the cases of one feature (skill test-design) nor for one release (skill release-check).
---

# The test strategy of a product

One product, one file: `strategy/<product>.md`, also written with `knowledge_write` as a document of kind
`test-strategy`. Review it every quarter or when the product changes shape.

## Inputs to ask for

- What the product does and who pays for it (read the blocks `offer`, `audience`, `goals` first).
- Its critical user journeys, how it is built and released today, what is already tested and how.
- The last 3 months of bugs that reached customers, if any list exists.

## Steps

1. **List the risks.** For each feature area, score likelihood (1 to 3: how new, how complex, how often changed,
   how buggy so far) and impact (1 to 3: money, data, trust, legal). Risk = likelihood x impact.
2. **Rank.** Scores 6 to 9 get deep coverage at several levels; 3 to 4 get the main paths; 1 to 2 get a smoke check.
3. **Place each check at the lowest level that can catch it** (the test pyramid):
   - unit: rules, calculations, validations, edge values (many, fast, run on every change);
   - integration / API: contracts between services, database, payment and mail providers (fewer);
   - end to end through the interface: the 3 to 10 critical journeys only (few, slow, fragile);
   - exploratory by hand: new features, usability, anything a script cannot judge.
4. **Automate or not.** Automate what runs at every release, is stable, and has one clear expected result. Keep by
   hand what changes every week, needs judgement, or runs once.
5. **Environments and data.** Name each environment and what it is for; test data is synthetic or anonymised,
   reset before each run, and covers the boundary cases (empty, one, many, maximum).
6. **Entry and exit criteria** for a release (feed skill `release-check`).

## Template

```markdown
# Test strategy: <product>  (YYYY-MM-DD)

## What the business depends on
<the 3 to 5 things that must never break>

## Risk map
| Area | Likelihood 1-3 | Impact 1-3 | Risk | Coverage |
|---|---|---|---|---|

## Levels
| Level | What belongs there | Who writes it | When it runs |
|---|---|---|---|
| Unit | ... | the project's team | every change |
| Integration / API | ... | | every change |
| End to end | journeys J1..Jn | | every release candidate |
| Exploratory | charters | a person | each new feature |

## Automated / by hand
## Environments and test data
## Release criteria (entry, exit)
## Not covered, and why
## Next steps (who, by when)
```

## Rules and thresholds

- Aim for roughly 70 % unit, 20 % integration, 10 % end to end in number of tests; an inverted pyramid (mostly
  interface tests) is the first thing to flag.
- A critical journey has at least one end to end check and one monitoring signal in production.
- Never promise 100 % coverage; name what is not covered.

## Mistakes to avoid

- Testing what is easy instead of what is risky.
- Automating an unstable feature: the suite turns flaky and nobody trusts it any more.
- Real customer data in a test environment.
- A strategy with no owner per level: each line names who writes and runs it (the project's team via the CTO).
