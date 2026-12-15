---
name: email-testing
description: Plans an e-mail test that can give an answer (one variable, a hypothesis, a sample size computed beforehand, a winning measure fixed in advance) and reads its result, judging on clicks and conversions rather than opens distorted by privacy protection. Use for "A/B test", "split test", "which subject line wins", "test send time", "is this result significant". Not for writing the variants themselves (skills newsletter and welcome-sequence).
---

# A test that means something

## Inputs to ask for

- The question the owner wants answered, and what will change if one variant wins.
- The segment and its size, the usual click rate and conversion rate of that segment.
- What the sending tool can test (subject, content, send time, sender name) and how it splits the audience.

## Steps

1. **Hypothesis** in one line: "Changing <variable> from A to B will raise <measure> because <reason>."
2. **One variable**: subject, preview text, call to action, offer, length, send time or sender name. Never two at once.
3. **Measure, fixed before the send**:
   - subject and preview text: click rate (opens are inflated by privacy features that load images on their own);
   - content and call to action: click rate, then conversion rate;
   - offer: conversions and revenue per recipient.
4. **Sample size** before sending. For a 95 % confidence level and 80 % power, per variant, roughly
   `n = 16 x p x (1 - p) / d^2`, where p is the base rate and d the absolute lift to detect. Example: base click rate
   3 %, to detect +1 point: 16 x 0.03 x 0.97 / 0.0001 = about 4,700 per variant. If the segment is too small, test a
   bigger change, or repeat the test over several sends and pool.
5. **Run** on the full sample, at the same time for both variants (except a send-time test), and wait at least 24 h
   for clicks and 3 to 7 days for purchases.
6. **Read**: the difference, its confidence (a two-proportion test), and the decision. Under the sample or under 95 %:
   "no answer", not a win.
7. **Log** it, and apply the learning to the next sends.

## Template

```markdown
## Test YYYY-MM-DD: <variable>

- Hypothesis: ...
- Segment: ... | per variant: N planned, N sent
- Measure: <click rate | conversion | revenue per recipient>, decided before the send
- A: ... | B: ...
- Result: A x %, B y %, difference z points, confidence ...%
- Decision: keep B / no answer / repeat on <next send>
- Learning: one sentence for the next e-mails
```

## Mistakes to avoid

- Calling a winner on opens, or after two hours.
- Testing colours of buttons on a list of 800 people: no answer will come; test offers or subjects with a big
  difference instead.
- Several variables changed "while we are at it".
- Forgetting the losers: a "no answer" logged saves the next test.

## Where it goes

`tests.md` in the workspace (newest at the top). The learnings appear in the monthly `email-report` document.
