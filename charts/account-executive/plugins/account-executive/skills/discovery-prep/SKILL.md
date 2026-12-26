---
name: discovery-prep
description: Prepares a discovery meeting with a prospect: what is known, three to five hypotheses about the pain, SPIN and Mom Test style questions, the goal and the next step to ask for. Use for "prepare the call with", "first meeting with", "discovery call", "what should I ask", task call-prep. Not for a demo script of the product, nor for qualifying a deal after the meeting (deal-qualify).
---

# Preparing a discovery meeting

A discovery meeting is for learning, not for pitching. The buyer should talk 60 to 70 percent of the time. The
preparation fits on one page and is read in five minutes before the meeting.

## Inputs to ask for

- The company, the person met, their role, and who else will attend.
- The date, the length, and how the contact came in (inbound, referral, outbound by the prospector).
- What is already known: what they asked, what they visited, what the prospector learned.

If the source of the lead is unknown, say so in the file: it changes the opening.

## Steps

1. Read the `offer`, `audience` and `positioning` blocks. Name the two or three problems the offer solves best.
2. From what is known, write **3 to 5 hypotheses**: "they probably struggle with X because Y". Each one is a guess to
   test, never a fact to state.
3. Write the questions, by the **SPIN** order:
   - **Situation** (2 at most, only what cannot be found beforehand): how they do it today, with whom, with what.
   - **Problem**: where it breaks, how often, the last time it happened.
   - **Implication**: what it costs (hours, money, customers, risk), who else feels it.
   - **Need-payoff**: what would change if it were solved, what it would be worth.
4. Pass every question through the **Mom Test**: about their past and their life, never about the offer or the
   future; specific ("the last time", "how much did it cost"), never "would you buy". Rewrite any question that
   invites a compliment.
5. Add the **qualification gaps**: which MEDDICC or BANT element this meeting must fill (see `deal-qualify`).
6. Set the **goal of the meeting** and the **next step to ask for** at the end, with a date (a second meeting with the
   decision maker, a demo, access to data). A meeting that ends without a dated next step is a failure of the
   preparation.
7. Write the file, create or update `deals/<company>.md`, add the deal to `pipeline.md` at stage 1.

## Template

```markdown
# Discovery: <company>, <date>

- Met: <name, role>; also there: <names, roles>
- Source: <inbound | referral | prospector | other>
- Goal of the meeting: <what must be learned>
- Next step to ask for: <step> by <date>

## What is known
- ...

## Hypotheses to test
1. They probably ... because ... (test with questions 3, 4)

## Questions
Situation
1. ...
Problem
3. When did it last happen? What did it cost?
Implication
5. ...
Need-payoff
7. ...

## Qualification to fill
- Metrics: ... | Economic buyer: ... | Decision process: ...

## Watch for
- Signals of no deal: no pain stated, no owner of the problem, "send me a brochure"
```

## Rules

- At most 10 questions; mark the three that matter most.
- No question that can be answered from what is known already.
- No price, no proposal in a discovery meeting unless the owner said so.

## Mistakes to avoid

- Pitching in the first ten minutes.
- Accepting "interesting" as interest: ask for the next step instead.
- Leaving without the name of who decides and how.

Written to `prep/YYYY-MM-DD-<company>.md`; the deal file is updated.
