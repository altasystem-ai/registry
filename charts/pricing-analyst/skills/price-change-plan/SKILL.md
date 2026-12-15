---
name: price-change-plan
description: Plans a price change for existing and new customers - who changes, by how much and when, grandfathering options compared (none, fixed period, until renewal, permanent, stepped), notice periods and contract terms, the timeline, the message drafts by customer group, the answers for sales and support, and the measures to watch with a stop condition. Use for "price increase", "raise our prices", "new price list", "announce a price change", "grandfather existing customers", "indexation", "price rise letter", task price-change. Not for choosing the new structure (skill value-packaging) nor for sending anything (the owner sends).
---

# The price change plan and its messages

A price change is decided once and lived by every customer. Most of the damage of a badly run change comes from
surprise, not from the amount. The plan answers who, how much, when, what is said, and how the company will know
whether it works.

## Inputs to ask for

- The new prices decided or considered (skill `value-packaging`) and the margin simulation (skill
  `margin-simulation`).
- The customer list by id with: current price, tier, contract start and renewal date, billing period, revenue,
  tenure, segment. Names and contact details are not needed for the plan.
- The contract terms: notice period for a price change, indexation clause, fixed-price periods, termination rights
  (block `pricing-setup`; the contracts in `inbox/`).
- Past price changes and what happened (churn, complaints).
- The channels {{owner_display}} will use (letter, e-mail, account manager call, in-product notice).

## Step 1: groups

Split customers into groups that will be treated alike:

| Group | Rule | Count | Revenue | Treatment |
|---|---|---|---|---|
| New customers | from the date of the new price list | | | new price |
| Small, monthly, short tenure | | | | standard notice |
| Large or strategic accounts | top <n> by revenue | | | personal call before the letter |
| Under fixed-price contract | until the end of the fixed period | | | new price at renewal |
| Increase above <x> % | | | | stepped change or a move to a better fitting tier |

## Step 2: grandfathering options, compared

| Option | What it means | For | Against |
|---|---|---|---|
| None | everyone moves on the same date after notice | simple, fair, fastest revenue | most churn risk |
| Fixed period | old price kept 3 to 12 months | time to adapt, goodwill | delays revenue, needs tracking |
| Until renewal | new price at each customer's renewal | respects the contract cycle | spread over a year |
| Permanent | existing customers keep the old price | lowest churn | price list splits, the gap grows each year |
| Stepped | the increase in two or three steps | softens large increases | more messages, more tracking |

Recommend one per group, with the revenue effect of each from the margin simulation.

## Step 3: timeline

Working back from the effective date: decision, legal and contract check, internal briefing (sales, support,
`finance` for invoicing), large accounts called, notice sent (at least the contractual notice, usually 30 to 90 days
for a business customer; check the country's rules, "to confirm"), reminder, effective date, first invoice at the new
price, review at 30 and 90 days.

## Step 4: message drafts

One draft per group, plain and short:

```markdown
Subject: <offer> prices from <date>

<What changes>: from <date>, <offer> will cost <new price> per <metric> (today <old price>).
<Why>: <the real reason, in one or two sentences: what was added, what costs rose>.
<For this customer>: <the date it applies to them, any grandfathering, the tier that may fit better>.
<What stays the same>: <...>.
<Options>: <annual plan at <price>, a lower tier, who to contact with a question>.
```

Rules for the drafts: the new price and date in the first lines; one honest reason; no "small adjustment" for a
large rise; no pressure tactics; the same facts in every channel. Drafts in each language the customers use.

## Step 5: answers for sales and support

The five to eight questions customers will ask (why now, can we keep the old price, can we pay annually, what if we
leave, does it change again next year) with a short answer each, the discount policy that applies (skill
`discount-policy`), and who decides an exception.

## Step 6: measures and stop condition

Watch weekly for 90 days: cancellations and downgrades by group against the assumption of the simulation,
complaints, new-customer conversion, realised price. Write the stop condition decided with {{owner_display}}: for
example, if cancellations in a group exceed the break-even volume change, pause and review.

## Template

```markdown
# Price change plan: <change>  (YYYY-MM-DD, draft)
**Recommendation.** <who, how much, from when, grandfathering>; base case <+x> contribution over 12 months.
## Groups
## Grandfathering options and the one recommended per group
## Timeline
## Contract and legal points to confirm
## Message drafts (one file per group in this folder)
## Answers for sales and support
## Measures, owner of each, stop condition
```

## Limits and mistakes

- Every message is a draft: {{owner_display}} decides, adapts and sends. Nothing is sent from this workspace.
- A contract term overrides the plan: a customer under a fixed price keeps it until the date the contract allows.
- Announcing to everyone on the same day with no call to the largest accounts.
- Write the plan and the drafts in `changes/YYYY-MM-DD-<change>/` and the plan as the knowledge document
  `price-change-plan`; customer ids stay in the workspace file, the document gives counts per group.
