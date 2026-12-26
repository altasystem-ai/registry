---
name: outreach-numbers
description: Reads the weekly numbers of outbound prospecting (sent, bounces, reply rate, positive reply rate, unsubscribes, meetings booked), compares them to thresholds and to past weeks, finds the stage that leaks and says the one thing to change next week. Use for "how did outreach go", "weekly numbers", "why no meetings", "which sequence works", "what should we change". Not for writing the new messages themselves (cold-sequence).
---

# The numbers of the week

## Inputs to ask for

Per sequence and per week, pasted by the lead from the sending tool: delivered, bounces, replies, positive replies,
unsubscribes, meetings booked, meetings held. Plus what changed this week (new list, new text, new mailbox).

## The measures

| Measure | Formula | Weak | Fair | Good |
|---|---|---|---|---|
| Bounce rate | bounces / sent | over 3 % | 2 to 3 % | under 2 % |
| Reply rate | replies / delivered | under 2 % | 2 to 5 % | over 5 % |
| Positive reply rate | positive replies / delivered | under 0.5 % | 0.5 to 1.5 % | over 1.5 % |
| Positive share | positive / replies | under 25 % | 25 to 40 % | over 40 % |
| Meeting rate | meetings booked / delivered | under 0.3 % | 0.3 to 1 % | over 1 % |
| Show rate | held / booked | under 70 % | 70 to 85 % | over 85 % |
| Unsubscribe rate | unsubscribes / delivered | over 2 % | 1 to 2 % | under 1 % |

Open rates are not used: privacy features of mail clients make them unreliable.

## Steps

1. **Add a line per sequence** to `numbers.md`. Below 100 delivered, write the numbers but draw no conclusion.
2. **Find the first stage that leaks**, in this order, and work on that one only:
   - bounces high: the list (verification, source) before anything else;
   - replies low with bounces fine: placement first (authentication, volume, links), then the target and the
     trigger, then the first line and subject;
   - replies fine, positive share low: the target or the offer angle is wrong, not the wording;
   - positive replies fine, few meetings: the ask or the speed of answering (same day);
   - meetings booked, few held: the confirmation and the reminder.
3. **One change for next week**, one variable only, with the measure that will judge it and the volume needed (100
   sends per variant at least).
4. **Compare to the goals block**: meetings needed per month to reach the goal, and the volume that implies at the
   current meeting rate.

## Template: `numbers.md` line and weekly note

```markdown
| Week | Sequence | Delivered | Bounce % | Reply % | Positive % | Unsub % | Booked | Held |
|---|---|---|---|---|---|---|---|---|

## Week NN (YYYY-MM-DD)
- In one line: ...
- What leaks: ... (measure, value, threshold)
- One change for next week: ... judged on ... after N sends
- Toward the goal: N meetings this month of M needed; at the current rate, X sends a week are needed.
```

## Mistakes to avoid

- Changing the list, the subject and the body in the same week: nothing can be learned.
- Calling a 5 % reply rate on 40 sends a trend.
- Counting an out of office or an unsubscribe as a reply.

## Where it goes

`numbers.md` in the workspace, the weekly note in the answer to the lead, and `knowledge_write` of kind
`outreach-week` with the figures, what leaks and the one change.
