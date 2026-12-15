---
name: lead-scoring
description: Designs and checks the lead scoring model (fit score from firmographic and role criteria, engagement score from behaviour with decay), the lifecycle stages from lead to qualified lead to deal with their definitions agreed between marketing, prospecting and sales, the follow-up times, recycling rules, and back-tests the model on past leads. Use for "lead scoring", "MQL", "SQL", "which leads should sales call first", "lead qualification rules", "follow-up time", "our leads are bad", task routing. Not for who receives a lead (skill territory-routing), nor for building target lists (the prospector's work).
---

# Lead scoring, qualification stages and follow-up times

Scoring answers one question: which leads deserve a seller's time first. It has two independent parts, fit (is this
the kind of company and person who buys) and engagement (are they showing interest now), and it is worth keeping
only if it is checked against which leads actually became deals.

## Inputs to ask for

- The leads export of the last 6 to 12 months with their attributes (country, industry, size, role, source) and
  their outcome (converted to a deal, deal won), and the activities the CRM or the marketing tool records (forms,
  meetings booked, pricing page visits, trial sign-ups, e-mail replies), with dates.
- The ideal customer profile (block `audience`, the prospector's `icp` document when it exists).
- The current definitions of a qualified lead, if any, and the complaints about lead quality, in the words of those
  who made them.

## Steps

1. **Lifecycle stages**: write one definition each, agreed by the roles that use them:
   - **Lead**: a person with a work contact who entered the base.
   - **Marketing qualified lead (MQL)**: fit and engagement above the thresholds.
   - **Sales accepted lead (SAL)**: a seller or prospector reviewed it and accepted to work it, within the follow-up
     time.
   - **Sales qualified lead (SQL)**: a first conversation confirmed a need, a role in the decision and a time frame;
     a deal is created.
   - **Recycled** and **disqualified**, with reasons from a closed list.
2. **Fit score (0 to 50)**: three to six criteria from the ideal customer profile (industry, size band, country,
   role or seniority, technology used). Weight them from the data: for each value, the lead-to-deal rate against the
   overall rate. A disqualifier (a student address, a competitor, a country not served) sets fit to zero.
3. **Engagement score (0 to 50)**: actions weighted by intent (a demo request or a pricing page visit above an
   article read), each with a decay (for example half the points after 30 days, none after 90). Cap repeated actions.
4. **Thresholds**: MQL when fit is at least A and engagement at least B. Read the grid of fit x engagement: high fit
   and low engagement goes to the prospector's outbound, low fit and high engagement to a nurture path, not to a
   seller.
5. **Back-test**: score the leads of a past period with the model, then compare deciles: the share of leads that
   became deals should rise steeply from the lowest to the highest decile. Report the lift of the top decile (its
   conversion / overall conversion) and the share of all deals the MQLs captured. A model with no lift is rewritten,
   not tuned.
6. **Follow-up times (service levels)**: time from MQL to first touch (hours for inbound demo requests, one working
   day for others), from SAL to SQL decision (a set number of days), and what happens when a time is missed
   (reassignment, alert to the lead role).
7. **Recycling**: a disqualified or no-answer lead returns to nurture with a reason and a date; it can become an MQL
   again only on new engagement.
8. **Review**: each quarter, compare MQL to SQL and SQL to won rates with the back-test; propose changes with their
   evidence.

## Template

```markdown
# Lead scoring model, version N (proposed until the owner agrees)

## Lifecycle stages and definitions (who agrees, who moves a lead)
## Fit criteria and points
| Criterion | Value | Points | Lead-to-deal rate (n) |
## Engagement actions, points and decay
## Thresholds and the fit x engagement grid (what happens in each cell)
## Follow-up times and what happens when missed
## Back-test on leads YYYY-MM to YYYY-MM: conversion by decile, lift, share of deals captured
## Change log
```

## Rules

- The score is a sorting aid, never a reason to ignore a lead who asked to talk to someone.
- Criteria use only data the company may hold and that the work needs; no score on sensitive personal traits.
- Definitions are agreed by the roles concerned and decided by {{owner_display}}; the CRM setting is changed by a
  person with the rights.

## Mistakes to avoid

- Points guessed in a meeting and never checked against outcomes.
- One blended score that hides whether a lead is a good fit or just busy.
- Engagement that never decays: last year's webinar is not interest today.

## Where it goes

`rules/scoring.md` in the workspace, then a `routing-rules` document with `knowledge_write` (definitions,
thresholds, follow-up times, the back-test summary), superseding the previous one.
