---
name: news-angle
description: Finds and scores the news angle of an announcement for a given publication (what is new, why now, why its readers care, the proof) and keeps the company's three core messages. Use for "is this news", "what's the angle", "how do we pitch this", "why would a journalist care", "our messages". Not for writing the release itself (press-release) or an opinion piece (thought-leadership).
---

# Finding the news angle

A company's news is rarely news to a journalist. The angle is the bridge between what the company did and what a
publication's readers want to know this week.

## Inputs to ask for

- The fact: what happens, when it becomes public, the figures and where they come from.
- The publications aimed at (trade, local, national, business, specialist), and for each its readers.
- Recent news in the sector the lead can fetch: what journalists wrote on the subject in the last three months.
- The blocks `offer`, `audience`, `positioning`, and the current `core-messages`.

## Steps

1. **Strip the company name.** Write the fact in one sentence without it. If nothing is left worth reading, the
   angle is not the product: look at the trend, the data, the customer, the place, the person.
2. **Run the news values** and mark each yes or no: new (first, only, change), timely (a date, a season, a debate of
   the week), proximity (local or sector), impact (how many people, how much money), human (a person with a story),
   conflict or tension (a problem solved, an assumption challenged), surprise (a figure against intuition).
   Fewer than three yes: the angle is weak.
3. **Find the proof**: a figure with its source and sample, a customer who agreed to speak, a before and after.
   An angle with no proof is an opinion; send it to thought-leadership instead.
4. **Write three angles** for the same fact (for example the trade angle, the local angle, the data angle) and fit
   each to the publications.
5. **Score** each from 0 to 2 on: new, now, relevance to that readership, proof, the test without the name.
   8 or more: pitch. 6 to 7: strengthen the proof first. Under 6: wait, or bundle with other news.
6. **Update the core messages** if the angle changes what the company stands on.

## Angle template

```markdown
# Angle: <one-sentence headline a journalist could write>

- Fact (without the company name): ...
- Why now: ...
- Why these readers care: ...
- Proof: <figure, source, date> | <customer or person, agreed: yes/no>
- Publications: <name> (<section>), ...
- Score: new 0-2 | now 0-2 | relevance 0-2 | proof 0-2 | story without the name 0-2 = /10
- What the lead must fetch: ...
- Verdict: pitch | strengthen | wait
```

## Core messages template

```markdown
# Core messages (updated YYYY-MM-DD)

1. <message in one sentence a customer could repeat>. Proof: ... Source: ...
2. ...
3. ...

Words to use: ... Words to avoid: ...
```

## Mistakes to avoid

- Calling a new feature, a new hire or a new logo news for a national publication: it is news for the trade press at
  best.
- "Leading", "innovative", "unique", "first" without proof: a journalist stops reading.
- One angle for all publications: a local daily and a trade weekly want different stories.
- Inventing urgency: "why now" must be a real date or a real debate.

## Where it goes

`angles/YYYY-MM-DD-<topic>.md`, and `messages.md` with a `core-messages` document written with `knowledge_write`.
Answer the thread with the best angle, its score and the verdict.
