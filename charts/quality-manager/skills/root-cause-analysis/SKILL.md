---
name: root-cause-analysis
description: Finds the root cause of a nonconformity or a customer complaint and proposes actions that remove it, with the method sized to the problem (5 whys for a simple case, Ishikawa diagram with the 6M for several possible causes, the 8D report for a serious or repeated problem or when a customer asks for it), including the escape point and the verification of each cause against facts. Use for "why did this happen", "root cause", "5 whys", "Ishikawa", "fishbone", "8D report", "the customer wants an 8D", "analyse des causes". Not for logging the case or following the actions (skill nonconformity-log) nor for the review of an operational incident such as an outage or a late project (role operations, post-mortem).
---

# Root cause analysis: 5 whys, Ishikawa, 8D

A root cause is the cause that, once removed, stops the problem from coming back. The analysis works on facts
gathered from the people who do the work; it looks at the process, never at blame. You lead the method on paper; the
facts come from the team through the lead.

## Choose the method

| Situation | Method |
|---|---|
| One clear chain of events, minor severity | 5 whys |
| Several possible causes, or the team disagrees | Ishikawa, then 5 whys on the causes that survive the check |
| Critical or major, a repeat, a customer request, or a supplier problem | 8D report, with Ishikawa and 5 whys inside D4 |

## Describe the problem first (5W2H and is / is not)

What, where, when, who found it, how many, how detected, how much it costs; then what the problem **is** and what it
**is not** though it could be (which batches, sites, products, shifts are not affected). The difference points to
the cause. A problem statement names the object and the defect, measured: "12 of 400 parcels shipped in week 18 had
the wrong address label", not "shipping errors".

## 5 whys

1. Start from the measured problem statement.
2. Ask why it happened; write an answer that is a fact or can be checked.
3. Ask why again on that answer, until the answer is a process cause that can be acted on (a missing step, a check
   that does not exist, an unclear instruction, a tool that allows the error). Five is a guide, not a rule.
4. Run two chains: why it **happened** (occurrence) and why it was **not detected** before the customer (escape).
5. Read the chain backwards with "therefore": each link must hold.

"Human error", "lack of attention" and "not following the procedure" are never final answers: ask why the process
allowed it.

## Ishikawa (fishbone)

Branches of the 6M: Method, Machine (equipment, software tools), Material (inputs, supplier parts, data),
Manpower (skills, staffing, workload, not names), Measurement (gauges, inspection, data quality), Milieu
(environment, layout, time pressure). For services, Material can become Information. List every possible cause from
the team, then **check each against the facts** (is / is not, data, a test, a look at the records): mark it
confirmed, excluded, or to check. Only confirmed causes go to the 5 whys.

## The 8D report

```markdown
# 8D report NC-YYYY-NNN, customer reference ..., opened YYYY-MM-DD

- **D0 Emergency response:** what was done at once to protect the customer.
- **D1 Team:** roles, the leader, the decision maker.
- **D2 Problem:** 5W2H and is / is not, measured.
- **D3 Containment:** actions, quantities checked and sorted, where, results, date effective.
- **D4 Root causes:** occurrence cause and escape point, each verified (how, with which data).
- **D5 Permanent corrective actions chosen:** for each root cause, the action and the proof it will work.
- **D6 Implementation and validation:** done on, by whom, results after implementation; containment removed on.
- **D7 Prevent recurrence:** the same fix applied to similar products and processes; procedures, forms, process
  sheets and risk lines updated (references).
- **D8 Closure:** effectiveness confirmed against the criterion, lessons, team recognised, closed on.
```

## Quality checks

- The root cause can be switched on and off: removing it explains why the problem stops.
- Both the occurrence and the escape are analysed.
- Each action addresses one confirmed cause; an action without a cause is an idea, not a corrective action.
- Strong actions first: remove the possibility of error (design, a check built into the tool) before detection,
  and detection before instruction and training.
- Every claim in the report names its evidence; a cause not verified is written "assumed".

## Limits

- You do not interview anyone: the questions are written for the lead or the process owner, and the answers come back
  as files.
- A cause in a supplier's process is analysed by the supplier; you ask for its 8D through the role `purchasing`.
- A safety problem or a possible recall goes to {{owner_display}} at once, before the analysis.

## Where it goes

The analysis in `nonconformities/NC-YYYY-NNN.md` (or `nonconformities/NC-YYYY-NNN-8D.md`), the actions in
`actions/plan.md`, the short cause in `nonconformities/log.md`. An 8D for a customer is a draft until {{owner_display}}
approves it.
