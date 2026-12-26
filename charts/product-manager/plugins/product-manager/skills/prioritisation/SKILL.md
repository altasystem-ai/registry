---
name: prioritisation
description: Scores candidate work with RICE (or ICE when reach is unknown) with every number shown and sourced, builds a now, next, later roadmap tied to the workspace's goals, and writes the "not now" answers. Use for "what should we build next", "prioritise the backlog", "roadmap", "should we do X or Y", "how do we say no". Not for framing one problem (opportunity-tree) or writing a spec (product-spec).
---

# Scoring and the roadmap

## Inputs to ask for

- The candidates (problems, specs, requests), and the goal of the period from `goals`.
- The capacity: people and weeks available.
- Any fixed commitment (a contract, a legal date), named as such.

## RICE, numbers shown

| Factor | Scale | Source to cite |
|---|---|---|
| Reach | people or accounts affected per quarter | metrics, feedback-log counts |
| Impact | 3 massive, 2 high, 1 medium, 0.5 low, 0.25 minimal | the problem's evidence |
| Confidence | 100% data, 80% some evidence, 50% a guess; never above 100 | how much was checked |
| Effort | person-weeks, from `cto` when possible | the builders |

Score = Reach x Impact x Confidence / Effort. Use ICE (Impact, Confidence, Ease, each 1 to 10, multiplied) when reach
cannot be counted, and say so.

## Steps

1. One line per candidate; link its problem or feedback lines.
2. Fill each factor with its source. A number with no source gets Confidence 50% at most.
3. Ask `cto` for effort through a thread when the spec exists; else mark it "estimate".
4. Sort. Then read the list: a candidate that serves no goal drops a column, whatever its score; a fixed commitment
   goes into Now and is marked as such.
5. Fill Now up to about 70% of capacity (the rest absorbs bugs and surprises).
6. Write the "not now" list, each with one reason and the condition that would bring it back.

## Template (`roadmap.md`, and a `roadmap` document)

```markdown
# Roadmap, proposed on <date>   (status: proposed | accepted by the owner on <date>)
Goal of the period: <from goals>. Capacity: <n> person-weeks.

| Candidate | Reach | Impact | Conf. | Effort | Score | Goal served | Sources |
|---|---|---|---|---|---|---|---|

## Now (this month, committed)
- <item>: why, the metric it moves
## Next (next 1 to 3 months, likely)
## Later (ideas with evidence, not planned)

## Not now
- <request>: <reason>. Comes back if <condition>.

## What would change this ranking
```

## Saying no, in writing

For each request that does not make Now, draft the reply the lead can send, impersonal and kind: thanks, what was
heard (the problem, not the feature), the decision and its reason, what would change it. The agent drafts; the lead
sends after the owner agrees. Log the answer in `feedback-log.md`.

## Mistakes to avoid

- False precision: a score of 412.5 against 398 is a tie. Within 20%, say it is a tie and name the tie breaker.
- Confidence at 100% for an untested idea.
- Dates on Next and Later: they are orders, not promises.
- A roadmap of features with no goal named.
