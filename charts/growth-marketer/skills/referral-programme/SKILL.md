---
name: referral-programme
description: Designs a referral programme - checks first that customers already recommend the offer, chooses the moment to ask, the reward (one-sided or double-sided, cash, credit or product) within the margin, the rules against abuse, the disclosure and consent rules, the viral coefficient and cycle time to measure, and a pilot with its success rule. Use for "referral programme", "refer a friend", "sponsorship", "word of mouth", "viral", "invite", "ambassadors". Not for partner or affiliate deals between companies (the partnerships role) nor for writing the e-mails (the email role).
---

# Referral programme design

A referral programme speeds up word of mouth that already exists. It does not create it: if customers do not
recommend the offer without a reward, a reward mostly pays for referrals that would have happened or brings people
who do not stay.

## Inputs to ask for

- How customers hear of the company today ("how did you hear of us" answers, sales notes) and any recommendation
  score or review collected.
- The offer, its price and its gross margin per customer over a year (block `offer`, the owner or finance).
- What other channels cost to bring a paying customer, if known.
- The reward budget and the forms the owner accepts (credit, discount, gift, cash), and the countries concerned.
- How invitations can be made in practice: a code, a link, an invite inside the product.

## Steps

1. **Check the base.** Share of new customers who came from a recommendation, and whether referred customers retain
   at least as well as others (skill `retention-analysis`). If organic referral is near zero, fix value or activation
   first and say so.
2. **Choose the moment to ask**: right after the customer gets value (activation, a successful delivery, a good
   result), never at sign-up or during a problem.
3. **Choose the reward.**
   - Double-sided (both get something) usually converts better than referrer-only, because the friend has a reason
     to act.
   - Product credit or an upgrade costs less than its face value and attracts people who want the product; cash
     attracts people who want cash.
   - Ceiling: reward per referred paying customer below what the company accepts to pay for a new customer, and below
     a share of the first-year margin the owner sets.
   - Paid only when the friend becomes a paying customer and passes the refund or trial window.
4. **Write the rules against abuse**: no self-referral (same payment method, same address), a cap per referrer per
   period, rewards reversed on refund, no stacking with other discounts unless decided.
5. **Write the consent and disclosure rules.** The customer chooses whom to invite and sends the invitation
   themselves, or gives the friend's address only for a single invitation; no address book import, no message sent
   in their name without asking. A referrer who posts publicly about a rewarded referral discloses the reward, as
   advertising rules in many countries require. Ask the lead to check the rules of the countries concerned with a
   professional when the reward is cash.
6. **Define the measures.**
   - invitation rate i = invitations sent per active customer per period;
   - conversion c = referred customers who pay / invitations;
   - viral coefficient K = i x c; with K below 1 (the usual case) the programme amplifies other channels, it does not
     grow on its own;
   - cycle time: days from a customer's own start to their friend's payment; shorter cycles compound faster;
   - cost per referred paying customer and their retention at month 3.
7. **Pilot.** A group of customers (or a period) with the programme, a comparable group without, for a fixed time;
   success rule written before (skill `experiment-design`): extra paying customers per 100 customers, net of reward
   cost, retention not lower.

## Template

```markdown
# Referral programme  (YYYY-MM-DD)
**Answer.** <go to pilot | fix the base first>, because <the number>.
## The base: word of mouth today
## Moment to ask
## Reward
| Who | What | When it is granted | Cost per referred customer | Ceiling |
## Rules against abuse
## Consent and disclosure
## Measures
| Measure | Formula | Current or expected | Source |
## Pilot and success rule
## For the owner to decide
- reward and budget, countries, terms text, who builds the invite flow
## Briefs
- `email`: the invitation and reward messages (segment, trigger, goal, measure)
- `product`: the invite step and the code tracking
```

## Rules and mistakes

- Never count referrals that would have come anyway as gains: the pilot's comparison group is there for that.
- No reward for a review or a rating; rewards are for a paying friend, not for praise.
- The terms (who qualifies, when the reward is granted, how it can end) are written before launch and kept simple.
- Launching the programme, its terms and its budget are the owner's decisions.
- Write in `referral.md`; the pilot design goes to `experiments/` and the knowledge document `growth-experiment`.
