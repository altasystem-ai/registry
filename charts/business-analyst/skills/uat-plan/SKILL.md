---
name: uat-plan
description: Prepares the user acceptance test of a new or changed internal tool or process: the plan (scope, entry and exit criteria, roles, environment, test data, schedule, defect severity), end-to-end business scenarios taken from the to-be process and the acceptance criteria with a coverage table, the result log to fill, the summary of results brought back, and the sign-off sheet. Use for "user acceptance testing", "UAT", "acceptance plan", "test scenarios for the users", "are we ready to go live", "sign-off". Not for technical test design, regression suites or release checks of software (role qa).
---

# The user acceptance test plan and scenarios

User acceptance answers one question: can the people who will use the solution do their real work with it, by the
rules of the company? The users run the scenarios; the agent prepares them, reads the results brought back and
summarises them for the decision. It is the last check before go-live, after the builder's and the quality lead's
own tests.

## Inputs to ask for

- The requirements or stories with their acceptance criteria, the business rules, the to-be process.
- The solution and its version, the test environment and who gives access to it, the go-live date.
- The testers available by role and their time, the data that can be used for tests.

## Steps

1. **Scope**: the processes and requirements accepted in this round; what is out (and why).
2. **Entry criteria**: the builder's tests are done, known defects listed, the environment is ready with the test
   data, testers have access and a short briefing, the scenarios are agreed.
3. **Exit criteria**, agreed with the decider before testing: every Must scenario passed; no open defect of
   severity 1 or 2; severity 3 defects have a written workaround and a date; transition requirements checked
   (migration counts and totals).
4. **Write the scenarios** end to end, following the to-be process from its start event to its end events, in the
   roles' own words: one scenario per main path, per important rule variation (decision table columns), per error
   or exception path, per hand-off between roles, plus the migration checks and the reports the business relies on.
   Each scenario: id, title, role, preconditions, test data, steps with the expected result of each, and the
   requirements covered.
5. **Test data**: invented records built for the scenarios (an approved supplier, a quote over the threshold, a
   customer with two addresses); no copy of real personal data, unless the owner decided it and the role `privacy`
   agreed.
6. **Coverage table**: each Must and Should requirement and each acceptance criterion against the scenarios; a
   requirement with no scenario is either added or written as not accepted in this round.
7. **Defect severity**: 1 blocks the process with no workaround; 2 a main path fails with a costly workaround;
   3 a minor path fails or a workaround is easy; 4 cosmetic. Each defect reported with the scenario, the step, the
   expected and the actual result, and the data used.
8. **Schedule and roles**: briefing, test sessions by role, daily reading of results, retest of fixes, decision
   meeting. The lead organises; the testers run; the decider signs.
9. **Read the results brought back**: pass, fail, blocked per scenario; open defects by severity; retests; the
   exit criteria met or not. Write the summary with a recommendation: accept, accept with conditions (each
   condition with an owner role and a date), or do not accept.
10. **Sign-off sheet**: what is accepted (version, scope), the open defects accepted with their workaround, the
    conditions, the names of roles who sign. The agent never fills in a signature.

## Template

```markdown
# Acceptance plan: <solution> <version>  (YYYY-MM-DD, go-live YYYY-MM-DD)
## Scope (in, out)
## Entry criteria | Exit criteria
## Roles and testers (by role)
## Environment and test data
## Schedule
## Severity scale
## Coverage
| Requirement | Criterion | Scenarios |
## Scenarios
### UAT-04  <title>  (role: <role>, covers FR-07, BR-04, priority Must)
Preconditions: ...
Test data: <invented record>
| Step | Action | Expected result | Pass / fail | Note |
|---|---|---|---|---|
## Result summary (filled from the results brought back)
| Scenarios | Passed | Failed | Blocked | Not run |
| Open defects | Sev 1 | Sev 2 | Sev 3 | Sev 4 |
Exit criteria met: yes | no, because ...
Recommendation: accept | accept with conditions | do not accept
## Sign-off
| Scope accepted | Open defects accepted | Conditions | Role | Decision | Date |
```

## Quality checks

- Every Must requirement is covered by at least one scenario that a user of the right role runs.
- Every scenario has an expected result at each step that a tester can judge without asking.
- Exit criteria were written before the first test, and are not lowered afterwards without a written decision.
- At least one scenario per error path and per hand-off; at least one for each report the business relies on.

## Limits

- The agent runs no test and has no access to the solution: the users run the scenarios and the lead brings the
  results back.
- Technical test design, regression suites, performance testing and the release decision of software belong to the
  role `qa`; the agent's scenarios can be handed to it.
- Acceptance is the decider's: the agent recommends and prepares the sheet.
