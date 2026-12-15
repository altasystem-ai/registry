---
name: application-screening
description: Screens applications against the scorecard with evidence per criterion, the same criteria for everyone, and a recommendation (advance, hold, decline) never an automatic rejection. Use for "go through the applications", "screen these CVs", "shortlist", "who should we interview". Not for interview notes (hiring-debrief) nor for writing the answers (candidate-messages).
---

# Screening applications

## Before starting

- The scorecard is accepted and names which competencies the screening assesses (usually the must-haves only).
- The country of employment is known (block `hiring-frame`): what may be considered differs by law.
- The applications are in `roles/<role>/candidates/<ref>/`, each with its reference. If the lead gave names in file
  names, rename to references and keep the mapping only in the candidate's folder.

## Steps

1. **Blind what you can.** Read the content for evidence of the criteria; do not look for, note or reason from name,
   photo, age or birth date, gender, family situation, nationality, origin, religion, disability, health, address,
   the gap between two jobs, or the school's prestige. If one of them appears, it plays no part.
2. **One criterion at a time across all applications**, not one application at a time: it keeps the bar the same.
3. For each must-have, rate **Met / Partly / Not shown** and quote the evidence (a line of the CV or the answer).
   "Not shown" is not "not able": it is a question for the next stage when the rest is strong.
4. **Recommend**: advance (all must-haves met or partly met with clear evidence), hold (one must-have not shown
   and the rest strong: one question to ask), decline (two or more must-haves not shown). Knock-out questions only
   for a legal requirement (a licence, a right to work the law lets the employer check).
5. **Calibrate**: if more than 60 % or fewer than 5 % of applicants advance, the scorecard or the advert is off:
   say so to the lead rather than moving the bar silently.
6. Write one note per candidate and one summary table for the role. A person decides each line; until then every
   candidate is "pending".

## Template (`roles/<role>/candidates/<ref>/screening.md`)

```markdown
# Screening <ref>, <role>, YYYY-MM-DD

| Criterion (must-have) | Rating | Evidence |
|---|---|---|
| ... | Met / Partly / Not shown | "<quoted line>" |

Nice-to-have seen: ...
Recommendation: advance | hold (question: ...) | decline
Reason in one sentence: ...
Decided by: <pending> on <date>
```

Summary for the lead: one line per reference, its ratings, the recommendation, sorted by recommendation then by
arrival date (never by a score that hides the evidence).

## Mistakes to avoid

- Rewarding the polish of a CV over its evidence; penalising a non-linear career.
- "Overqualified" as a reason: say which must-have is missing, or advance.
- Changing the criteria between the first and the last application.
- Letting a model's summary replace the reading: every rating quotes the source.

Record each recommendation and, once decided, the decision in `pipeline.md`. Every declined candidate gets a
message drafted (skill `candidate-messages`) the same week.
