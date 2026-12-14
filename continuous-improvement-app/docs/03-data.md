# 03 Data

Locked before any screen reads real data. Not locked yet. The tables below are a first guess and get redone from the fields on the approved mock-up (decision 10).

## Data store
Recommended store for what the app saves: a transactional SQL database (for example a SQL database in Fabric or Azure SQL), because validated records must lock, changes need a history, roles differ, and Power BI reports on the result. Decision number in `decisions.md`: 3.

Recommended source for measured numbers: views in Snowflake, where the labor data already lives. Decision number: 4.

What was checked in vendor documentation on 2026-12-14: Microsoft lists SQL as an officially supported connector for code apps, and stored procedures can be added as data sources. SQL Server is a premium connector. The Snowflake connector for Power Apps is premium, is labelled Preview, and Snowflake's own page says a table needs an integer primary or unique key.

Still unproven:
- That a code app can read a Snowflake view through the connector in this tenant. Microsoft says connectors outside its tested list are expected to work but are untested. Fallback: a scheduled weekly load of the measured numbers into the SQL database.
- Which SQL product the database is created in, and who owns it.
- That the end users have, or can get, Power Apps Premium.

## Schemas (only when the app has its own database)

Names are a proposal. The owner confirms them before any schema is created.

| Schema | Purpose | Allowed in it | Who gets access |
|---|---|---|---|
| lookup (proposed) | Pick lists: DCs, statuses, benefit types | Tables only | App admins through the app |
| core (proposed) | The stored record: initiatives, baselines, estimates, rollout DCs, validations, history | Tables only | Nobody directly |
| ciapp (proposed) | The doorway for the app | Views and procedures only | The app |
| report (proposed) | The doorway for reporting | Reporting views, date table | Report readers |

## What the app reads

| Need or screen | Grain (one row per) | Source view or table | How fresh | Status |
|---|---|---|---|---|
| Baseline and Results: labor hours and volume | DC, department, week ending (Saturday) | Snowflake view, to be written in `sql/` | Weekly | Unknown |
| DC pick list | DC | lookup table in the app database, loaded once | Rarely changes | Unknown |
| Labor rate, to turn hours into dollars | DC or network, year | Finance. Stored in a lookup table | Yearly | Unknown |
| Initiatives list and Initiative screen | Initiative | View in the app doorway schema | Live | Unknown (database not built) |

## What the app writes

| Record | Fields | Stored in | Written by | Who may write |
|---|---|---|---|---|
| Initiative | Name, DC, description, source of idea, submitter, status | core | Procedure | Any user (create). OpEx analyst (change) |
| Baseline | Initiative, measure, weeks used, baseline value, set by, set on | core | Procedure | OpEx analyst |
| Estimate | Initiative, expected hours saved per week, expected dollars per year | core | Procedure | OpEx analyst |
| Rollout | Initiative, owner, implementation date, participating DCs | core | Procedure | OpEx analyst |
| Validation | Initiative, OpEx sign-off, Finance sign-off, validated dollars, note | core | Procedure | OpEx analyst, Finance validator |
| History | What changed, old and new value, who, when | core | Every procedure, in the same transaction | Nobody directly |

## Connection
- Development: not created yet. Sign-in with Microsoft Entra ID. No passwords, keys or secrets in this file.
- Production: when it exists.

## Questions to settle
1. Which Snowflake table holds weekly labor hours and volume by DC and department, and is it trusted for this? Blocks Phase 3.
2. How many weeks make a baseline, and how many weeks after rollout before results count? Blocks Phase 2.
3. Where does the labor rate come from, and who in Finance owns it? Blocks Phase 3.
4. Which SQL product and who owns the database? Blocks Phase 3.
