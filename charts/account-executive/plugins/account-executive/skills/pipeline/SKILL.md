---
name: pipeline
description: Keeps the pipeline of the space: one file per deal, stage definitions with exit criteria and probabilities, stalled deal rules, and a next action with a date on every open deal. Use for "add this deal", "move to stage", "update the pipeline", "where are we with", "which deals are stuck", and after any deal news. Not for the weekly forecast numbers (forecast).
---

# Keeping the pipeline

The pipeline is a list of promises with dates. It is true only if every line has a next action and a date, and if a
deal moves only when its exit criteria are met.

## The stages (write them once in `stages.md`)

Propose these to the owner on first use, adapted to the offer; the owner confirms them through the lead. When the
space has the role `revops`, its agreed stage definitions and probabilities replace these defaults.

| Stage | Exit criteria (all true to move on) | Probability |
|---|---|---|
| 1 Discovery | meeting held; a pain stated by the buyer; a next meeting dated | 10% |
| 2 Qualified | MEDDICC 10/14 or BANT complete; economic buyer named | 25% |
| 3 Solution | buyer agreed the scope and the success criteria; decision process written | 40% |
| 4 Proposal | proposal sent by the owner; buyer reviewed it in a meeting | 60% |
| 5 Commit | verbal yes from the economic buyer; paper process known; signature date set | 80% |
| Won / Lost | signed, or a written no, or dropped | 100% / 0% |

## The pipeline file

```markdown
# Pipeline, updated YYYY-MM-DD

| Deal | Stage | Amount | Close date | Next action | Date | Days in stage | Flags |
|---|---|---|---|---|---|---|---|
| <company> | 3 | 4 800 | 2027-02-15 | owner sends proposal | 2026-12-18 | 9 | |
```

## Stalled deal rules

Flag a deal when any of these is true:

- no next action, or its date is past;
- no contact with the buyer in 14 days;
- in the same stage for more than twice the usual time of that stage (or 30 days when unknown);
- close date moved twice (a slipped deal);
- no economic buyer named at stage 3 or later.

For each flagged deal, propose one of: a dated action to revive it (a specific question, a new person to reach), a
close date and stage corrected to the truth, or closing it as lost. A deal flagged three weeks in a row is proposed
for closing.

## Steps on each change

1. Update `deals/<company>.md`: what happened, the date, the new scores.
2. Check the exit criteria of the current stage before moving it. If one is missing, the deal stays and the missing
   criterion becomes the next action.
3. Update the line in `pipeline.md`; amount from the proposal or the offer, never a guess.
4. When a deal reaches stage 2 or changes stage after that, refresh its `deal-brief` document.

## The deal file

```markdown
# <company>
- Contacts: <name, role, champion | economic buyer | user>
- Source: ... | Amount: ... | Close date: ... | Stage: ...
- Next action: <what>, <who>, <date>

## Qualification
(see deal-qualify)

## Log
- YYYY-MM-DD: <meeting or message>, <what changed>
```

## Mistakes to avoid

- A close date set at the end of the month by default.
- Keeping dead deals to make the pipeline look full.
- A stage moved because a meeting went well, not because a criterion was met.
