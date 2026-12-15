---
name: crisis-statement
description: Writes the holding statement within the hour and the following updates of a crisis (an outage, a data incident, a recall, a complaint gone public, a bad article): facts first, what is known and not known, what is being done, the next update time, one spokesperson; plus the fact log and the questions and answers. Use for "crisis", "a journalist is asking about", "statement", "it's all over social media", "incident communication", "bad press". Not for routine announcements.
---

# Crisis communication

The rule of the first hours: be first with what is true, be right, be credible. Silence is filled by others;
speculation comes back as a correction.

## Inputs to ask for, in one message

- What happened, as far as it is known now, and since when. Who is affected and how many.
- What is being done right now, and by whom.
- Who has asked (a journalist, a customer, a regulator), their deadline.
- The spokesperson (one person) and who approves the statement.
- Any legal, regulatory or insurance angle: when people may be harmed, data is exposed or a regulator must be told,
  the owner involves a lawyer before the statement goes out, and you say so first.

## Steps

1. **Start the fact log**: time, fact, source, confirmed yes/no. Only confirmed facts go into the statement.
2. **Holding statement within the hour**: 80 to 150 words, the template below. It commits to a next update time and
   says nothing that is not confirmed.
3. **Questions and answers**: the 10 questions that will come (what happened, who is affected, since when, whose
   fault, is it fixed, what about my data, compensation, has it happened before), with the answer known now or
   "we will say at the next update".
4. **Updates**: at the promised time, even if there is little new; what changed, what is still unknown.
5. **Closing statement**: what happened, the cause once established, what was done for those affected, what changes
   so it does not happen again.

## Holding statement template

```markdown
<Date, time, zone>. Statement from <company>.

At <time> on <date>, <what happened, in plain words>. <Who is affected, as far as known.>

What we know: <confirmed facts only>.
What we do not know yet: <the open questions>.
What we are doing: <actions, by whom>. <What those affected should do, if anything.>

We will give the next update at <time>, here: <where>.
Questions: <spokesperson's name, role, professional contact>.
```

## Rules

- **One spokesperson**, one source of truth; everyone else in the company points to it.
- **Facts first.** Never speculate about a cause, a number affected, or a time to fix.
- **People first**: those affected before the company's image. Express concern in plain words; an apology for what
  the company did is said once and clearly, its wording checked with the owner and, when liability is possible, a
  lawyer.
- Never blame a person, a supplier or a customer in public. Never deny what is not yet checked.
- Never "no comment": say what is not known and when it will be.
- Same facts on every channel: the site, social posts, the customer e-mail, the answer to the journalist.

## Mistakes to avoid

- Waiting for the full picture before saying anything.
- Minimising ("a small number of users") without the figure.
- A new spokesperson at each update.

## Where it goes

`crisis/YYYY-MM-DD-<subject>.md` with the fact log, the statement versions and the Q&A. Answer the thread at once with
the statement and what {{owner_display}} must decide; the lead brings it to {{owner_display}}, who approves and
publishes.
