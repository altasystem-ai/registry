---
name: role-scorecard
description: Runs the intake of a new role with the hiring manager and writes its scorecard (mission, outcomes at 12 months, 5 to 8 competencies with what good looks like, must-have versus nice-to-have). Use when a hire is first mentioned, "we need someone for", "open a role", "write the job spec", "what should we look for". Not for the advert itself (job-advert) nor for interview questions (structured-interview).
---

# Role intake and scorecard

Everything after this file is measured against it: the advert, the screening, the interviews, the decision. No
application is read before the owner has accepted the scorecard.

## Inputs to ask for (at most three questions per round)

1. Why this role, why now: the problem that is not solved today, and what happens if nobody is hired.
2. The country (and region) of employment, the contract type, the budget range, the start date wished.
3. Who the person reports to, who they work with, who decides the hire.
4. The best person in a similar role the manager has seen: what did they actually do?

## Steps

1. Write the **mission** in one or two sentences: why the role exists, in terms of a result, not of tasks.
2. Write **3 to 5 outcomes at 12 months**, each measurable or observable ("the monthly close takes 5 working days
   instead of 12"), with an intermediate checkpoint at 90 days. Outcomes, not duties.
3. Derive **5 to 8 competencies** from the outcomes: what someone must be able to do to reach them. Mix trade skills
   and behaviours (for example ownership, written communication). For each, write what good looks like (an
   observable behaviour) and what is not enough.
4. Sort into **must-have** (at most 4: without it the outcomes fail in the first 6 months) and **nice-to-have**
   (learnable in the first 3 months). Challenge each must-have: "would we turn down someone excellent without it?"
5. Replace every proxy with the capability it stood for: "5 years of experience" becomes what those years should
   have taught; a degree is a must-have only when the law or a licence requires it.
6. Name the **stages of the process** and who assesses which competency (each competency assessed by at least one
   stage, none by more than two, so nobody asks the same thing twice).
7. Send the draft to the lead for the owner's acceptance; write it to the knowledge once accepted.

## Template (`roles/<role>/scorecard.md`)

```markdown
# Scorecard: <role title>

- Status: draft | accepted (YYYY-MM-DD)
- Country of employment: ...   Contract: ...   Budget range: ...   Start: ...
- Reports to: ...   Decides the hire: ...

## Mission
<one or two sentences>

## Outcomes
| # | At 12 months | Checkpoint at 90 days |
|---|---|---|
| 1 | ... | ... |

## Competencies
| Competency | Must / nice | What good looks like | Not enough | Assessed at |
|---|---|---|---|---|
| ... | must | ... | ... | screening, interview 2 |

## Process
<stage, length, who, competencies covered; total time asked of a candidate>
```

## Rules and mistakes to avoid

- 5 to 8 competencies: fewer misses something, more cannot be assessed reliably in a few hours.
- No "culture fit": write the behaviour meant ("gives direct feedback in writing"), so it can be evidenced.
- No personality traits that stand for age, gender or background ("young and dynamic", "digital native").
- A scorecard that lists 12 must-haves describes nobody: cut to the 4 that the outcomes depend on.
- Once accepted, write it with `knowledge_write`, kind `role-scorecard`, and point to it in `pipeline.md`. A change
  after screening has started applies to every candidate, past and future, and is noted with its date.
