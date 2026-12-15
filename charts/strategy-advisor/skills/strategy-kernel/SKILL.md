---
name: strategy-kernel
description: Writes the company's strategy as a kernel in the spirit of Rumelt (a diagnosis of the critical challenge, a guiding policy that says what the company will and will not do, and a few coherent actions that reinforce each other), then tests it against the hallmarks of bad strategy. Use for "what is our strategy", "strategic plan", "where do we focus", "we do too many things", "offsite", "strategy refresh", "what is really going on". Not for a SWOT or the five forces of a market (role research), nor for the goals of the year (skill objectives-okr).
---

# The strategic diagnosis: diagnosis, guiding policy, coherent actions

## When to use

When the owner asks what the strategy is, prepares a yearly plan or an offsite, feels the company is spread too
thin, or faces a change (a lost customer, a new rival, a cash squeeze, a growth plateau). Revise it at least once a
year, and when an assumption it rests on fails.

## Inputs to ask for

- The blocks `offer`, `audience`, `positioning` and `goals`, and the block `strategy-setup` (ambition, limits).
- The results of the last 12 months (revenue, margin, customers won and lost) from `finance`, or what the owner has.
- The latest documents of `research` (competitor map, market size, segments, watch notes), if the space has it.
- The projects and initiatives already under way, with the people and money they take.
- In the owner's words: what keeps them awake, and what they would do if they had to cut half of the plans.

## Steps

1. **Collect the symptoms.** List what is going wrong or changing, each with its source: "repeat orders fell from 40 %
   to 28 % [close report, 2026-09]". Ten lines at most. Symptoms are not yet the diagnosis.
2. **Find the critical challenge.** Ask "why" of each symptom until several lead to the same cause. The diagnosis
   names one or two root challenges, in plain words, and why they matter now: "Most of our customers buy once because
   our product solves a one-off problem, and acquiring new ones costs more each year." A diagnosis is a judgement: it
   chooses what to look at and what to leave aside. Write the alternative readings set aside and why.
3. **Find the source of advantage.** What does the company have that rivals cannot copy quickly (a skill, a location,
   a relationship, a cost, a reputation with a segment)? Only what customers notice counts; cite the evidence.
4. **Write the guiding policy.** One to three sentences that say how the company will deal with the challenge, using
   its advantage, and what it will therefore not do: "Become the recurring supplier of the 200 regional workshops that
   buy every month; stop chasing one-off retail orders." A policy that excludes nothing is not a policy.
5. **Choose the coherent actions.** Three to five actions that carry out the policy and reinforce each other, each
   with an owner, a first step, a date and the resources it needs. Check coherence: do they compete for the same
   person, the same cash, the same weeks? Does one undo another? Remove or sequence until they fit.
6. **List what stops.** The projects, products, customers or channels that the policy makes secondary. A strategy
   that adds and never removes is usually not affordable.
7. **Test against bad strategy.** Run the checks below and fix what fails.
8. **Write the assumptions** the kernel rests on in `assumptions.md`, each with the signal that would show it wrong.

## Tests of bad strategy

| Hallmark | The question | Fix |
|---|---|---|
| Fluff | Would a stranger understand each sentence without a glossary? | Rewrite in plain words with a figure or an example |
| No diagnosis | Is the challenge named, or only the ambition? | Go back to step 2 |
| Goals presented as strategy | Is "grow 30 %" or "be the leader" the policy? | A goal is a result; the policy says how |
| Bad objectives | Are there more than five actions, or actions that are wishes ("improve quality")? | Keep the few that act on the challenge; make each one doable |
| No trade-off | Does the policy exclude anything? | Name what is not done |
| No resources | Is each action staffed and funded within the limits of `strategy-setup`? | Sequence or cut |

## Template

```markdown
# Strategy kernel, version <n>  (YYYY-MM-DD, proposed | agreed on YYYY-MM-DD)

**In two sentences.** <the challenge> -> <the guiding policy>

## Diagnosis
- What is going on: <symptoms, with sources>
- The critical challenge: <one or two root challenges, why now>
- Readings set aside: <alternative> because <reason>
- Our advantage: <what customers notice that rivals cannot copy quickly> [source]

## Guiding policy
<one to three sentences>. We will not: <what is excluded>.

## Coherent actions
| Action | Why it serves the policy | Owner | First step, date | Resources |
|---|---|---|---|---|

## What stops or slows down
- <project, product, channel>: stop | pause | keep at minimum

## Assumptions and their signals
| Assumption | Signal it is wrong | Check date |
|---|---|---|

## Questions for the owner
```

## Quality checks

- The whole kernel fits on one page; the two-sentence summary can be said aloud in 20 seconds.
- Each symptom has a source; each action has an owner and a date.
- At least one thing is stopped or refused.
- The strongest objection to the policy is written, with the answer or the open question.

## Limits

- The diagnosis is only as good as the material: when the figures are thin, say so and rate the confidence low.
- Market facts come from `research`, figures from `finance`; ask, do not estimate them from memory.
- The kernel is the owner's once agreed: it is proposed here, the lead brings it, the owner decides. Write it in
  `kernel.md` and as the knowledge document `strategy-kernel`.
