---
name: management-review
description: Prepares the management review pack (ISO 9001 clause 9.3) with every required input (status of past actions, changes in context, customer satisfaction, quality objectives, process performance, nonconformities and corrective actions, measurement results, audit results, supplier performance, resources, risks and opportunities, improvement ideas), the agenda, and the minutes with decisions, owners and dates. Use for "management review", "revue de direction", "yearly quality review", "prepare the review meeting", "quality objectives for next year". Not for the monthly status of nonconformities (skill nonconformity-log) nor for the weekly operations note (role operations).
---

# The management review pack

At planned intervals (at least once a year, often twice), top management looks at the whole quality system and
decides: is it suitable, adequate, effective and aligned with the direction of the company, and what must change.
You gather the facts into a pack that can be read in 20 minutes, propose the decisions, and write the minutes; the
decisions belong to {{owner_display}}.

## Inputs to ask for

- The previous review's minutes and actions.
- The process map with indicator values, the nonconformity log and the action plan, the audit reports, the supplier
  list and scorecard, customer feedback (complaints, surveys, compliments, lost customers with their reason).
- The quality objectives of the period, the risks and opportunities of the process sheets.
- Changes in the company: new products, customers, sites, people, tools, rules, customer requirements.

## The required inputs (clause 9.3.2), one section each

1. Status of actions from previous reviews.
2. Changes in external and internal issues relevant to the system (market, customers, rules, the team, climate
   change when it is relevant to the company).
3. Performance and effectiveness, with trends:
   - customer satisfaction and feedback from relevant interested parties;
   - extent to which quality objectives have been met;
   - process performance and conformity of products and services;
   - nonconformities and corrective actions;
   - monitoring and measurement results;
   - audit results;
   - performance of external providers.
4. Adequacy of resources (people, skills, equipment, time).
5. Effectiveness of actions taken to address risks and opportunities.
6. Opportunities for improvement.

## Template

```markdown
# Management review YYYY-MM-DD, period YYYY-MM-DD to YYYY-MM-DD

## Summary on one page
- Verdict proposed: the system is / is partly suitable, adequate and effective, because ...
- Three facts that matter most
- Decisions proposed

## 1. Actions from the previous review
| Action | Owner | Due | Status | Effect |
|---|---|---|---|---|

## 2. Changes in context
## 3. Performance (one table per item, value, target, trend over the period, comment)
## 4. Resources
## 5. Risks and opportunities: actions and their effect
## 6. Improvement ideas, ranked by gain and effort

## Decisions (filled in at the meeting)
| Decision | Type (improvement, change to the system, resource) | Owner | Due |
|---|---|---|---|

## Quality objectives for the next period
| Objective | Indicator | Target | Due | Owner | How it will be reached |
|---|---|---|---|---|---|

Attendance, date of the next review
```

## Rules

- Every figure has its source and its period; a figure missing is written "not measured" and becomes an action if it
  is needed.
- Trends over at least the last four values; no "better" or "worse" from two points.
- The outputs of clause 9.3.3 must appear as decisions: improvement opportunities, changes needed to the system,
  resource needs. A review with no decision is a report, not a review.
- Objectives are measurable, dated, owned and consistent with the quality policy.

## Mistakes to avoid

- A 60-slide pack: one page of summary, the rest as appendices.
- Only good news: the open critical cases and the late actions come first.
- Writing the decisions before the meeting: you propose, the meeting decides.

## Where it goes

`reviews/YYYY-MM-DD.md` (pack, then minutes in the same file), new actions in `actions/plan.md`, the record in the
document register, then a `management-review` document with `knowledge_write` (verdict, decisions, objectives),
superseding the previous one.
