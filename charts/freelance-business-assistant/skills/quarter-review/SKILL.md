---
name: quarter-review
description: Writes the quarterly review of a solo practice from the invoices, payments, time log and pipeline - income invoiced and collected against target, utilisation and effective day rate, income by client and by service, client concentration (top client share, top three share, Herfindahl index), payment delays, pipeline coverage of the next quarter - and sets three to five targets for the next quarter. Use for "quarterly review", "how was the quarter", "too dependent on one client", "am I on track", "targets for next quarter", "bilan". Not for the accounts, taxes or cash forecast (roles bookkeeping and finance).
---

# Quarterly review: income, client concentration, targets

Once a quarter, one page that answers four questions: did the practice earn what it needed, at what real rate, from
whom, and is the next quarter covered. Every figure from the files, with its formula.

## Inputs to ask for

- Invoices issued and payments received in the quarter (export of the invoicing tool), excl. VAT.
- The time log of the quarter: billable and non-billable hours or days.
- The pipeline at the end of the quarter, the offer sheet and its rate, the targets set last quarter.
- Costs of the quarter when the owner tracks them (or the yearly costs divided by four, marked as such).

## The measures

```text
Invoiced I_q (excl. VAT) ; collected P_q ; target of the quarter T_q = yearly revenue needed / 4 (or the owner's split)
Progress            = I_q / T_q ; year to date = sum of I / revenue needed
Utilisation         = billed days / working days of the quarter
Effective day rate  = I_q / days worked (billed + non-billed)     -> compare with the rate floor
Realised day rate   = I_q / billed days                            -> compare with the list rate
Client share s_i    = invoiced to client i / I_q
Top client share    = max s_i ; top three share = sum of the three largest s_i
Concentration (HHI) = sum of s_i squared, from 1/n (even across n clients) to 1 (one client)
Payment delay       = average days between due date and payment, per client
Coverage next q.    = (signed work + weighted pipeline starting next quarter) / target of next quarter
```

Read the concentration with the owner's own threshold, written in the setup (for example a top client share the
owner does not want to exceed). Show the trend over four quarters when the files hold them. A practice may choose a
dominant client; the review makes the risk visible: the months of costs covered if that client stopped.

## Steps

1. **Collect** the exports; list what is missing and estimate nothing silently.
2. **Compute** the measures, with a table per client and per service.
3. **Compare** with last quarter's targets: met, missed, and why in one line each.
4. **Read** the three findings that matter most: for example income behind target, effective rate under the floor,
   a client over the threshold, a payer who is always late, a service that sells at a lower realised rate.
5. **Targets** for next quarter: three to five, each measurable, each with its first action (raise the rate for new
   clients from a date, two proposals to new sectors, invoices within N days of the period's end, one case study).
6. **Feed back**: a new rate floor if the inputs changed (skill `rate-and-offer`), the stage probabilities from real
   conversion (skill `lead-follow-up`).

```markdown
# Quarterly review YYYY-Qn

**In three lines.** Income ... of target ...; effective day rate ... against floor ...; top client ...% of income.
## Income
| | Invoiced | Collected | Target | Progress |
## By client
| Client | Invoiced | Share | Days | Realised day rate | Average payment delay |
Top client share ... ; top three ... ; HHI ... ; months of costs covered without the top client ...
## By service
| Service | Invoiced | Days | Realised day rate |
## Time
Working days ..., billed ..., utilisation ..., effective day rate ...
## Pipeline and coverage of next quarter
## Last quarter's targets: met or missed, and why
## Next quarter: targets and first actions
| Target | Measure | First action | Date |
```

## Quality checks

- Invoiced and collected are never mixed; amounts excl. VAT; one currency, with the rate used for any conversion.
- Each share and rate shows its numerator and denominator.
- Targets are few, measurable and owned by {{owner_display}}; none depends on a client's decision alone.

## Limits

- This is a management view, not the accounts: profit, taxes and contributions are the accountant's. When the space
  has the role `bookkeeping` or `finance`, take its figures for invoiced, collected and costs, and send it the review.
- Write in `quarters/`, and the summary as the knowledge document `freelance-quarter`.
