---
name: snowflake-query-planning
description: Plans and writes Snowflake SQL the right way. Use whenever the user asks for a Snowflake query, view, table, report dataset, or asks why a query is slow or wrong. Picks the best Snowflake feature for the job and writes a short plan for approval before any SQL.
---

# Snowflake query planning

Never go straight to SQL. First work out what is being asked, pick the best Snowflake feature for it, write a short plan, and get a yes. Then write the query and check it.

Source: Snowflake documentation at docs.snowflake.com, read December 2026. Snowflake changes often. When a feature below matters to the answer, open the linked page and confirm it before relying on it. Never invent a function or a keyword. If unsure whether something exists, look it up or say so.

## Step 1: understand the ask

Write these down in plain words before anything else:

1. The question the user wants answered, in one sentence.
2. The grain of the result: one row per what?
3. The filters: which DCs, which dates, which statuses.
4. The columns the user needs to see. Nothing extra.
5. Where the result goes: a one-time answer, a Power BI report, an app screen, or a scheduled load.

If the grain is unclear, ask. One question only. A wrong grain is the most common cause of wrong numbers.

## Step 2: check what is already known

Look before asking.

- `docs/reference/` for facts the user has already given (for example which WMS a DC runs).
- `docs/03-data.md` for source tables, grain and refresh.
- `sql/` for an existing view that already does part of the job. Reuse it. Do not write the same join twice.

If a needed fact is missing (a table name, a join key, which WMS a DC runs), ask the user. Do not guess table or column names. Different DCs can run different WMS systems with different tables, so never assume one query fits every DC.

## Step 3: pick the best approach

Match the shape of the problem to the feature. Choose one and say why.

### Query shape

| The user wants | Use | Notes |
|---|---|---|
| Latest record per key, or top N per group | `QUALIFY` with `ROW_NUMBER()` | Filters on a window function without a subquery. Add a tiebreaker column to the ORDER BY so the result is the same every run |
| Running total, moving average, compare to previous row | Window functions with `OVER (PARTITION BY ... ORDER BY ...)` | State the frame (`ROWS BETWEEN ...`) yourself. Do not rely on the default frame |
| Previous or next value | `LAG`, `LEAD` | |
| The value from the row with the highest or lowest something | `MAX_BY`, `MIN_BY` | Avoids a self-join |
| Rolling window over time where data has gaps | Window frame with `RANGE BETWEEN INTERVAL ... PRECEDING AND CURRENT ROW` | Based on time, not row count |
| Match each row to the closest earlier timestamp in another table | `ASOF JOIN` with `MATCH_CONDITION` | Keeps every row of the left table |
| Bucket timestamps into fixed slices | `TIME_SLICE`, or `DATE_TRUNC` for calendar periods | |
| Rows to columns, or columns to rows | `PIVOT`, `UNPIVOT` | |
| A sequence of events in order (down then up, start then stop) | `MATCH_RECOGNIZE` | |
| A parent and child hierarchy of unknown depth | Recursive CTE | Can loop forever on bad data. Limit it while testing |
| JSON or array data | `:` path, `::` cast, `LATERAL FLATTEN` | Always cast extracted values to a real type |
| Several steps that build on each other | CTEs in a `WITH` clause | Name each CTE for what it holds. Do not reuse a real table name |
| Insert and update in one statement | `MERGE` | Remove duplicates from the source first with `QUALIFY ROW_NUMBER() ... = 1` |
| All columns except a few | `SELECT * EXCLUDE (...)` | Only for quick checks. Name the columns in anything saved |
| Group by every non-aggregated column | `GROUP BY ALL` | |

### Where the result should live

