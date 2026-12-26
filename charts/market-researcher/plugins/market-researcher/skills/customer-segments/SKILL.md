---
name: customer-segments
description: Builds customer segments and personas from evidence (interviews, sales and support exports, surveys), with jobs to be done, triggers, alternatives and objections, and never invented demographics. Use for "who is our customer", "personas", "segments", "ideal customer profile", "jobs to be done", "why do people buy", "who should we target first". Not for counting how many there are (skill market-sizing).
---

# Customer segments and personas from evidence

## Inputs to ask for

- Interview notes (5 or more per suspected segment), sales export with won and lost deals and their reasons,
  support tickets export, survey results with the raw answers.
- The question the segments must serve: whom to target first, what to build, how to sell.

## Steps

1. **Code the evidence.** For each interview or deal, note: the job (what they were trying to get done), the trigger
   (what happened that made them look now), the alternatives they considered or used, the objections, the outcome,
   and firmographics that are actually in the data (sector, size, role).
2. **Group by job and trigger**, not by demographics. Two buyers with the same job and trigger are one segment even if
   their sizes differ.
3. **Count.** Each segment shows how many sources support it. Fewer than 3 is a hypothesis, labelled as such.
4. **Rank segments** on: size (from market-sizing if available), pain (how often and how costly), ability to pay,
   reachability (one channel reaches them), fit with the offer. Score 1 to 5 each.
5. **Write a persona per top segment** with only what the evidence holds, and quotes with their source id.
6. **List the gaps**: what the next five interviews should ask.

## Persona template

```markdown
# <Segment name: the job, not an invented first name>  (YYYY-MM-DD, n = 9 sources)
- Who, as observed: <role, company size, sector> [S..]
- Job to be done: "When <situation>, I want to <motivation>, so I can <outcome>."
- Triggers: <event that starts the search> (n of N)
- Alternatives used today: <...> (n of N)
- Objections: <...> (n of N)
- Buying process: <who decides, who pays, how long>
- Quotes: "<...>" [S..]
- Score: size 3, pain 5, pay 4, reach 3, fit 4 = 19/25
- Not known yet: <...>
```

## Rules and mistakes

- Never invent age, income, hobbies or a stock photo life: write only what a source shows.
- A segment is useful when it changes what to say, build or price; if two segments get the same answer, merge them.
- Quote people by role and company size only; names and contact details stay in the source files.
- Survey percentages need 100 answers or more per segment; below that, give counts.
- Ask interview questions about past behaviour (Mom Test), and suggest an interview guide when evidence is thin.
- Write in `segments.md` and as the knowledge document `customer-segments`.
