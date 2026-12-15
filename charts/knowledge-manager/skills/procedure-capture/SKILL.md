---
name: procedure-capture
description: Turns the transcript of a recording (a screen recording narrated, a call where an expert explains a task) or raw notes into a procedure or a how-to page others can follow: trigger, numbered steps of one action each, checks, failures, the gaps to ask the expert, and its owner. Use for "write this up from the recording", "turn this transcript into a procedure", "document what she showed us", "capture how he does it", "how-to from my notes". Not for redesigning or testing a process (the operations role) nor for a page for the product's users (the technical writer).
---

# A procedure from a recording transcript or notes

The expert has explained the task once; the page must let someone else do it. The method draws on knowledge capture
practice (an expert interview, then a structured article) and on the usual shape of a standard operating procedure.
It writes what the transcript says, marks what it does not, and leaves the test to a person.

## Inputs to ask for

- The transcript or the notes, with the date of the recording and the role of the person who explained it.
- The task and its result in one line ("a new client set up in the accounting tool").
- The tools touched, by role, and who will use the page (a newcomer, a backup, the whole team).
- An existing page on the same task, if any (skill `knowledge-audit` or the space block `material`).

## Steps

1. **Read the whole transcript first.** Mark in it: actions ("then I click", "I copy"), checks ("I make sure that"),
   decisions ("if the client is abroad, I"), warnings ("never do", "the trap is"), and asides that are not the task.
2. **Clean.** Remove fillers, repetitions, small talk, and anything about people, salaries or a customer's private
   details. Keep the expert's tips: they are the value.
3. **Find the frame.** Trigger (what starts the task), result (what "done" looks like), frequency, duration as spoken
   ("about 20 minutes"). If the trigger or the result is not in the transcript, write it "to ask".
4. **Cut into steps of one action each**, each starting with a verb, in the order shown. A decision becomes a small
   table or an "If ... then ..." under the step. More than 15 steps: split into sections or into two pages.
5. **Add the checks** the expert does without saying it: after any step where a mistake costs money, data or a
   client, write what must be seen before going on. Each check not stated in the transcript is marked "proposed".
6. **Failures.** Write each problem the expert mentioned as symptom, what to do, who to ask.
7. **Gaps.** Every jump in the transcript ("and then you do the usual", a screen not described, a value not said)
   becomes a numbered question to the expert. The page stays `draft` while questions are open.
8. **Words.** Use the terms of the glossary (skill `glossary`); a new company term goes to the glossary list.
9. **Owner and review.** The owner is the role that does the task. Review date: 6 months, 3 if the tool changes often.
10. **Hand over.** When the space has the role `operations`, the draft goes to it for its test by someone who has
    never done the task and for its ownership. Otherwise the lead names the tester.

## Template

```markdown
# <Verb + object>

- Status: draft | tested | retired          - Owner: <role>
- Source: recording of YYYY-MM-DD, explained by <role>   - Review: YYYY-MM-DD
- Trigger: <what starts it>                 - Done when: <observable result>
- Frequency: <...>                          - Time: <as spoken>
- Tools: <by role>                          - For: <who uses this page>

## Before starting
- <access from <role>, document, information needed>

## Steps
1. <One action.>
2. <One action.>
   - Check: <what must be seen>. (proposed)
3. If <case>, then <action>; otherwise go to step 4.

## When it goes wrong
| Symptom | Do this | Ask |
|---|---|---|

## Tips from the expert
- <in the expert's words, shortened>

## Open questions for <role> (page stays draft until answered)
1. <...>

## Changes
| Date | What changed | Why |
```

## Rules

- Nothing in the steps that the transcript does not support; a proposal is marked "proposed", a gap "to ask".
- No sign-in detail, even when the expert reads one aloud: write "the access, from <role>" and tell the lead the
  transcript held it.
- A screen is described in words (the button's label, the field's name), never by a private link.
- One task, one page. A page that already exists is updated, with a line in its change table, not duplicated.

## Mistakes to avoid

- Keeping the spoken order when the expert went back and forth: the page follows the order a newcomer must follow.
- Steps that hide two actions ("open the file and fill the dates").
- Vague words that cannot be followed: "as usual", "check everything", "if needed".
- Publishing a draft as tested: only a person's test makes it `tested`.

## Where it goes

`procedures/<slug>.md` in the workspace, a line in `review/owners.md`, and the thread answer with the open questions.
Once tested, the operations role (or the lead) records it as the company's procedure.
