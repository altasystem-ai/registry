---
name: cohort-retention
description: Builds the cohort retention tables of a subscription business from the MRR ledger - logo retention and revenue retention by start month, gross revenue retention (GRR) and net revenue retention (NRR) on a trailing twelve months basis - with the counts behind each rate, and reads whether cohorts flatten and whether newer cohorts keep better. Use for "NRR", "GRR", "net dollar retention", "cohort table", "logo retention", "revenue retention", "do our customers stay", "expansion offsets churn", task retention. Not for the experiments to improve retention (the role growth) nor for one named account at risk (the role success).
---

# Logo and revenue cohort retention, GRR and NRR

The MRR statement says what moved this month; the cohorts say whether customers stay and grow over their life.

## Inputs to ask for

- The MRR ledger (skill `mrr-movements`), or a subscription history with every change dated since the first paying
  customer.
- The cut wanted: start month (default), plan at start, billing period, acquisition channel, company size.
- `definitions.md`: the churn date rule, the reactivation window.

## The two tables

**Logo retention**: for the cohort of accounts whose first paid month is C, the share still paying in month C+k.

**Revenue retention**: for the same cohort, MRR in month C+k divided by the cohort's MRR in month C. It can exceed
100 % when expansion beats churn and contraction.

Write each cell as a rate with its count or amount in a second table; a cohort of 6 accounts is shown but greyed in
the reading ("too small to read").

## GRR and NRR, trailing twelve months

1. Take every account paying in month M-12 and its MRR then: the starting MRR S.
2. Take the same accounts in month M, ignoring any account that started after M-12.
3. NRR = MRR of those accounts in M (expansion included, churned at 0) / S.
4. GRR = sum over those accounts of min(MRR in M, MRR in M-12) / S. Expansion is excluded, so GRR <= 100 %.
5. Write the bridge between S and the NRR figure: + expansion, - contraction, - churn. Reactivated accounts count as
   retained only if `definitions.md` says so.

When the company is younger than 13 months, give a monthly NRR and GRR (M-1 to M) and say that the annual figure
does not exist yet. Never annualise a monthly NRR by raising it to the 12th power without saying so, and never
present it as the trailing twelve months figure.

## Steps

1. Build the cohort grid from the ledger, months since start across, start months down.
2. Fill both tables, and the counts.
3. Compute GRR and NRR for the month, and the same for the last six months to show their trend.
4. Cut by the dimension asked, only where each group holds about 20 accounts or more.
5. Read: does each curve flatten (and from which month), do newer cohorts sit above or below older ones at the same
   age, where does most loss happen (first three months points to onboarding, around renewal points to value),
   which share of revenue churn comes from contraction rather than full churn.

## Template

```markdown
# Retention as of YYYY-MM (definitions vN)

**NRR (trailing 12 months) <x %>, GRR <x %>. Logo retention at 12 months: <x %> (cohorts of YYYY).**

## NRR and GRR bridge
| Starting MRR (YYYY-MM, n accounts) | Expansion | Contraction | Churn | MRR today | NRR | GRR |
|---|---|---|---|---|---|---|

## Logo retention by start month (%)
| Cohort | Accounts | M0 | M1 | M2 | M3 | M6 | M9 | M12 |
|---|---|---|---|---|---|---|---|---|

## Revenue retention by start month (%)
## Counts and amounts behind the tables
## Reading: flattening point, newer against older cohorts, where the loss happens
## Cuts (plan, period, channel) where groups are large enough
## Caveats
```

## Quality checks

- Month 0 is 100 % in every row; no cell is above 100 % in the logo table.
- The starting group of NRR excludes accounts that started later.
- The NRR bridge closes.
- Annual plans: their renewal months are marked, since churn piles up there.

## Mistakes to avoid

- Averaging cohort percentages without weighting by size.
- Reading a trend from the last two cohorts, which have only a few months of age.
- Comparing an NRR with a published figure that uses another basis (annual cohort, ARR, gross of contraction).

## Where it goes

`retention/YYYY-MM.md` in the workspace, then a `revenue-retention` document with `knowledge_write` (NRR, GRR,
logo retention at 3, 6 and 12 months, the reading, the caveats). Give the tables to the role `growth`.
