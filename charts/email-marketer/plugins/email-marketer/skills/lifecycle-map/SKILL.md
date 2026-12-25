---
name: lifecycle-map
description: Maps every automatic e-mail sequence of the customer lifecycle (welcome, onboarding, abandoned cart or trial, post-purchase, win-back, sunset), says which run and which are missing, and gives each its trigger, delay, goal and exit, ranked by the revenue at stake. Use for "which automations should we have", "lifecycle emails", "flows", "what is missing in our e-mails", "customer journey e-mails". Not for writing the e-mails themselves (skill welcome-sequence) nor for one-off campaigns (skill campaign-plan).
---

# The lifecycle map

## When to use

At the start of the work with a space, once a quarter, and whenever the business model changes (a shop opens, a free
trial starts, a subscription is added).

## Inputs to ask for

- The business model: one-off purchases (shop), subscription or trial (software, box), services (bookings, quotes).
- The automations running today, as exported from the sending tool: name, trigger, number of e-mails, and for the last
  90 days recipients, click rate, conversions, revenue.
- The typical buying cycle: days from signup to first purchase, days between two purchases.
- The events the tool can trigger on (signup, purchase, cart, trial start, last activity).

## Steps

1. **List the stages** of the journey for this model: subscribe, first value (first purchase or first use), repeat,
   lapse, gone.
2. **Place** each running automation on a stage. Note overlaps: one person in two sequences at once.
3. **Check the core set** below against what runs. Every missing row is a gap.
4. **Define each sequence** with the five fields: trigger, delay of each e-mail, goal (one measurable action), exit
   (the event that removes the person: goal reached, purchase, unsubscribe), and suppression (who never enters).
5. **Rank the gaps** by revenue at stake: volume entering the stage per month x expected conversion x average order.
   Abandoned cart and welcome usually come first for a shop; onboarding and trial expiry for a subscription.
6. **Set the priority list**: at most three sequences to build next, one per month.

## The core set

| Sequence | Trigger | Typical timing | Goal | Exit |
|---|---|---|---|---|
| Welcome | signup | at once, then days 2, 4, 7 (3 to 5 e-mails) | first purchase or first use | purchase, end of sequence |
| Onboarding (product or service) | first purchase or account created | days 0, 1, 3, 7, 14 | first value reached (an action in the product) | action done |
| Abandoned cart or browse | cart left, no order | 1 h, 24 h, 72 h | order | order placed |
| Trial ending | trial start | 3 and 1 days before the end, end day | paid conversion | payment |
| Post-purchase | order shipped or delivered | delivery +2 days (use), +10 (review), +cycle (reorder) | review, second purchase | second purchase |
| Win-back | no purchase in 2x the usual cycle, or no click in 90 days | 3 e-mails over 3 weeks | a click or a purchase | click or purchase |
| Sunset | no open or click in 120 to 180 days after win-back | 1 or 2 e-mails asking to stay | a click to stay | click, else suppressed |

## Template

```markdown
# Lifecycle map, YYYY-MM-DD

Model: <shop | subscription | services>. Sources: <exports and period>.

| Stage | Sequence | Status | Trigger | E-mails and delays | Goal | Exit | Last 90 days |
|---|---|---|---|---|---|---|---|
| Subscribe | Welcome | running / missing / weak | ... | ... | ... | ... | recipients, click %, conv %, revenue |

## Gaps, ranked
1. <sequence>: about N people a month enter this stage; estimate <amount> a month (assumption: ...).

## Next three to build
1. ... (month)

## Overlaps and suppressions to fix
```

## Rules and mistakes to avoid

- One goal per sequence and an exit for each: a buyer who keeps receiving "complete your order" is the most common
  fault.
- A discount in the first abandoned-cart e-mail trains people to abandon carts. Keep any incentive for the last one,
  and only with the owner's approval.
- Transactional e-mails (receipts, shipping) are not marketing: no promotion that changes their nature.
- Mark every estimate as such, with its assumption.

## Where it goes

`lifecycle.md` in the workspace, then an `email-lifecycle` document with `knowledge_write`: the table, the ranked gaps
and the next three sequences.
