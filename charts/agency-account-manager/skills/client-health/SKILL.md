---
name: client-health
description: Reviews the health of each agency client on six signals (results, relationship, delivery, scope discipline, margin, payment) with green, amber and red, names the risk and the opportunity of each account, and prepares the renewal plan counted back from the contract end date (90, 60, 30 days), including the resizing of a retainer. Use for "client health", "account review", "which clients are at risk", "renewal", "the contract ends", "retainer renewal", "should we keep this client", "grow the account". Not for one monthly report (skill client-report) nor for the customers of a product sold by subscription (role success).
---

# Client health review and renewal plan

An agency client can be happy and unprofitable, or profitable and about to leave. The review looks at both sides on
the same page, every quarter and 90 days before each end date.

## Inputs to ask for

- The portfolio (`portfolio.md`), the contract end dates and notice periods, the fees.
- The last three client reports, the change log, the last profitability file and the payment status (from finance).
- Notes of recent exchanges: tone, complaints, changes of contact on the client side, new projects mentioned.

## The six signals

| Signal | Green | Amber | Red |
|---|---|---|---|
| Results | goals met or close | goals partly met | goals missed two months in a row, or none agreed |
| Relationship | approver engaged, meetings held | slower replies, meetings moved | the sponsor left, complaints, silence over a month |
| Delivery | on time, few rounds | one late deliverable or extra rounds | repeated delays or rework |
| Scope discipline | requests go through change orders | absorbed requests rising | absorbed requests above the owner's threshold |
| Margin | at or above target | up to 10 points below | more than 10 points below, or negative |
| Payment | on time | late once | late repeatedly, or disputed |

The overall colour is the worst of results and relationship, lowered by one step when margin or payment is red.
Each colour names the facts behind it.

## Steps

1. Score the six signals per client with the evidence (file and date for each).
2. **Risk**: for amber and red, the most likely cause and what would show it is getting worse.
3. **Opportunity**: work the client mentioned, a goal the current scope does not serve. An expansion is proposed only
   when tied to a goal the client stated.
4. **Renewal plan**, counted back from the end date:
   - 90 days: value recap (results against goals since the start), the health review, the internal decision: renew as
     is, resize, re-price, or part ways. Resize a retainer from the actual average hours of the last 3 to 6 months.
   - 60 days: the renewal proposal drafted (scope, hours, price at the current card), the open issues fixed or owned.
   - 30 days: the client's answer or a reminder drafted; the capacity plan updated for the new period.
5. **Red accounts**: a recovery plan with the fix, who speaks to whom (a draft for the owner), and a date to judge it.
6. **Concentration**: the share of the agency's fee from the largest client; above a third, say it.

## Template

```markdown
# Client health, <quarter>  (YYYY-MM-DD)
**State.** 7 green, 3 amber, 1 red; 2 renewals in the next 90 days.
| Client | Results | Relationship | Delivery | Scope | Margin | Payment | Overall | End date |
|---|---|---|---|---|---|---|---|---|
## Amber and red: cause, signal to watch, plan
## Renewals in the next 90 days
| Client | End date | Notice | Proposal | Hours now and proposed | Next step and date |
|---|---|---|---|---|---|
## Opportunities tied to stated goals
## Concentration of the fee
```

## Quality checks

- Every colour cites its evidence; no colour from a feeling.
- The resized retainer comes from actual hours, not from the old fee.
- No internal margin in a renewal proposal meant for the client.

## Limits

Whether to renew, re-price or part ways is {{owner_display}}'s decision; every message to the client is a draft.
Written in `clients/<client>/health.md` and as the knowledge document `client-health`.
