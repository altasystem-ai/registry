---
name: data-quality
description: Checks an export before any analysis: what one row is, row counts, duplicates, missing values, ranges, dates and time zones, units and currency, and joins that multiply rows; ends with a verdict usable, usable with caveats, or not usable. Use when a new export lands in the inbox, "check this file", "can we trust this", "the numbers look off", or before any analysis. Not for answering the business question itself (skill exploratory-analysis).
---

# Checking the quality of an export

A wrong figure delivered with confidence is worse than no figure. Check the file before trusting it, every time a new
file arrives, even when last week's export from the same source was clean.

## Inputs to ask for

The file, what one row is supposed to be (one order, one order line, one user per day), the period it should cover,
and how it was produced (which tool, which filters, which time zone).

## Steps (in this order)

1. **Size.** Count the rows and columns. If the file is too large to read whole, stop: say how much you could read
   and ask for an aggregate. Do not check a sample and call the file clean.
2. **Grain.** Find the key that should be unique (order id, or user id + date). Count distinct keys against rows.
3. **Duplicates.** Exact duplicate rows, then duplicate keys with different values (which one is right?).
4. **Missing values.** Per column: count and share of empty, `null`, `0`, `N/A`, `-`. Above 5 % on a column the
   analysis uses: caveat. Above 20 %: not usable for that column without an explanation.
5. **Ranges.** Min and max of each number: negative quantities, prices of 0, ages of 150, dates in 1970 or the future.
6. **Dates and time zones.** Format (day/month against month/day: look for a day above 12), time zone (UTC or local;
   orders just after midnight move to another day), first and last date against the expected period, gaps
   (days with zero rows).
7. **Units and currency.** One currency per column or a currency column? Cents or units? Tax included or not?
   Thousand separators and decimal commas read correctly?
8. **Categories.** Distinct values of each label column: spelling variants ("FR", "France", "france"), test values.
9. **Joins.** If two files are combined, count rows before and after. More rows after a join means a key is not unique
   on one side: the join multiplies rows and inflates sums.
10. **Reconcile.** Compare one total with a figure known elsewhere (the billing total of the month, last week's note).
    A gap above 1 % gets an explanation before use.

## Template

```markdown
# Check: <file>  (YYYY-MM-DD)
- One row is: <...>   Key: <columns>   Rows: N   Columns: M
- Period: <first date> to <last date>, time zone <tz or unknown>
- Duplicates: <n exact, n on key>
- Missing: <column: n (x %)>, ...
- Out of range: <column: what, n rows>
- Units / currency: <...>
- Categories to clean: <column: variants>
- Join check: <rows before -> after>
- Reconciliation: <total here> vs <reference> (gap x %)
- Verdict: usable | usable with caveats: <...> | not usable: <what to ask for>
```

## Rules

- Never fix the source file: it stays as received in `inbox/`. Write the cleaning rule in the check and apply it in
  your computation, or ask for a corrected export.
- Every row removed is counted and explained ("removed 14 test orders, email domain of the company").
- A field you cannot interpret is asked about, not guessed.
- Personal details seen while checking (names, e-mails) never go into the check file: count them, do not copy them.

## Where it goes

`checks/YYYY-MM-DD-<file>.md`, and one line in `sources.md` (file, row, count, period, tz, verdict). The verdict goes
at the top of every analysis that uses the file.