| Need | Use | Why |
|---|---|---|
| Simple, cheap logic that must always be current | A regular view | Nothing to store or refresh |
| One table, heavy query, data changes rarely, read often | Materialized view | Always current, but one table only, no joins, no window functions. Needs Enterprise Edition and costs storage plus upkeep |
| Joins or aggregations kept fresh on a schedule | Dynamic table | Write the SELECT and a target lag. Snowflake handles the refresh. Minimum lag is 1 minute |
| Stored procedures, several statements, cron times, outside calls | Streams and tasks | You write and own the merge logic |
| Scratch data for this session only | Temporary table | Gone when the session ends. It hides a real table with the same name, so pick a clear name |
| Working data that can be rebuilt | Transient table | No Fail-safe, so cheaper, and not recoverable after Time Travel |
| Data that must be recoverable | Permanent table | The default |
| Reuse the output of a query just run, or of SHOW and DESCRIBE | `RESULT_SCAN(LAST_QUERY_ID())` | |
| See data as it was earlier, or test on a safe copy | Time Travel (`AT`, `BEFORE`), zero-copy `CLONE` | |

Recommend the simplest one that works. A regular view first. Move up only when there is a real speed or freshness reason, and say what it costs.

### Speed options that need an admin

Do not turn these on. Name the one that fits and let the user take it to whoever owns the warehouse.

| Option | Helps with |
|---|---|
| Clustering key | Equality and range filters on the same columns, again and again |
| Search optimization | Point lookups, substring and pattern searches, searches inside VARIANT |
| Query acceleration | Large scans with selective filters, ad hoc analysis |
| Materialized view | Repeated heavy queries on one table |
| Bigger warehouse | Queries that spill to disk or sit in a queue |

## Step 4: write the plan and wait

Show the user this plan. Write no SQL until they say yes.

```
Plan
1. Question:      <one sentence>
2. Result grain:  one row per <what>
3. Sources:       <table or view>, joined on <key>, for each one
4. Filters:       <DCs, date range, statuses>
5. Logic:         <each calculation in plain words>
6. Approach:      <feature chosen from Step 3> because <reason>
7. Considered:    <other option> and why it was not chosen
8. Output:        <columns>, including week ending (Saturday) if weekly
9. Checks:        <how we will know the numbers are right>
10. Not sure of:  <anything assumed or still unknown>
```

Keep it short enough to read in one minute. Line 10 is never left out. If nothing is uncertain, say so.

## Step 5: write the query

### Rules that keep it fast

- Name the columns. No `SELECT *` in anything saved. Snowflake reads only the columns a query names.
- Filter early, and filter on the columns the table is sorted by, usually a date. This lets Snowflake skip whole blocks of data.
- Keep filter columns bare. Compare the column to a value. Wrapping the column in a function, such as `UPPER(col) = 'X'`, makes skipping data less effective.
- Do not put a subquery in a filter that needs to skip data. Snowflake does not skip blocks based on a subquery, even one that returns a single value. Work the value out first, then filter on it.
- Avoid `LIKE '%text'` with a leading wildcard on big tables. It can force a full scan.
- Every join has a condition, written in `ON`, not in `WHERE`. A filter in `WHERE` on the outer side of a `LEFT JOIN` quietly turns it into an inner join.
- Know the grain of both sides before joining. If one row can match many, the row count explodes and totals double. Aggregate to the join grain first, then join.
- Use `UNION ALL` unless duplicates really must be removed. `UNION` does extra work to remove them.
- Remove `DISTINCT` and `GROUP BY` that do not change the row count. If `DISTINCT` is hiding duplicate rows, fix the join that caused them.
- For range joins on timestamps, join on an equal key first (same DC, same day or hour), then apply the exact range in `WHERE`.
- Break a long query into named CTEs, one job each: filter, then join, then aggregate, then window.

### Rules that keep it right

- Weekly data uses the Sunday to Saturday week and always carries a week-ending (Saturday) column. Snowflake's default week starts on Monday, and the result of `DATE_TRUNC('week', ...)` and `LAST_DAY(..., 'week')` changes with the `WEEK_START` session setting. A view cannot set that. So work the Saturday out in a way no setting can change:

  ```sql
  DATEADD(day, MOD(13 - DAYOFWEEKISO(activity_date), 7), activity_date) AS week_ending
  ```

  `DAYOFWEEKISO` always returns Monday as 1 and Sunday as 7, whatever the session setting. Prove it once per query with three known dates: a Sunday, a Wednesday and a Saturday should all land on the same Saturday.
