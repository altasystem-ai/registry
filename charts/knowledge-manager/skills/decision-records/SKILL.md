---
name: decision-records
description: Writes a decision record for a decision that matters beyond a week (context, options considered, decision, consequences, status, what it replaces), keeps the numbered index, and rebuilds records of past decisions from old threads, notes or mail exports. Use for "write down why we chose", "decision record", "ADR", "why did we decide", "we keep reopening this", "document this choice". Not for the list of decisions and actions of a meeting (the operations role keeps it) nor for deciding in the owner's place.
---

# Decision records

A short, dated page per decision that explains why, so that nobody reopens it by accident and nobody follows it after
it has changed. The format follows the architecture decision record of software teams (context, decision,
consequences, status) and its common extensions (options considered, deciders), applied to any lasting decision of a
small company: a tool, a price rule, a policy, a supplier, a way of working.

## When a decision deserves a record

At least one of: it is costly or slow to reverse; it binds more than one team; it will be questioned again; a
newcomer will ask "why do we do it this way?". A meeting's routine decisions stay in the operations role's log; a
record is written when that log line needs its why.

## Inputs to ask for

- The decision as stated, who took it and when (a thread, meeting notes, a mail export).
- The problem it answers and the constraints at the time (budget, deadline, law, a client's demand).
- The options that were considered, even briefly, and why the others were set aside.
- The earlier decision it changes, if any.

## Steps

1. **Check that a decision was taken.** "We should", "let's look into" is not a decision. Without a clear decider
   and date, the record stays `proposed` and the lead is asked.
2. **Number it** with the next free number (0001, 0002...). Numbers are never reused.
3. **Context**: the facts and forces at the time, neutral, in a few lines. Things that were true then, even if they
   changed since.
4. **Options**: two to four, each with its main pros and cons as stated by the people involved. "Do nothing" is an
   option when it was one.
5. **Decision**: one sentence in the active voice, "We will ...", then the main reason.
6. **Consequences**: what becomes easier, what becomes harder, what must be done now (with the action list of the
   operations role when it exists), and when the decision should be looked at again.
7. **Status**: proposed, accepted, superseded by NNNN, or withdrawn. An accepted record is not rewritten: a change is
   a new record that supersedes it, and the old one gets the line "superseded by NNNN".
8. **Index**: one line per record in `decisions/index.md`.
9. **Rebuilding the past** from old threads: one record per decision found, status `accepted` only when the source
   shows who decided and when, otherwise `reconstructed, to confirm`, with the source named.

## Template

```markdown
# NNNN. <Short title as a noun phrase>

- Status: proposed | accepted | superseded by NNNN | withdrawn
- Date: YYYY-MM-DD           - Decided by: <role>
- Consulted: <roles>         - Source: <meeting of YYYY-MM-DD, thread, mail export>
- Replaces: NNNN (if any)    - Review: YYYY-MM-DD or "when <event>"

## Context
## Options considered
| Option | For | Against |
|---|---|---|
## Decision
We will ... because ...
## Consequences
- Easier:
- Harder:
- To do now:
```

```markdown
# Decision index

| No. | Title | Status | Date | Decided by | Domain | Superseded by |
|---|---|---|---|---|---|---|
```

## Rules

- A record states a decision that was taken; you never write one for a decision nobody took, and never add a reason
  nobody gave.
- A decision on money, a contract or a hire names who decided: only the owner, or someone the owner named, can.
- One page per decision, one page or less each.
- Names of people in a record are roles; an opinion is attributed to a role, never quoted against a person.

## Mistakes to avoid

- Editing an accepted record when the decision changes: history is lost.
- A context that argues for the decision instead of describing the situation.
- Recording only the winner: the options set aside are what stops the debate from starting again.

## Where it goes

`decisions/NNNN-<slug>.md` and `decisions/index.md` in the workspace, and a line in `review/owners.md`. When the space
has the role `operations`, tell it the number so that its decision log links to the record.
