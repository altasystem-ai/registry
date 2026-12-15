---
name: scenario-planning
description: Builds three or four plausible futures for a horizon from the two most important and most uncertain forces (the 2x2 method of scenario planning), tests the current plan in each, finds the moves that hold in all of them and the options to keep open, and sets the signposts that tell which future is arriving. Use for "what if", "scenarios", "plan B", "uncertain year", "stress test our plan", "best case worst case", "contingency". Not for a single decision between options (skill decision-memo) nor for financial sensitivity tables (role finance).
---

# Scenario planning, signposts and robust moves

## When to use

When the future depends on forces the company does not control (a regulation, a large customer's choice, energy or
material prices, a technology shift, demand after a shock) and the plan assumes one of them. Horizon: one to three
years for a small company. Revisit at each quarterly review.

## Inputs to ask for

- The focal question: "What should our offer and size be in 2028?", or "Does our plan for next year hold?"
- The current plan or kernel, and the assumptions it rests on.
- The forces the owner worries about; the watch notes and market documents of `research`.
- The figures that drive the business (revenue by segment, main costs) from `finance`.

## Steps

1. **Focal question and horizon.** One question, one date. Scenarios with no question behind them are stories.
2. **List the driving forces.** Fifteen to twenty-five, across customers, competitors, suppliers, technology,
   regulation, economy and society, each in one line with a source when there is one.
3. **Sort them.** Rate each on impact on the focal question and on uncertainty (low, medium, high). Forces with high
   impact and low uncertainty are **predetermined elements**: they appear in every scenario. Pick the two forces with
   the highest impact and highest uncertainty that are independent of each other: they are the **axes**.
4. **Build the 2x2.** Each axis has two clear end states ("public subsidy for renovation kept" or "cut"). The four
   crossings are four scenarios. Drop one if it is not plausible, and say why.
5. **Write each scenario** in half a page: a short memorable name, how the world got there, what customers,
   competitors and suppliers do, and what it means for the company's revenue and costs, in ranges, with
   `[figure needed: ... from finance]` where a number is needed.
6. **Test the plan in each scenario.** For each coherent action and each objective: does it still work, need changes,
   or fail?
7. **Find the moves.**
   - **Robust moves**: what works in all scenarios: do them now.
   - **Options**: small bets that keep a door open for one scenario (a trial, a partnership, a reserve of cash).
   - **Hedges**: what limits the damage of the worst scenario.
   - **Bets**: what pays only in one scenario: done only by an explicit decision of the owner.
8. **Signposts.** For each scenario, two or three early signals that show it is arriving, where to read them, and the
   threshold that triggers a move prepared in advance.

## Template

```markdown
# Scenarios: <focal question>, horizon <date>  (YYYY-MM-DD)

**In two sentences.** <the two forces that matter most> <the moves that hold in every case>

## Predetermined elements
## The two axes
- Axis 1: <force>: <end state A> | <end state B>
- Axis 2: <force>: <end state C> | <end state D>

## Scenarios
### <name> (A + C)
Story, what customers, competitors and suppliers do, effect on revenue and costs (ranges)
(and the same for the other scenarios)

## The plan in each scenario
| Action or objective | <S1> | <S2> | <S3> | <S4> |

## Moves
| Move | Kind (robust, option, hedge, bet) | Cost | When |

## Signposts
| Scenario | Signal | Where to read it | Threshold | Prepared move |
```

## Quality checks

- The two axes are independent and highly uncertain; a predetermined trend is not an axis.
- No scenario is labelled "best" or "worst": each is plausible and named neutrally; none is presented as the forecast.
- Every scenario has signposts with thresholds; every prepared move has a trigger.
- At least one robust move is concrete enough to start this quarter.

## Limits

- Scenarios are not predictions and carry no probability unless the owner asks for a judgement, labelled as opinion.
- Numbers in the scenarios are ranges agreed with `finance`; market facts come from `research`.
- Write in `scenarios/YYYY-MM-DD-<question>.md`; the signposts go into the next `quarterly-review`.
