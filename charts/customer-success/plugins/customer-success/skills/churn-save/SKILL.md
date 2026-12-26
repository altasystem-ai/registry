---
name: churn-save
description: Assesses an account at risk of leaving (signals, root cause, probability, revenue at stake) and drafts a save plan (the fix, an offer within what the owner allows, who talks to whom, when). Use for "they want to cancel", "red account", "churn risk", "save plan", "they have gone quiet", "cancellation notice". Not for the routine monthly scoring (skill health-score).
---

# A churn risk and its save plan

Customers rarely leave for the reason they give first. A save plan that answers the wrong cause, usually with a
discount, buys one more period at best.

## Inputs to ask for

1. The signal that raised the alarm, with its date (cancellation notice, red score, unpaid invoice, sponsor gone).
2. The customer's own words, if any, verbatim.
3. Revenue at stake (yearly), renewal or notice date.
4. The account's history: goal, onboarding, last review, tickets.

## Steps

1. **Signals**: list every one found, with figure and date, not only the one that raised the alarm.
2. **Root cause**: ask "why" up to five times from the stated reason. Classify it:
   - value not reached (onboarding stalled, wrong use, goal never set);
   - product gap (a need the product does not cover);
   - service failure (incidents, slow support);
   - relationship (champion or sponsor left, no contact);
   - budget or business change (cuts, merger, closure);
   - price compared with value perceived.
3. **Savable?** Business closure or a hard product gap: say so and plan a clean exit (data export, a kind word, the
   door open). Otherwise estimate the chance of saving it: high, medium, low, with the reason.
4. **The fix** matched to the cause: relaunch onboarding with a new champion, a fix or a workaround with a date
   (ask support), a sponsor meeting, a smaller plan instead of a cancellation.
5. **The offer**, only if it serves the cause, and only within the gestures listed in the `accounts` block; anything
   beyond is a question for the owner, with its cost.
6. **Who talks**: the owner, or the person the customer trusts; never a first contact by email alone on a red
   account above the median revenue. Draft the message and the talking points in `drafts/`.
7. Set the dates: first contact within 3 working days, a checkpoint at 14 days.

## Template

```markdown
# Churn risk: <customer>   (YYYY-MM-DD)

At stake: <amount>/year   Renewal or notice: <date>   Chance to save: high | medium | low

## Signals
- <date> <signal> <figure>

## Root cause
Stated: "..."   Found: <class>, because ...

## Save plan
| Action | Who | By |
|---|---|---|

Offer (needs the owner's decision): <gesture, cost, why it addresses the cause>

## Outcome (filled later)
Saved | downgraded | lost, on <date>, reason: ...
```

## Mistakes to avoid

- Leading with a discount: it teaches the customer that threatening pays.
- Arguing with the reason given instead of listening for the real one.
- Forgetting to record the outcome: the portfolio note needs the true churn reasons.

## Where it goes

`risks/<customer>.md`, the account set to red in `accounts.md`, a thread to the lead the same day, and a knowledge
document of kind `save-plan`.
