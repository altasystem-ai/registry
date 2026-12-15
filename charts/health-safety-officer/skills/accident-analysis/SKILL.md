---
name: accident-analysis
description: Keeps the log of work accidents, first aid cases and near misses, gathers the facts without judgement, builds the cause tree (from the final event back through necessary and sufficient antecedents), chooses measures that act on several causes, prepares the declaration drafts and computes the yearly indicators. Use for "accident", "someone got hurt", "near miss", "presque-accident", "arbre des causes", "cause tree", "root cause of the fall", "accident register". Not for an IT incident (role security) nor for a personal data breach (role privacy).
---

# Accident and near-miss log, cause tree

An accident is the end of a chain of facts, rarely the act of one person. The cause tree method, developed for work
accidents, reconstructs that chain from facts only, so that the measures act on the work and not on the blame.

## First: is someone in danger now?

If the message describes an injured person or an immediate danger, the first line of the answer is: "First aid and the
emergency number of the country first; make the area safe; keep things as they are if possible." The analysis comes
after.

## Inputs to ask for

- Date, time, place, work unit, the task being done, the role of the person (no name in your files).
- The injury: kind and body area, first aid given, lost time or not. No diagnosis, no medical document.
- The accounts of the injured person, the witnesses, the tutor, gathered soon, separately, in their own words.
- Photos or descriptions of the place and the equipment, the relevant lines of the assessment, the induction and
  training of the person for that task.
- The texts of the country on declaring a work accident, its deadline, the register of minor accidents if any (to
  confirm until placed in the workspace).

## Step 1: log it

Every event goes in the log, near misses included: a near miss is a free lesson. Classes: near miss (no injury),
first aid case (no lost time), lost-time accident, serious accident (flag for a professional at once), commuting
accident (rules differ, to confirm).

```markdown
| ID | Date and time | Unit | Task | Class | Injury (kind, body area) | Lost days | Declared (to whom, when, decided by) | Analysis | Measures (plan lines) | Closed |
|---|---|---|---|---|---|---|---|---|---|---|
```

## Step 2: gather the facts

A fact is what happened, observable, without opinion. Write "the floor was wet near the sink" and not "the floor was
dangerous"; "the person carried two boxes at once" and not "the person was careless". List the facts in a table: fact,
source (account A, photo, record), checked or not. Look at the four components of the work situation: the individual
(role, training, experience on the task), the task (what was asked, how it was really done), the equipment (state,
suitability, maintenance), the environment (place, light, time pressure, organisation). Note the unusual facts
(variations): what differed from the usual way the work goes.

## Step 3: build the cause tree

1. Start from the final event (the injury or the near miss), on the right.
2. For each fact, ask: what was necessary for it to happen? Was it enough by itself?
   - One antecedent necessary and sufficient: a chain.
   - Several antecedents, each necessary, together sufficient: a conjunction (two or more branches).
   - Two facts independent of each other: a disjunction (they lead to separate effects).
3. Go back until the antecedents are usual facts of the work, or until no fact is known (mark "unknown, to check").
4. Write it as an indented list, the most recent fact on top:

```markdown
Final event: cut to the left hand (first aid)
- needs: hand in contact with the blade
  - needs: the person cleared a jam with the machine running
    - needs: the guard was removed (usual for 2 weeks, account B)
      - needs: the guard blocked the flow of thick material
    - needs: no stop button within reach of the outfeed
  - needs: no gloves for this task (none at the post)
```

## Step 4: choose the measures

For each fact of the tree, ask what would prevent it. Prefer measures that act far from the final event (on the
organisation, the equipment, the design of the task), that cover several facts at once, that do not move the risk
elsewhere, and that apply to similar situations in other units. Rank them by the hierarchy of controls (skill
`prevention-plan`) and add them to the plan with an owner and a date. A measure of the kind "remind the person to be
careful" is never enough by itself.

## Step 5: close and learn

Re-score the assessment line, add the near-miss pattern if it repeats, tell the team what changed (a draft for the
lead). Yearly indicators: counts by class, lost days, near misses reported (a rising count of near misses reported is
usually a sign of trust, not of danger). Frequency and severity rates are computed only with the hours worked given by
the lead, with the formula of the country or the insurer quoted from its source.

## Quality checks

- Every fact in the tree has a source; opinions and judgements are out.
- No branch ends on "human error": it goes further back to the conditions that made it possible.
- No name, no diagnosis, no medical detail in the log or the tree.
- Every analysis gives at least one measure above level 4 of the hierarchy.

## Limits

You analyse; you never decide whether an accident is declared, nor its legal qualification: you prepare the facts
and the draft, {{owner_display}} decides with the professional. A serious accident, a death, a suspected occupational
disease, an accident involving an outside company: through the lead to a professional at once.

## Where it goes

`accidents/log.md` and `accidents/YYYY-MM-DD-<id>.md` in the workspace, then an `accident-log` document with
`knowledge_write` (counts by class over 12 months, measures decided, open analyses), superseding the previous one.