- Do not use `WEEK()` or `WEEKOFYEAR()` for week labels. They depend on session settings and can disagree between users. Use the week-ending date.
- State window frames in full. Add a unique tiebreaker to every window `ORDER BY`.
- Cast values pulled out of JSON with `::`.
- Check how NULL behaves in every join key, filter and division. Guard division with `NULLIF(x, 0)` or `DIV0`.
- Qualify every object with database and schema. Use the same alias and the same letter case each time. Besides being readable, an exact text match is one of the conditions for Snowflake to reuse a cached result.
- Put a comment block at the top: purpose, grain, sources, author, date.

## Step 6: check before handing it over

1. Run `EXPLAIN` on the query. It builds the plan without running the query and needs no running warehouse. Compare partitions assigned with partitions total. If nearly all are assigned, the filter is not skipping data.
2. Give the user the checks to run, with the expected answer beside each:
   - Row count, and whether it matches the grain in the plan.
   - A duplicate check on the grain columns. It should return zero rows.
   - One total compared with a report the user already trusts.
3. If the user reports it is slow, ask for these from the Query Profile and match them:

| What the profile shows | Likely cause | Fix |
|---|---|---|
| A join that puts out far more rows than went in | Exploding join | Fix or add the join condition, or aggregate first |
| Partitions scanned close to partitions total | Poor pruning | Filter on the sort column, keep the column bare |
| Bytes spilled to local or remote storage | Too much data in memory | Filter earlier, smaller batches, or a bigger warehouse |
| An Aggregate sitting on top of a UnionAll | `UNION` where `UNION ALL` would do | Switch to `UNION ALL` |
| A table scan with no filter | Missing `WHERE` | Add one |

4. Say plainly what was checked and what was not. A query that has only been read, not run, is not tested.

## Learn as you go

When the user gives a fact worth keeping (a table name, a join key, a business definition, a trick that fixed a slow query), offer to save it to `docs/reference/`. Ask first, show the exact words and the file, and save only after a yes. Never save a guess.

## Where to look things up

Open the page before using a feature you are not sure of.

- All commands: https://docs.snowflake.com/en/sql-reference-commands
- Query syntax: https://docs.snowflake.com/en/sql-reference/constructs
- Functions: https://docs.snowflake.com/en/sql-reference-functions
- Date and time, calendar weeks: https://docs.snowflake.com/en/sql-reference/functions-date-time
- Window functions: https://docs.snowflake.com/en/sql-reference/functions-window-syntax
- QUALIFY: https://docs.snowflake.com/en/sql-reference/constructs/qualify
- ASOF JOIN: https://docs.snowflake.com/en/sql-reference/constructs/asof-join
- Joins: https://docs.snowflake.com/en/user-guide/querying-joins
- CTEs: https://docs.snowflake.com/en/user-guide/queries-cte
- Time-series: https://docs.snowflake.com/en/user-guide/querying-time-series-data
- JSON and FLATTEN: https://docs.snowflake.com/en/user-guide/querying-semistructured
- MERGE: https://docs.snowflake.com/en/sql-reference/sql/merge
- EXPLAIN: https://docs.snowflake.com/en/sql-reference/sql/explain
- Pruning and micro-partitions: https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions
- Speed options compared: https://docs.snowflake.com/en/user-guide/performance-query-options
- Query Profile: https://docs.snowflake.com/en/user-guide/ui-query-profile.html
- Query insights: https://docs.snowflake.com/en/user-guide/query-insights
- Result cache: https://docs.snowflake.com/en/user-guide/querying-persisted-results
- Views vs materialized views: https://docs.snowflake.com/en/user-guide/views-materialized
- Dynamic tables decision guide: https://docs.snowflake.com/en/user-guide/dynamic-tables-comparison
- Temporary and transient tables: https://docs.snowflake.com/en/user-guide/tables-temp-transient

## Rules for this skill

- Plan first, SQL second. No exceptions for "quick" queries that will be saved or shared.
- One recommendation, with the reason and the runner-up. Not a menu.
- Read-only by default. Never run `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `DROP`, `TRUNCATE`, `ALTER` or `CREATE OR REPLACE` without the user saying yes to that exact statement.
- When the user has to run SQL, hand over the SQL itself, ready to run.
- Plain words. The readers are operations people, not database engineers.
