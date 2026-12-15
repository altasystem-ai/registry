---
name: scope-estimate
description: Writes the scope of work (statement of work) of an engagement and its estimate from the agency's rate card, with a work breakdown by phase and deliverable, three-point hours per role, contingency, assumptions, exclusions, revision rounds, acceptance criteria and payment schedule, and shows the margin the price gives. Use for "estimate", "quote", "scope of work", "SOW", "how much should we charge", "how many hours", "retainer proposal", "fixed price or time and materials". Not for a request added to a signed scope (skill scope-change) nor for a new prospect's sales proposal (role sales).
---

# Scope of work and estimate from the rate card

The estimate is built bottom-up from the work, in hours per role, then priced with the agency's rate card. The price
is the owner's decision; the estimate shows what it covers and what margin it leaves.

## Inputs to ask for

- The confirmed brief-back (skill `brief-intake`); without it, write the assumptions in full.
- The rate card file in `inbox/` (roles, hourly or daily rates, currency, any minimums) and the date it applies from.
- The team that would do the work, and comparable past jobs with their actual hours (from the timesheet export).
- The engagement type wanted: fixed price, time and materials, or a monthly retainer.

## Steps

1. **Work breakdown.** Phases (discovery, concept, production, review, delivery, project management), then
   deliverables, then tasks small enough to estimate (between 2 and 40 hours each). The breakdown covers 100 % of the
   work: nothing billable lives outside it.
2. **Three-point hours.** For each task and role: optimistic, most likely, pessimistic. Expected = (O + 4 x M + P) / 6.
   Use past actuals where they exist and say so; a task never done before gets a wider range.
3. **The hidden work.** Add what every estimate forgets: internal reviews, client feedback rounds (the number
   included, from `agency-setup`), meetings and reports, file preparation and handover, account and project
   management (commonly 10 to 15 % of production hours: use the agency's own share if the timesheet shows it).
4. **Contingency.** From the spread of the three points, not a flat percentage: the sum of (P - O) / 6 per task gives a
   standard deviation; a contingency of about one deviation covers most outcomes. State it as a line.
5. **Price with the rate card.** Hours x the rate of each role. Show the total at the card, then the internal cost
   (cost rates from finance, when given) and the margin. A fixed price carries the contingency; time and materials
   shows a range and a cap to agree.
6. **Retainer variant.** For a monthly retainer: the hours per month by role, what they buy (a menu of typical
   deliverables with their hours), the rule for unused hours (lost, carried one month, or credited), and the rule
   when the month runs over.
7. **Assumptions and exclusions.** Every assumption that, if false, changes the price. Every exclusion the client
   might assume is included (stock images, media spend, hosting, translations, extra rounds, travel).
8. **Acceptance.** What "done" means for each deliverable, how long the client has to approve, and what silence
   means.
9. **Payment schedule.** Deposit and milestones for a project, monthly in advance for a retainer, as the agency's
   terms say; the terms themselves belong to finance and legal.

## Template

```markdown
# Scope of work and estimate: <client>, <engagement>  (YYYY-MM-DD, rate card of <date>)
**Total at the rate card.** <amount> (<low> to <high>), <hours> hours. Margin at cost: <x %> against the target <y %>.
**Decisions for the owner.** <fixed price or T&M, contingency kept or not, any discount proposed>
## Objective and deliverables  (from the brief-back of <date>)
## Work breakdown and hours
| Phase | Deliverable / task | Role | O | M | P | Expected | Source |
|---|---|---|---|---|---|---|---|
## Price
| Role | Hours | Rate | Amount |
|---|---|---|---|
| Contingency | | | |
| Total | | | |
## Included revision rounds
## Assumptions
## Exclusions
## Acceptance criteria
## Timeline and inputs owed by the client
## Payment schedule
```

## Quality checks

- The sum of the lines equals the total; rates are exactly those of the card, with its date.
- Hours that come from a past job name the job; hours from judgement are marked "estimate".
- Every phase has project management in it; every deliverable has its review and feedback rounds.
- The margin is computed, and a price below the target margin is flagged, never quietly accepted.

## Limits

A discount, a rate outside the card or a fixed price below the estimate is a proposal for {{owner_display}}, with its
effect on the margin. The scope is a draft until the owner signs it. Written in `clients/<client>/sow-YYYY-MM-DD.md`,
then as the knowledge document `scope-of-work` (total, hours, margin, decisions, never a person's cost).
