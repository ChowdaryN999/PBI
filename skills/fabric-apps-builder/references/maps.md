# Dependency map and database map

How to build and refresh `docs/dependency-map.md` and `docs/database-map.md`.

**In this file**

- Dependency map: one per app
- Database map: only after the data model is agreed

## Dependency map: one per app

Every app with its own SQL database keeps `docs/dependency-map.md`: screen, function, view or procedure, table. The owner asked for this in every app. Create it once the live data works, and update it in the same change as the code.

**Never draw it from memory.** A map made that way had two view names that did not exist and left out the functions. Build it from three sources:

1. Database: the query below, for the app's own schemas. It only reads.
2. Which procedures write and which only read: `sys.dm_sql_referenced_entities`, columns `is_updated` and `is_selected`, checked against the procedure text.
3. Code: the function file, the database calls behind it, and the screen file that calls each function. SQL written inside a function never shows in the database query.

```sql
SELECT DISTINCT OBJECT_SCHEMA_NAME(d.referencing_id) + '.' + OBJECT_NAME(d.referencing_id) AS UsedBy,
o.type_desc AS ObjectType,
d.referenced_schema_name + '.' + d.referenced_entity_name AS Uses
FROM sys.sql_expression_dependencies d
JOIN sys.objects o ON o.object_id = d.referencing_id
WHERE o.type IN ('V', 'P')
AND OBJECT_SCHEMA_NAME(d.referencing_id) IN ('<schema 1>', '<schema 2>')
AND d.referenced_schema_name IS NOT NULL
ORDER BY ObjectType, UsedBy, Uses;
```

**What the file holds:** two Mermaid diagrams (opening the app, saving), a screen to function table, an "if you change this table, check these" table with readers, writers and foreign keys, where the code is, and the query for refreshing it. State the commit and date it was built from.

**Check it:** every name in the map must be found in the code or the database, and the diagrams must render.

**Add this rule to the project's `CLAUDE.md`:** "Before changing a table, view, procedure or function, read `docs/dependency-map.md` and list what is affected. Update the map in the same change."

## Database map: only after the data model is agreed

A diagram of tables, columns and relationships in `docs/database-map.md`. The owner wants it only once the data model is designed. The order is:

1. Screens approved.
2. Tables listed in the project's data document, such as `docs/data.md`, and approved.
3. Tables created in the database.
4. Run the query below, and paste its result into a `mermaid` block.

Do not draw it earlier, and do not draw it by hand. A hand-drawn one had wrong table names, a column in the wrong table, and five tables missing. If the owner asks before step 3, show the table list instead and say what is still open.

The query writes the whole diagram, one line per row, from the real tables and foreign keys. It only reads. Change the two schema names. Tested on SQL Server with 12 tables and 17 relationships.

```sql
WITH t AS (
SELECT object_id, name FROM sys.tables
WHERE SCHEMA_NAME(schema_id) IN ('<schema 1>', '<schema 2>')
), lines AS (
SELECT 1 AS part, t.name AS tbl, 0 AS pos, CAST(t.name + ' {' AS nvarchar(400)) AS line FROM t
UNION ALL
SELECT 1, t.name, c.column_id, CAST('  ' + TYPE_NAME(c.user_type_id) + ' ' + c.name
+ CASE WHEN k.pk = 1 AND f.fk = 1 THEN ' PK, FK' WHEN k.pk = 1 THEN ' PK' WHEN f.fk = 1 THEN ' FK' ELSE '' END AS nvarchar(400))
FROM t JOIN sys.columns c ON c.object_id = t.object_id
OUTER APPLY (SELECT TOP 1 1 AS pk FROM sys.indexes i JOIN sys.index_columns ic ON ic.object_id = i.object_id AND ic.index_id = i.index_id
WHERE i.is_primary_key = 1 AND i.object_id = c.object_id AND ic.column_id = c.column_id) k
OUTER APPLY (SELECT TOP 1 1 AS fk FROM sys.foreign_key_columns x WHERE x.parent_object_id = c.object_id AND x.parent_column_id = c.column_id) f
UNION ALL
SELECT 1, t.name, 9999, CAST('}' AS nvarchar(400)) FROM t
UNION ALL
SELECT 2, OBJECT_NAME(x.referenced_object_id), x.constraint_object_id, CAST(OBJECT_NAME(x.referenced_object_id)
+ CASE WHEN MAX(CAST(c.is_nullable AS int)) = 1 THEN ' |o--o{ ' ELSE ' ||--o{ ' END
+ OBJECT_NAME(x.parent_object_id) + ' : "' + STRING_AGG(c.name, ', ') + '"' AS nvarchar(400))
FROM sys.foreign_key_columns x
JOIN sys.columns c ON c.object_id = x.parent_object_id AND c.column_id = x.parent_column_id
WHERE x.parent_object_id IN (SELECT object_id FROM t)
GROUP BY x.constraint_object_id, x.referenced_object_id, x.parent_object_id
)
SELECT line AS Diagram FROM (
SELECT 0 AS part, '' AS tbl, 0 AS pos, CAST('erDiagram' AS nvarchar(400)) AS line
UNION ALL SELECT part, tbl, pos, line FROM lines
) d
ORDER BY part, tbl, pos;
```

- A table with no line to it has no foreign key. Check whether that is on purpose or a missing rule.
- Refresh the map in the same change as any table change.
