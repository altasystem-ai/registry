---
name: churn-reasons
description: Codes the reasons customers leave from the cancellation export, the free-text notes and the support or success notes, with a codebook kept month to month (primary and secondary reason, voluntary or involuntary, avoidable or not), then weighs each reason by accounts and by MRR lost and separates failed payments from decisions. Use for "why do customers cancel", "churn reasons", "cancellation survey", "exit reasons", "involuntary churn", "failed payments", task churn-reasons. Not for designing win-back campaigns or experiments (the role growth) nor for saving one account (the role success).
---

# Churn reasons from cancellation notes

The drop-down reason chosen at cancellation is often "other" or "too expensive". Coding the words with a stable
codebook turns them into a table that can be compared month to month.

## Inputs to ask for

- The cancellation export of the period: account id, date, plan, MRR lost, reason chosen, free-text note.
- Failed payments and dunning outcomes from the billing tool.
- Support and success notes on the accounts that left, when the lead can give them.
- The previous `churn/codebook.md`, if any.

## The codebook

Two levels. Keep the codes stable; add a code only when "other" exceeds 10 % of the month.

| Code | Family | Rule |
|---|---|---|
| PAY-FAIL | involuntary | payment failed and not recovered; no decision taken |
| PRICE | value | the price or the price rise is named as the reason |
| VALUE-LOW | value | not used enough, did not see the benefit |
| ONBOARD | value | could not set it up, never activated |
| MISSING-FEATURE | product | a named capability is missing |
| QUALITY | product | bugs, slowness, outages |
| SUPPORT | service | slow or poor help |
| COMPETITOR | market | moved to a named or unnamed competitor |
| BUSINESS-CHANGE | customer | closed, merged, project ended, budget cut |
| SEASONAL | customer | stops for a season and may return |
| UNKNOWN | none | no usable text |

Each cancellation gets one primary code, at most one secondary code, and two flags: voluntary or involuntary, and
avoidable (the company could have acted) or not.

## Steps

1. **Separate involuntary churn first**: failed payments not recovered. Give their count, MRR and the recovery rate
   of dunning. It is a billing problem with its own fixes.
2. **Code** each voluntary cancellation from the note and the other notes, primary code first. When the chosen
   reason and the words disagree, the words win; record both.
3. **Check consistency**: code a sample of 10 again a day later or have the lead code it; more than 2 disagreements
   means a rule in the codebook is unclear: fix the rule.
4. **Weigh** by accounts and by MRR lost. A reason with few accounts and large MRR matters.
5. **Cross** with plan, tenure (under 3 months, 3 to 12, over 12) and size. Early churn with ONBOARD and late churn
   with PRICE are different problems.
6. **Quote** two or three short anonymised notes per main reason.
7. **Compare** with the last three months, only with the same codebook version.

## Template

```markdown
# Churn reasons YYYY-MM (codebook vN)

**<n> accounts left, <x> MRR. Involuntary <x %> of churned MRR. First voluntary reason: <code> (<x %> of MRR).**

## Involuntary churn: failed payments, recovery rate
## Voluntary reasons
| Code | Accounts | MRR lost | Share of MRR | Avoidable | Last 3 months trend |
|---|---|---|---|---|---|
## By tenure and plan
## What customers said (anonymised)
## Codebook changes this month
## Hand-overs: to growth (patterns), to success (accounts still reachable), to product (features named)
```

## Quality checks

- UNKNOWN stays under 25 %; above that, say the data cannot support conclusions and propose a better exit question.
- The MRR lost in this file equals the churn line of the month's MRR statement.
- No name, address or identifying detail in quotes.

## Mistakes to avoid

- Reporting the drop-down reasons as they are.
- Treating "too expensive" as a pricing finding: it often means the value was not seen. Read the words.
- Drawing a trend from five cancellations.

## Where it goes

`churn/codebook.md` and `churn/YYYY-MM-reasons.md` in the workspace. The summary goes in the month's
`revenue-retention` document and in the metrics pack. Patterns go to the role `growth`, named accounts to the role
`success`, both through the lead.
