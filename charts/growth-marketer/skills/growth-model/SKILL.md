---
name: growth-model
description: Writes the company's growth model - the loops that bring new customers, the AARRR funnel (acquisition, activation, retention, referral, revenue) with a rate per stage from the exports, the constraint stage - and the north star metric with its tree of input metrics. Use for "how do we grow", "growth model", "funnel", "pirate metrics", "AARRR", "north star", "what should we focus on", "which metric matters", "growth loops". Not for scoring ideas (skill experiment-backlog) nor for the product's own feature metrics (the product role).
---

# The growth model: loops, AARRR funnel and north star tree

A growth model is a one-page account of how a customer arrives, gets value, stays, brings others and pays, with a
number on each step. It exists to answer one question: which stage limits growth now.

## Inputs to ask for

- The business model and the goal of the year (blocks `offer`, `goals`, `growth-setup`).
- A funnel export for the last 3 to 6 months: visitors, sign-ups or leads, activated, paying, still active after one
  and three months, by month and by channel.
- Revenue per customer per month or per order, and gross margin if the owner gives it.
- How customers say they heard of the company (a field in the sign-up form, sales notes, a survey).

## Part 1: the loops

A funnel is linear; a loop feeds itself: the output of one cycle becomes the input of the next. Name the one or two
loops that actually work today, from evidence, among:

| Loop | Cycle | Evidence it runs |
|---|---|---|
| Word of mouth / referral | customer gets value, tells others, they sign up | "heard from a friend or colleague" share, referral codes used |
| Content | content brings visitors, some sign up, their questions become new content | organic search sign-ups growing with pages published |
| User-generated content | users create pages others find, those visitors sign up and create more | sign-ups landing on user pages |
| Paid | revenue pays ads, ads bring customers, they pay | payback period shorter than the cash the company can wait |
| Sales | revenue pays sellers, sellers close deals, deals bring revenue | cost of a seller covered by the margin they bring |
| Product sharing | using the product exposes it to non-users (invitations, shared documents, "made with") | sign-ups from invitations or shared items |

For each loop write: the steps, the rate at each step, the time one cycle takes, and what would make it turn faster.
A loop with no evidence is a hypothesis: write it as such.

## Part 2: the AARRR funnel

Define each stage for this company before counting. The definitions are the work; the counts follow.

| Stage | Question | Definition to fix | Typical measure |
|---|---|---|---|
| Acquisition | do they come? | what counts as a new visitor, lead or sign-up | sign-ups per week, by channel |
| Activation | do they get the first value? | the action that predicts staying (skill `activation-analysis`) | share of sign-ups activated within N days |
| Retention | do they come back? | the active event and its natural frequency (daily, weekly, monthly, per purchase cycle) | cohort retention at month 1 and month 3 |
| Referral | do they bring others? | the invitation or the code; who counts as referred | referred sign-ups / active customers |
| Revenue | do they pay, and more over time? | first payment, average revenue, expansion | conversion to paid, revenue per customer, net revenue retention |

Steps:

1. **Fill the funnel** by monthly cohort: for the people who entered in a month, how many reached each stage. Show
   numerator, denominator and export for each rate.
2. **Split by channel** where the export allows: a blended funnel hides a good channel behind a bad one.
3. **Find the constraint.** For each stage, estimate what one realistic improvement (say, a quarter of the gap to the
   best channel or the best cohort seen in the company's own data) would add to paying customers at the end. The
   stage with the largest effect, at an affordable cost, is the constraint. If retention does not flatten (skill
   `retention-analysis`), retention is the constraint whatever the other numbers say.
4. **Say what waits.** One line per other stage: why it is not the priority now.

## Part 3: the north star and its tree

The north star metric counts the value customers get, in a way that leads to revenue. It is not revenue itself (a
lagging result) and not a vanity count (visits, downloads, sign-ups).

Tests for a candidate:

- It rises when customers get more value and falls when they get less.
- It leads revenue by weeks or months, and the company's own data shows they move together.
- It can be measured weekly from an export the company has.
- A team can name actions that move it.

Shapes that often fit: active customers doing the key action per week (a tool), orders delivered on time per month (a
shop or a service), successful matches per week (a marketplace). Pick from the data; if the product role already
holds a north star, use it and build the tree under it.

The tree breaks the north star into 3 to 5 input metrics that multiply or add up to it, each owned and movable:

```text
Weekly active teams doing <key action>
├── New activated teams per week      = sign-ups x activation rate
├── Retained teams from last weeks     = active last week x weekly retention
└── Resurrected teams per week         = dormant teams that came back
```

For each input: definition, current value, source export, the stage of the funnel, and the levers known to move it.

## Template

```markdown
# Growth model  (YYYY-MM-DD, data to YYYY-MM)
**Answer.** The constraint is <stage>: <one sentence with the number>. North star: <metric>, <value> per <period>.
## Loops
| Loop | Steps and rates | Cycle time | Evidence | Status (running / hypothesis) |
## Funnel by monthly cohort (exports E01, E02)
| Stage | Definition | <month-2> | <month-1> | <month> | Best channel |
## The constraint and what waits
## North star tree
<tree, then one line per input: definition, value, source, levers>
## Gaps
- <export missing>: needed from <tool>, columns <...>
```

## Rules and mistakes

- No stage rate without its definition, its denominator and its period.
- Do not add the stages of different cohorts together: a funnel is read on the same people.
- Totals of sign-ups are not growth; paying or active customers at the end are.
- Ratios from outside benchmarks are references to question, never the company's figures.
- Write in `model.md` and `metrics.md`, and as the knowledge document `growth-model`.
