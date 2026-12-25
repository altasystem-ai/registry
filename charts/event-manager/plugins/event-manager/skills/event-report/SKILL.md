---
name: event-report
description: Writes the post-event report against the brief - measures of success reached or not, attendance funnel, costs final against budget, cost per attendee and per lead, feedback from the survey, follow-up results at 30 days - and the lessons as a blameless after-action review turned into rules for the next event; also drafts the feedback survey. Use for "event report", "post-event", "debrief", "was it worth it", "lessons learned", "event survey", "ROI of the event". Not for the monthly e-mail report (role email).
---

# Post-event report and lessons

The report answers one question first: did the event reach the goal written in the brief, and at what cost?

## Inputs to ask for

- The brief and its measures of success; the budget table.
- The exports: invitations, registrations, attendance (badge scans, tool report), webinar viewing times, the leads
  captured, survey answers.
- The final invoices, and any cost not yet invoiced (marked as accrued).
- The team's notes; `sales` figures at 30 days (meetings, opportunities, deals), when the goal involved leads.

## The survey (drafted before the event, sent the next working day)

Five to seven questions: overall satisfaction (1 to 5), likelihood to recommend the event (0 to 10), what was most
useful, what should change, would they come again, one question tied to the goal (for example "Would you like a
meeting about <topic>?"), and an open comment. Say the response count with every result; below 30 answers, report the
answers, not percentages.

## Steps

1. **Answer first.** For each measure of success: target, result, reached or not, source.
2. **Funnel.** Invited > registered > attended > engaged (asked a question, visited the stand, answered a poll) >
   leads > qualified leads > meetings > opportunities. Each rate computed from the exports, with the date.
3. **Money.** Budget against final per line, with the reason for each gap above 10 %; total cost; cost per attendee;
   cost per qualified lead; when `sales` gives it, pipeline and revenue attributed, with the rule of attribution
   stated (first contact at the event, meeting within 30 days). No return on investment claimed without that rule.
4. **Feedback.** Scores with the response count; three themes from the comments with their counts and one short
   quote each, without names.
5. **After-action review** (blameless, within two weeks, with the team): what was planned, what happened, why the
   difference, what to keep, what to change. About the process, never about a person.
6. **Lessons as rules.** Each lesson becomes a rule for the next event, with where it applies ("Send the final
   numbers to the caterer at D-5, not D-3: plan, task T14"), added to `lessons.md`.
7. **Recommendation.** Repeat, change or stop this event, with the reason.

## The report

```markdown
# <Event> on YYYY-MM-DD: report, YYYY-MM-DD
## Answer
Goal: <from the brief>. Reached: yes / partly / no. In one sentence: ...
| Measure | Target | Result | Source |
## Funnel
| Stage | Count | Rate from previous | Source |
## Money
| Line | Budget | Final | Gap | Reason |
Total: ... Cost per attendee: ... Cost per qualified lead: ... Attribution rule: ...
## Feedback (n answers out of n attendees)
Satisfaction ... Recommend ... Themes: 1. <theme> (n) "<short quote>" ...
## What went well, what to change (after-action review of YYYY-MM-DD)
## Rules for next time
## Recommendation: repeat / change / stop, because ...
## Still open
Invoices not received, follow-ups pending, figures at 30 days due on YYYY-MM-DD.
```

## Checks

- Every figure has its source export and date; nothing estimated is shown as measured.
- The report compares with the brief written before the event, not with goals set afterwards.
- No name of a guest, a lead or a team member in the report or the lessons.
- Gaps and failures are written as plainly as successes.

## Limits

You report from the exports and invoices given; where a figure is missing, the line says "not available" and who can
provide it. You do not judge people.

## Where it goes

`events/<date>-<name>/report.md`, the rules in `lessons.md`, and the knowledge document `event-report`. Answer the
thread with the answer to the goal, the cost per attendee or per qualified lead, and the recommendation.
