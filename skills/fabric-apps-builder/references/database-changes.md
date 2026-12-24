# Changing a database that is already in use

For the first build of a database, use `references/database.md`. This file is for a change after the app is live. The script pattern was tested on SQL Server, not yet on a live Fabric database.

**In this file**

- The rule behind it
- Safe order
- The script
- Going back
- Keep a list

## The rule behind it

The live app keeps running its old code until the push finishes. So the database must work with the old code and the new code at the same time. Add first, remove last.

## Safe order

| The change | Steps |
|---|---|
| Add a column | Add it allowing empty values. Update the procedures and views. `check`, `ship`. Fill in the old rows. Make it required later, if at all |
| Add a table, view or procedure | Create it, then ship the code that uses it |
| Add an input to a procedure | Give it a default, so the old code can still call it |
| Rename something | Add the new name, ship the code that uses it, remove the old one later. Never rename in one step |
| Remove something | Ship code that no longer uses it. Check the dependency map and wait until it is certain. Then remove it |
| Change a type or shorten a column | First count the rows that would not fit. Any above 0 means stop and ask the owner |

Views written with `SELECT *` do not pick up a new column by themselves. Run `sp_refreshview` on them, or better, name the columns.

## The script

Two files per change, in the project's `sql/` folder, numbered after the last one: `012_add_owner.sql` and `012_add_owner_undo.sql`. Never edit a script that has already run. Write the next number.

`App.Item` and `Owner` below are examples only.

```sql
SET NOCOUNT ON;
SET XACT_ABORT ON;
BEGIN TRANSACTION;
IF COL_LENGTH('App.Item', 'Owner') IS NULL
    ALTER TABLE App.Item ADD Owner varchar(100) NULL;
COMMIT;
SELECT COUNT(*) AS ColumnsAdded FROM sys.columns
WHERE object_id = OBJECT_ID('App.Item') AND name = 'Owner';
```

A pass is 1. It can be run twice without harm, and an error undoes the whole script.

- Run it on the test copy first, when there is one.
- The owner runs it. Confirm the database name before they do.
- Procedures and views use `CREATE OR ALTER`, each in its own batch.

## Going back

| What went wrong | Way back |
|---|---|
| The new screens | Put the earlier files back, `check`, `ship`. An added column does no harm, so leave it |
| A procedure or view | Run its earlier version from git |
| An added column or table | The undo script, once no code uses it |
| Rows changed or deleted | Only a copy brings them back. Make one before the change |

- The undo script drops what was added, and everything people saved in it. Say so, and get a yes, before the owner runs it.
- A column that was added with a default cannot be dropped until its default constraint is dropped. Name the constraint when adding it, so the undo script can name it too.
- Before changing or deleting rows, copy them: `SELECT * INTO <Schema>.<Table>_before_012 FROM <Schema>.<Table>;`. Compare the two row counts. Remove the copy once the owner is satisfied. The copy holds the same private data as the original.
- Ask whoever runs the database what restore points it has before a large change. Do not promise one that has not been checked.

## Keep a list

`docs/database-changes.md`, one row per script: number, what it does, date, where it has run (test, live), and the check result. This is how the next person knows whether the test and live databases match.
