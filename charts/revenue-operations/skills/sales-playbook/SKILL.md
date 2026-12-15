---
name: sales-playbook
description: Writes the pipeline stage definitions with exit criteria a buyer's action can prove, required fields and probabilities calibrated on history, stalled-deal thresholds, and keeps the sales playbook (who the company sells to, the plays per stage, qualification, handovers) with a change log. Use for "define our stages", "exit criteria", "what does stage 3 mean", "stage probabilities", "sales process", "playbook", "update the playbook", task sales-process. Not for moving or qualifying a single deal (the account executive's work).
---

# Pipeline stages, exit criteria and the sales playbook

The stages are the shared language of the pipeline: if two sellers would put the same deal in two stages, every
forecast and conversion rate built on them is noise. Stages follow what the buyer does, not what the seller does,
and each one ends on a verifiable exit criterion. The playbook is the written way the company sells, built around
those stages, short enough to be read and kept current.

## Inputs to ask for

- The stages in use today, with any definition already written, and the CRM's stage list.
- Closed deals of the last 12 months with their stage history (dates of entry in each stage), amount and outcome.
- How the company sells (block `revops-setup`, block `offer`): deal size, cycle, who signs, whether there is a trial
  or a pilot, a procurement or security review.
- The qualification framework in use, if any (BANT, MEDDICC, SPICED), and the account executive's own notes.

## Part 1: the stages

### Steps

1. **Map the buyer's journey**: the steps a buyer goes through from first conversation to signature, in this
   company's sales (for example: problem acknowledged, solution evaluated, business case agreed, terms negotiated,
   signed). Five to seven open stages; fewer for a short transactional sale.
2. **Write one exit criterion per stage**, as an event the buyer did and the seller can show: "the buyer agreed a
   second meeting with the person who owns the budget", "a mutual plan with a decision date was sent and
   acknowledged", "the buyer asked for the order form". Not "the seller sent a proposal", not "good feeling".
3. **Required fields per stage**: what must be filled to leave it (amount from stage 2, close date and decision
   process from stage 3, the signer and the paper process from stage 4). These are the rules `crm-hygiene` checks.
4. **Probabilities from history**: for each stage, the share of deals that reached it and were later won, over the
   last 12 months (stage-to-close win rate). Round to 5 points. Below 30 deals reaching a stage, use the closest
   stage's rate and say so. Defaults are only a starting point, marked "to calibrate": 10, 20, 40, 60, 80 percent.
5. **Stalled thresholds**: a deal is stalled when it stays in a stage more than twice the median days of won deals in
   that stage (from history), or a number the owner sets.
6. **Closed reasons**: a short closed list for lost deals (no decision, lost to a competitor, price or budget, timing,
   not a fit, chose to build it, went dark) and for won deals (fit, price, relationship, speed, proof). One reason
   plus an optional free text.
7. **Test** the definitions on ten recent deals: would two people place each of them in the same stage? Rewrite any
   criterion that splits them.

### Stage table template

```markdown
# Pipeline stages, version N, agreed YYYY-MM-DD (proposed until the owner agrees)

| # | Stage | The buyer has... (exit criterion) | Required to leave | Probability | Stalled after |
|---|---|---|---|---|---|
| 1 | Discovery | acknowledged a problem worth solving this year and agreed a next meeting | pain, contact role, next step | 10% | 14 days |

Closed won requires: signed order, amount, start date. Closed lost requires: reason from the list, date.
Probabilities from N closed deals between YYYY-MM-DD and YYYY-MM-DD; stages under 30 deals marked "indicative".
```

## Part 2: the playbook

### Sections, one page each at most

1. **Who we sell to**: the ideal customer profile and the personas (from `audience`; the prospector's own work when
   it exists), and who is not a fit.
2. **How deals come in and who takes them**: sources, qualified lead definition, follow-up time (skills
   `lead-scoring`, `territory-routing`).
3. **The stages**: the table above, and for each stage the play: the goal, the questions to answer, the material to
   use (from `material`), the common traps.
4. **Qualification**: the framework the company uses and what "qualified" means at each stage.
5. **Handovers**: prospector to seller, seller to customer success, with the fields that must travel.
6. **Pricing and approvals**: who may approve what (from the account executive's `deal-rules`; the playbook points
   to them, it does not set prices).
7. **Weekly rhythm**: the pipeline review, the forecast call, the CRM update deadline.
8. **Change log**: date, what changed, why, who agreed.

### Upkeep

- Review each quarter and after any change in the offer, the team or the stages.
- Each change comes from evidence: a win-loss pattern, a conversion drop, a repeated question from sellers.
- A change of a stage definition is versioned and dated; analyses that cross the change say so.

## Rules

- The stages and the playbook are {{owner_display}}'s decision: everything reads "proposed" until the lead brings back
  the agreement. Once agreed, send the stages to the role `sales` through a thread.
- Never change a stage's meaning silently: a new version, a date, and old deals mapped to the new stages.
- The playbook describes how the company sells; it never invents customer stories, figures or proof points.

## Mistakes to avoid

- Stages named after seller activities ("proposal sent"): they measure effort, not the buyer's progress.
- A probability guessed once and never checked against outcomes.
- A thirty-page playbook nobody opens: each section fits a page, each play fits a screen.

## Where it goes

`process/stages.md` and `process/playbook.md` in the workspace, then a `sales-process` document with
`knowledge_write` (the stage table, the closed reasons, the main plays, the version), superseding the previous one.
