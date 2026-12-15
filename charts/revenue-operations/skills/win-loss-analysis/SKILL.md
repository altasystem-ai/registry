---
name: win-loss-analysis
description: Analyses the patterns across all deals closed in a period: win rate by segment, size, source, competitor and stage reached, the loss reasons coded against a closed list, the buyer's words grouped into themes, and the changes to the playbook, the ideal customer profile or the offer they suggest; prepares the buyer interview guide. Use for "why do we lose", "win rate", "loss reasons", "quarterly win-loss", "competitive losses", "no decision", task analysis. Not for the review of a single closed deal (the account executive's work, an input here).
---

# Win and loss patterns

One lost deal is an anecdote; thirty coded the same way are evidence. The analysis reads every deal closed in a
period, codes why it ended the way it did from the best source available, and turns the patterns into a few
changes the company can make.

## Inputs to ask for

- Deals closed (won and lost) in the period: segment, size, source, owner, stage reached, cycle, competitor if any,
  close reason and close note.
- The account executive's win and loss reviews, the notes of buyer interviews, early churn reasons from customer
  success (role `success`), all as files.
- The closed list of reasons in force (`process/stages.md`).

## Steps

1. **Scope**: all closed deals of the period that reached at least the first qualified stage. Deals lost at the
   first stage are counted apart (qualification, not competition).
2. **Code each deal**: one primary reason from the closed list, the stage where it was lost, the competitor or
   alternative (another vendor, doing nothing, building it themselves). Use the best source per deal and note it:
   buyer interview, then the seller's review, then the CRM field. When the CRM reason and the review disagree, code
   from the review and list the disagreement.
3. **Rates**: win rate on decided deals (won / (won + lost)) overall and by segment, deal size band, source, owner,
   competitor and stage reached. Counts beside each rate; below 30 deals, "indicative". Compare with the previous
   period.
4. **Losses by reason and stage**: a table of reason x stage. "No decision" is its own line and often the largest:
   it points at qualification and the business case, not at a competitor.
5. **Themes from words**: group the buyers' own words (from interviews and reviews) into five to eight themes; for
   each, the number of deals and two short quotes in the buyer's words, without names.
6. **What it means**: three to five findings, each with its evidence and the change it suggests: a stage exit
   criterion, a qualification question, a play against a competitor, a segment to stop pursuing, an offer gap for
   the product role. Name who would decide each change.
7. **Interview plan**: for the next period, the deals worth an interview (recent, decided, a mix of won and lost,
   large or typical), and the guide below. Interviews are run by a person, ideally not the seller who worked the deal.

## Buyer interview guide (20 minutes, after the decision)

```markdown
1. What problem were you trying to solve, and why then?
2. Who was involved in the decision, and how did you decide?
3. Which options did you consider, including doing nothing?
4. What made the option you chose stand out? What nearly made you choose another?
5. How did our offer, price and way of working compare?
6. At what moment did the decision become clear?
7. What one thing could we have done differently?
```

## Template

```markdown
# Win-loss analysis, deals closed YYYY-MM-DD to YYYY-MM-DD

**Win rate N% on N decided deals (previous period N%). Main loss reason: <..> (N deals).**

## Win rate by segment, size, source, competitor, stage reached (rate, n)
## Losses by reason and stage
## Themes in the buyers' words (theme, deals, two quotes)
## Findings and proposed changes (evidence, change, who decides)
## Interviews to run next period
## Sources and coding notes (share of deals coded from interviews, reviews, CRM only)
```

## Rules

- Never quote a buyer by name or company in the knowledge document; quotes are short and anonymous.
- A finding needs several deals behind it; a single striking loss goes in the notes, not in the findings.
- Patterns by seller are shown to {{owner_display}} only with their context and sample size, as material for
  coaching, never as a verdict.

## Mistakes to avoid

- Trusting the CRM's loss reason alone: "price" is often the polite answer for "no clear value".
- Studying only losses: wins say what to repeat.
- Changing the playbook on one quarter of a handful of deals.

## Where it goes

`analyses/YYYY-MM-DD-win-loss.md` in the workspace, then a `revenue-analysis` document with `knowledge_write` (win
rates, reasons, themes, proposed changes), superseding the previous win-loss one.
