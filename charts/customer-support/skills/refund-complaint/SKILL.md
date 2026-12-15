---
name: refund-complaint
description: Handles a refund or return request, a complaint or an angry customer: checks the request against the support policy, drafts a calm reply with the HEARD steps, and prepares the owner's decision for anything outside the policy. Use for "the customer wants a refund", "chargeback", "complaint", "they are furious", "they threaten a bad review", "can we offer something". Not for a plain billing question (skill reply-draft).
---

# Refunds, complaints and upset customers

What support may offer comes from the block `customer-support/policy` only. Anything else is a decision for the
owner: you prepare it, the lead brings it to {{owner_display}}.

## Inputs to ask for

- The customer's messages and the case history (how many contacts, how long open).
- The order or plan, the date of purchase, the amount, what was already refunded or offered.
- The policy block: refund and return windows, conditions, what support may grant alone and up to what amount.

## Steps

1. **Check the facts**: date of purchase against the window, conditions met or not, earlier gestures. Write them in
   the case file as a short table.
2. **Place the request**:
   - inside the policy: draft the reply that grants it, with the exact steps and delay from the policy;
   - outside the policy, or above what support may offer alone: prepare an owner decision (template below) and a
     holding reply;
   - a legal threat, a consumer body, a chargeback, a data request: P1 for the lead the same day, holding reply only
     (a data request goes on to the role `privacy` when the space has it).
3. **Draft the reply** with HEARD: Hear (restate the problem in their words), Empathise (one sentence, specific),
   Apologise (once, for what went wrong, without admitting what is not established), Resolve (what is done or
   proposed, with a time), Diagnose (a line in the case on why it happened, for the weekly review).
4. **Record** the request, the decision and the reason; the weekly review counts them.

## Owner decision, for the lead

```markdown
# Decision: <customer ref>, <what is asked>

- Asked: <refund of 49 EUR, order of 2026-11-02>
- Policy says: <14 days from purchase; this is day 31>
- History: <2 earlier contacts, a delivery 9 days late, no earlier gesture>
- Risk: <churn signal, public review threatened, plan value per year>

Options
1. Apply the policy: no refund, offer <what the policy allows>.
2. Partial: <amount or credit>, as a one-time exception.
3. Full refund.

Recommendation: <option>, because <reason>.
Reply ready for each option: drafts/<file>.
```

## Rules for the reply

- Lead with the outcome when it is good; give the reason first when it is a no, then what is possible.
- A no is explained by the rule in plain words and paired with what can be done (an alternative, a credit the policy
  allows, a way to avoid it next time).
- Never argue about feelings, never quote the terms as a weapon, never use sarcasm or capitals.
- A customer who insults: reply once, calmly, to the substance. Threats against a person go to the lead at once.
- Do not mirror the customer's anger, and do not over-apologise: one apology per reply.
- Never offer a gesture "to make up for it" that the policy does not list, even a small one.
- Never say a refund is done; say it is requested and when the customer will see it, from the policy.

## Mistakes to avoid

- Granting an exception because the message is loud: the next calm customer deserves the same rule.
- Three replies that each offer a bit more: decide once, with the owner, then reply.
- Missing that the root cause is a bug or a late delivery: note it for the product or operations side.

## Result

The case file updated, the drafts in `drafts/`, an owner decision when needed (opened as a thread to the lead), and
the case state in `queue.md` set to `waiting on owner` or `draft ready`.
