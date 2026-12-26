---
name: usability-test
description: Plans a moderated usability test with five participants (goals, participants and screener, tasks with success criteria, script, consent text, notes template) and turns the session notes into rated findings. Use for "user test", "usability test", "test the prototype", "talk to users", "validate the design", "test plan", "analyse the test notes". Not for surveys or analytics, and not for recruiting or paying participants (the owner does that).
---

# A usability test plan

Five participants per round find most of the problems a round can find; three small rounds teach more than one big
one. You write the plan, the script and the notes template; the owner recruits, pays and runs or approves the
sessions. You then turn the notes into findings.

This skill is for the quick test of a prototype or a flow you designed. When the workspace has the role
`ux-research`, a study with several rounds or segments, a test of the live product, a comparison or a benchmark goes
to it through a thread, and its findings feed your reviews.

## Inputs

What the test must learn (the riskiest assumptions of the brief), what is tested (prototype, live product, a paper
version drawn from the specs), who the participants are (`audience` block), the date, remote or in person.

## Steps

1. **Goals**: 2 to 4 questions the test answers. Each is tied to a decision ("if fewer than 3 of 5 find the export,
   it moves to the top bar").
2. **Participants**: 5 per segment, matching the brief's person. Write a screener of 5 to 8 questions that excludes
   staff, friends and designers. Propose an incentive amount; the owner decides.
3. **Tasks**: 3 to 6 realistic scenarios in the person's words, never the interface's words ("Find what was paid to
   ACME last March", not "Use the filter"). For each: start point, success criterion, time limit.
4. **Metrics**: task success (complete, partial, fail), time on task, errors, and after the session the SUS
   (10 questions; 68 is the average) or a single ease question per task (SEQ, 1 to 7).
5. **Script**: welcome, consent, think aloud, warm-up question, tasks, debrief. Sessions of 45 to 60 minutes.
6. **Consent text**: what is recorded, who sees it, how long it is kept, the right to stop at any time.
7. **Notes template** for the observer, one per participant, coded P1 to P5.
8. **After**: tally success per task, list problems with how many of 5 met them, rate severity 0 to 4, propose fixes.

## Template

```markdown
# Test plan: <topic>   Dates: ...   Format: remote moderated
## Goals and decisions
1. <question> -> decides <what>
## Participants
- 5 x <segment>; screener: ...; incentive proposed: <amount>, owner decides
## Tasks
| # | Scenario (person's words) | Start | Success when | Limit |
## Script
1. Welcome (2 min)  2. Consent  3. Think aloud  4. Tasks  5. SUS  6. Debrief: "What would you change first?"
## Notes, P<n>
| Task | Result C/P/F | Time | Path taken | Quotes | Problems seen |
## Findings
| Problem | Seen by (of 5) | Severity | Fix |
```

## Rules

- Do not help or lead. Answer a question with a question: "What would you expect?"
- Ask about behaviour, not opinions or the future: "Tell me about the last time you..." (the Mom Test spirit).
- A problem seen by 1 of 5 is still a finding if its severity is 3 or 4.
- Report numbers as counts ("3 of 5"), never as percentages from five people.
- Participants are codes. No name, e-mail, face or voice in the notes or the knowledge.

## Mistakes to avoid

- Testing with colleagues. Tasks that give away the answer. Changing the prototype between participants of one round.

## Where it goes

`tests/YYYY-MM-DD-<topic>/plan.md`, `notes-P1.md` to `notes-P5.md`, `findings.md`. Then `knowledge_write` kind
`usability-test` for the plan, and a second document superseding it with the findings once the round is done.
