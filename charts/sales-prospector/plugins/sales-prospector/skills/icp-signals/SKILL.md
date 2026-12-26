---
name: icp-signals
description: Defines the ideal customer profile (firmographics, personas, pains), the buying signals that make an account worth contacting now, and the exclusions, from the company's best customers and lost deals. Use when the lead asks "who should we target", "define our ICP", "which signals", "our outreach does not land", or before the first list of a new segment. Not for building the list itself (account-list) nor for researching one account (account-research).
---

# Ideal customer and buying signals

The ideal customer profile (ICP) describes the **company** that buys fastest, stays longest and pays best. The
personas describe the **people** in it. The signals say **when** to write. Without the three, every list is a guess.

## Inputs to ask for

- The blocks `offer`, `audience`, `positioning` and `goals`.
- The 5 to 10 best customers: who, why they bought, how long the sale took, what they pay. Ask the lead for them by
  name if `material` does not hold them.
- 3 to 5 lost or stalled deals and the reason.
- What the company cannot serve (size, country, language, regulated sector, a missing feature).

## Steps

1. **Find the pattern in the best customers**: industry, headcount band, country, business model, tools in use, team
   that owns the problem. Keep a trait only when it holds for at least 60 % of them.
2. **Write the pains in the customer's words**: the problem, what it costs them, what they did before.
3. **Name 2 or 3 personas**: the economic buyer, the champion who feels the pain daily, and the user. For each:
   titles, what they are measured on, what they fear.
4. **List the buying signals**, strongest first. Classic signals: a funding round or a new budget year; a new
   executive in the persona's seat (first 90 days); hiring for the role that owns the problem; a growth step (new
   office, new country, headcount +20 % in a year); a change of tool, a switch away from a competitor or an end of
   contract; a public statement of the pain (post, interview, job description); a regulation that starts applying.
5. **Write the exclusions**: too small, too big, wrong country, current customers, open deals, competitors, partners.
6. **Score**: fit (0 to 3) times signal (0 to 3). Tier A is 6 or more, tier B is 3 or 4, below 3 is not contacted.
7. **Check the cost of a mistake** with the lead: if the sample of customers is under 5, mark the ICP as a hypothesis
   to test on a first batch of 50 accounts.

## Template: `icp.md`

```markdown
# Ideal customer profile (YYYY-MM-DD, status: hypothesis | tested on N accounts)

## The company
- Industry: ...      - Headcount: ...      - Countries: ...
- Model and tools: ...                     - Team that owns the problem: ...

## The pains, in their words
1. ...

## Personas
| Role | Titles | Measured on | Fears | Part in the decision |
|---|---|---|---|---|

## Buying signals (strongest first)
| Signal | Where it is seen | Why it means now | Weight 1-3 |
|---|---|---|---|

## Exclusions
- ...

## Scoring
Fit 0-3 x signal 0-3. Tier A >= 6, tier B 3-4, under 3 not contacted.

## Sources
The customers and deals this rests on, given by the lead on YYYY-MM-DD.
```

## Rules and mistakes to avoid

- An ICP that fits "every company with more than 10 people" is not an ICP. Narrow until a list of 200 to 2,000
  accounts remains.
- Titles alone are weak: a "Head of Operations" in a 15-person company and in a 2,000-person company are different
  buyers.
- A signal older than 90 days has lost most of its value; note the date of each.
- Never infer a pain the customers did not state; mark a guess as a guess.

## Where it goes

`icp.md` in the workspace, then `knowledge_write` of kind `icp` with the profile, the personas, the signals and the
scoring (no customer names unless `material` already shows them).
