---
name: process-model
description: Describes a business process as it runs today (as-is) and as it should run (to-be) in structured text with the BPMN vocabulary in words (participants and lanes, start and end events, tasks, gateways, timers, messages, data objects), lists the pain points of the as-is with their evidence, and gives the to-be with what changes and why. Use for "map the process", "how does it work today", "as-is", "to-be", "target process", "swimlanes", "BPMN", "workflow before we choose a tool". Not for measuring and reducing waste in a running process (role operations) nor for a step-by-step procedure (role operations).
---

# The as-is and to-be process in structured text

A diagram is not needed for a shared understanding: a numbered text that uses the vocabulary of BPMN 2.0 can be read
by everyone, checked line by line, and drawn later in any tool. The as-is is the basis of the gaps; the to-be is the
basis of the requirements and of the acceptance scenarios.

## Inputs to ask for

- The process: its trigger, its end, the result it delivers and to whom.
- The elicitation records (skill `problem-elicitation`), procedures, forms, exports, and if possible one real case
  followed from end to end.
- For the to-be: the problem statement, the constraints, the rules that must hold.

## The vocabulary, in words

| Element | Written as | Meaning |
|---|---|---|
| Pool | `Participant: <company or outside party>` | an organisation taking part; outside parties (customer, supplier, bank) are separate pools |
| Lane | `Lane: <role or system>` | who does the work inside a pool; a tool that acts on its own is a lane |
| Start event | `START (<trigger>)` | message received, timer (every Monday), condition (stock below threshold), or none |
| Task | `T<n> [<lane>] <verb> <object>` | one unit of work by one lane; type when useful: user, manual, service (done by a tool), send, receive, script, business rule |
| Exclusive gateway | `XOR G<n>: <question>?` then `-> yes: ...`, `-> no: ...` | one path only, on a condition |
| Parallel gateway | `AND G<n>: split` ... `AND G<n>: join` | all paths, then wait for all |
| Inclusive gateway | `OR G<n>: <conditions>` | one or more paths |
| Event-based gateway | `EVENT G<n>: first of <message> / <timer>` | waits for whichever comes first |
| Intermediate event | `WAIT (<timer or message>)` | a timer (48 h), a message awaited, an escalation |
| Boundary event | `ON <task>: <timer or error> -> ...` | interrupts or adds a path when a deadline passes or an error occurs |
| Message flow | `MSG <from pool> -> <to pool>: <content>` | between pools only; inside a pool, the flow is the numbering |
| Data object or store | `DATA <name> (<state>)` read or written by a task | a form, an invoice, a record in a tool, with its state |
| End event | `END (<result>)` | each path ends in a named result; error and cancel ends are named too |

## Steps for the as-is

1. **Frame**: name, trigger, result, participants and lanes, volume (cases per week or month) and the source of it.
2. **Walk the happy path** from one real case, task by task, in the notation above. Write what is done, not what the
   procedure says should be done; mark each line with its source (record, procedure, observation).
3. **Add the other paths**: rejections, rework loops, missing information, escalations, cancellations. A loop is
   written `-> back to T<n>`.
4. **Annotate** each task when known: time of work, time waiting before it, tool used, data read and written,
   errors seen. Unknowns are "to measure", never guessed.
5. **List the pain points**: one line each, with the task, the evidence (record, count) and the effect. Typical
   ones: hand-off between lanes with waiting, double entry of the same data, a check done twice or never, a decision
   with no rule, a step that depends on one person, information looked for in several places.
6. **Read it back**: the lead gives the text to the people who run the process; the as-is is "validated" only when
   they confirm it.

## Steps for the to-be

1. Start from the problem statement and the pain points: each change in the to-be points to the pain point or the
   need it answers.
2. Rewrite the flow in the same notation. Remove steps before automating them; automate only what is stable.
3. Mark each changed element: `(new)`, `(changed)`, `(removed in to-be)`, and which tasks become service tasks done
   by a tool.
4. Pull out the business rules used at gateways into the rules table (skill `requirements-spec`), so the gateway
   says `XOR G2: BR-04 applies?` and the rule lives in one place.
5. Give the expected effect with its measure: fewer hand-offs, fewer steps, time to complete, error rate, each with a
   baseline from the as-is (or "to measure") and a target.

## Template

```markdown
# Process: <name>  (as-is | to-be), YYYY-MM-DD, version n, state: draft | validated by <roles>
Trigger: ... Result: ... Volume: <n per month> [source]
Participants: Company (lanes: <role>, <role>, <tool>), <Customer>, <Supplier>
## Flow
START (<trigger>)
T1 [<lane>] <verb object>  | user task | DATA <form> (draft) | 10 min, wait 1 day [E-03]
XOR G1: <question>?
  -> yes: T2 [<lane>] ...
  -> no: T3 [<lane>] ... -> back to T1
MSG Company -> Customer: <content>
WAIT (48 h) ...
ON T4: timer 5 days -> T5 [<lane>] remind
END (<result>)
## Pain points (as-is)
| # | Task | Pain point | Evidence | Effect |
## Changes (to-be)
| Element | Change | Answers | Rule or requirement |
## Expected effect
| Measure | Baseline | Target | How measured |
```

## Quality checks

- Every path ends in a named end event; every gateway that splits is joined or ends; no task has two lanes.
- Every task starts with a verb and names its object; no lane is "everyone".
- Message flows only cross pools; outside parties are pools, not lanes.
- The as-is describes reality, with its workarounds; the to-be is not the as-is with a new tool's name added.

## Limits

- The agent draws no diagram file: the text is the model; a person may draw it from the text.
- Measuring a running process over weeks and removing waste step by step belongs to the role `operations`; turning
  the to-be into procedures too. The agent hands the validated to-be over to it.
