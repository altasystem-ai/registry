---
name: sql-query
description: Writes a read-only SQL query or a spreadsheet formula for a person to run, in the dialect asked first, with clear CTEs, explicit joins, comments on every assumption and a check query for row counts. Use for "write me the query", "SQL for", "how do I get this out of the database", "a formula for the spreadsheet", or when an analysis needs an export that does not exist yet. Not for running anything: you have no database access.
---

# A query for a person to run

You cannot run the query. So it must be readable by the person who runs it, safe, and checkable from its result.

## Inputs to ask for (dialect first)

1. **The dialect or tool**: PostgreSQL, MySQL, SQLite, BigQuery, Snowflake, SQL Server, or a spreadsheet (which one).
   Read the block `data-sources` first; ask only if it does not say. Date functions differ in each.
2. **The tables and their columns** (a schema export, or the header rows of each table), and what one row is.
3. **What the result must be**: one row per what, which columns, which period, which time zone.

## Steps

1. Write the expected output first: its columns and one example row.
2. Build with CTEs, one step per CTE, named for what they hold (`orders_march`, `first_order_per_customer`).
3. Joins explicit (`JOIN ... ON`), never a comma join. For each join, write in a comment whether the key is unique
   on the right side; if not, aggregate before joining.
4. Filters in one place, commented: period with a half-open range (`>= start AND < end`), time zone conversion,
   test accounts excluded.
5. Select only the columns needed. No personal columns (names, e-mails, phones) unless the question needs them;
   use ids.
6. Add a `LIMIT` on exploratory queries; remove it only for the final aggregate.
7. Write the check query that goes with it.
8. Say the expected size of the result: if it may exceed a few thousand rows, aggregate further.

## Template

```sql
-- Purpose: <question, link to the brief>
-- Dialect: <PostgreSQL 15>
-- Returns: one row per <week x channel>, columns <...>
-- Assumptions:
--   1. orders.created_at is stored in UTC; reported in Europe/Paris
--   2. status = 'test' marks test orders
--   3. a customer is identified by customer_id, not e-mail
WITH orders_in_period AS (
  SELECT order_id, customer_id, total_amount, channel,
         created_at AT TIME ZONE 'Europe/Paris' AS created_local
  FROM orders
  WHERE created_at >= '2026-03-01' AND created_at < '2026-04-01'
    AND status <> 'test'
),
weekly AS (
  SELECT date_trunc('week', created_local) AS week, channel,
         COUNT(DISTINCT order_id) AS orders,
         SUM(total_amount) AS revenue
  FROM orders_in_period
  GROUP BY 1, 2
)
SELECT * FROM weekly ORDER BY week, channel;

-- Check: row counts at each step; orders here must equal SUM(orders) above
SELECT COUNT(*) AS rows_total, COUNT(DISTINCT order_id) AS distinct_orders
FROM orders_in_period;
```

## Spreadsheets

Give the formula with the exact ranges and the sheet name, one line of meaning per formula: `COUNTIFS`, `SUMIFS`,
`AVERAGEIFS` with explicit criteria; `MEDIAN(IF(...))` or `PERCENTILE` for distributions; a pivot described field by
field (rows, columns, values, filters). Say whether the separator is `,` or `;` for the owner's locale.

## Rules

- Read only: `SELECT` and `WITH`. Never `INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `TRUNCATE`, `GRANT`.
- `COUNT(DISTINCT id)` when counting people or orders after a join.
- Division guarded against zero (`NULLIF(denominator, 0)`).
- Every number in the query (a date, a status, a threshold) is explained in a comment.

## Where it goes

`queries/YYYY-MM-DD-<topic>.sql`. In the thread: what it returns, how to run it, where to put the result
(`inbox/<name>.csv`), and the check to compare.
