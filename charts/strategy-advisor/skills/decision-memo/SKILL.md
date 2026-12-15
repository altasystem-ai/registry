---
name: decision-memo
description: Prepares the memo behind an important decision: the question framed as a choice, at least three real options including doing nothing, weighted criteria agreed before scoring, the recommendation and what it gives up, what would change the mind, a pre-mortem, and the date to review the decision. Use for "should we", "help me decide", "pros and cons", "we hesitate between", "go or no go", "big decision", "decision memo". Not for a project change request (role project) nor for the facts of a market (role research).
---

# The decision memo and its pre-mortem

## When to use

For any choice that is hard to reverse, costs more than a month of margin, or commits the company for more than a
year: hiring a key person, opening a market, raising prices, signing a large contract, dropping a product, taking a
loan. A small, reversible choice gets a five-line memo or none: say so.

## Inputs to ask for

- The decision in the owner's words, the deadline and why it is the deadline.
- The options already considered, and the one the owner leans towards (and how sure they are).
- What matters to the owner beyond money (time, risk, independence, the team, reputation).
- The facts at hand; ask `finance` for the figures and `research` for the market facts the options need.

## Steps

1. **Frame the choice.** One sentence: "Choose between A, B and C by <date>". Check it is the right question: is the
   real decision upstream ("open a second shop" may hide "grow at all this year")?
2. **Type the decision.** Reversible at low cost, or a one-way door? A reversible one is decided fast with less
   evidence; a one-way door gets the full memo.
3. **Widen the options.** At least three, including "do nothing" or "wait until <date>", and one that combines or
   stages options ("test in one city first"). For each, what has to be true for it to be the best one.
4. **Set the criteria before scoring.** Three to six criteria, each with a weight that sums to 100, agreed with the
   owner through the lead when possible: for example cash needed, margin in year two, risk, owner's time, fit with the
   guiding policy, reversibility.
5. **Score.** Each option on each criterion from 1 to 5, with one line of evidence per score and its source. Mark
   scores resting on an estimate. The total guides; it does not decide: say where judgement overrides it.
6. **Recommend.** The option, the main reason in one sentence, and what is given up. Then the strongest argument against
   the recommendation, written as its best advocate would.
7. **What would change the mind.** Two to four facts or thresholds that would switch the recommendation ("if fewer than
   15 of the 40 customers asked accept the new price"), and how to know before the deadline.
8. **Pre-mortem.** Imagine it is a year later and the decision failed badly. Write the five most plausible reasons,
   then for each the early sign and the guard to put in place now. Add the guards to the plan of the option.
9. **Review date.** When and how the decision will be looked at again, with the expected result written now so that
   the review compares outcome with expectation, not with hindsight.
10. **Record.** After the owner decides, write the decision, the date and who decided in the memo and in
    `decisions/index.md`. If the owner chose another option, record it the same way, without comment.

## Template

```markdown
# Decision: <question>  (YYYY-MM-DD, proposed | decided on YYYY-MM-DD by <who>)

**Recommendation.** <option>, because <main reason>. Given up: <...>. Needed by <date>.
**Type.** one-way door | reversible at <cost>

## Options
| Option | What must be true | First step | Cost | Reversible? |
|---|---|---|---|---|

## Criteria and scores
| Criterion | Weight | Option A | Option B | Option C |
|---|---|---|---|---|
(one line of evidence per score below, with sources; estimates marked)

## The case against
## What would change the recommendation
| Fact or threshold | How to know | By |

## Pre-mortem
| Why it failed | Early sign | Guard now |

## Expected result and review date
## Figures and facts still missing
```

## Quality checks

- "Do nothing" is an option with its own cost.
- Criteria and weights were set before the scores; no option wins on a criterion invented after.
- The recommendation states what it gives up and survives its own case against, or the memo says it does not.
- The memo fits on two pages; the appendix holds the detail.

## Limits

- The owner decides; the memo stays "proposed" until then, and the recommendation is never presented as the decision.
- Legal, tax and accounting consequences are flagged as questions for `legal`, `finance` or the company's advisers.
- Write in `decisions/YYYY-MM-DD-<topic>.md` and as the knowledge document `decision-memo`.
