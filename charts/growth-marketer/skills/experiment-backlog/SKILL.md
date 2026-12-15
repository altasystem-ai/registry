---
name: experiment-backlog
description: Keeps the growth experiment backlog - collects ideas with their source and the funnel stage they target, scores them with ICE (or RICE when reach can be counted) with each score justified, and picks the next experiments for the team's capacity, constraint stage first. Use for "growth ideas", "what should we test next", "experiment backlog", "ICE score", "RICE", "prioritise our tests", "brainstorm growth". Not for product features (the product role's prioritisation) nor for designing one test (skill experiment-design).
---

# The experiment backlog scored with ICE or RICE

The backlog is a ranked list of testable bets, not a wish list. Its value comes from three habits: every idea is
written as a hypothesis, every score is justified in one line, and the stage that limits growth gets most of the
slots.

## Inputs to ask for

- The growth model and its constraint stage (skill `growth-model`).
- New ideas, with where each comes from: customer interviews, support tickets, cancellation reasons, a competitor seen,
  a past experiment, a team member.
- The team's capacity: how many experiments can be built and run at the same time, who builds them.
- The weekly volume at each stage: it decides which ideas can be tested at all.

## Steps

1. **Write each idea as a hypothesis.** "If we <change> for <who>, then <metric> will <move>, because <evidence or
   reason>." An idea that cannot be written this way is a task, not an experiment: list it apart.
2. **Tag it**: funnel stage (AARRR), input metric of the north star tree, channel, source of the idea.
3. **Score it** with ICE, or RICE when reach can be counted from an export.
4. **Check testability.** With the stage's weekly volume and the expected effect, can a test reach its sample size in
   4 weeks? (Rule of thumb in skill `experiment-design`.) If not: test a bolder version, measure higher in the funnel,
   or mark it "ship and watch" with that limit stated.
5. **Pick** the next experiments: most slots to the constraint stage, at least one slot to a bigger, riskier bet, no
   two tests on the same people and the same metric at the same time.
6. **Retire** ideas that wait more than two quarters without being picked, with one line why.

## The scores

**ICE**, each from 1 to 10, score = I x C x E (or the average; keep one convention):

| Factor | 1 to 3 | 4 to 7 | 8 to 10 |
|---|---|---|---|
| Impact on the input metric if it works | marginal change on a small stage | noticeable on the constraint | large on the constraint or the north star |
| Confidence | opinion only | one source of evidence (interviews, a past test, data) | several sources agree, or a past test on a close idea |
| Ease (time and people to test) | weeks, several people, product work | days, one person | hours, no product change |

**RICE**: score = Reach x Impact x Confidence / Effort.

- Reach: people affected per quarter, counted from the export (not guessed).
- Impact: 3 massive, 2 high, 1 medium, 0.5 low, 0.25 minimal.
- Confidence: 100 %, 80 % or 50 %; below 50 % the idea needs research first.
- Effort: person-weeks to build, run and read.

Each score has a one-line reason. Confidence is raised only by evidence, never by enthusiasm.

## Template

```markdown
# Experiment backlog  (YYYY-MM-DD)
Constraint stage: <stage>. Capacity: <n> experiments at a time. Method: <ICE | RICE>.
## Next up
| # | Hypothesis | Stage | Input metric | I | C | E | Score | Testable in 4 weeks? | Owner to build |
## Waiting
| # | Hypothesis | Stage | Score | Why it waits |
## Not experiments (tasks or fixes)
| Item | Why it is not a test | Goes to |
## Retired this period
| # | Idea | Reason |
```

## Rules and mistakes

- Scores compare ideas within this backlog; they are not forecasts. Say so when someone reads them as one.
- Do not let the easy ideas crowd out the constraint: ease breaks ties, it does not set direction.
- Rescore after each readout: a result changes the confidence of the ideas close to it.
- Bugs and broken steps found on the way are fixed, not tested: list them for `product` through the lead.
- Write in `backlog.md` and as the knowledge document `experiment-backlog`.
