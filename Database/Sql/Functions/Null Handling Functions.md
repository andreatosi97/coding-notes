#db #sql

Replace, convert, or check `NULL` values

>Rmk: `NULL = NULL` not TRUE since `UNKNOWN`

### Replace `NULL` w/ Value

`COALESCE(val1, val2, ...)` Returns first non-`NULL` value (Standard [[SQL]])
=> Can put a ==static default as last== arg to always have a fallback

>Rmk: Also exist [[DBMS]] specific vers w/ two params: `ISNULL` SQL Server, `NVL` Oracle, `IFNULL` MySQL. Faster but non portable

Use cases:
- Used before aggregating data (`NULL` is ignored which is often wrong)
- Used before sorting data, `NULL` always sorted first (Ex: `ORDER BY CASE WHEN col IS NULL THEN 1 ELSE 0 END, col`)
- Used before mathematical operations (Pb: `NULL + 5 = NULL`)
- Used "before" (in `ON condition`) [[JOINs]] (otherwise `NULL = NULL` false)

### Replace Value w/ `NULL`

`NULLIF(val1, val2)` Returns `NULL` if `val1 = val2`, else `val1.
For `val` can use either `col` or static values.

Use cases:
- To clean data
- Flag equal values
- To prevent divide by zero (get `NULL` instead of error)

### Check `NULL` (Boolean)

`IS NULL col` Returns true if input `col`/value is `NULL` (negation: `IS NOT NULL col`)

Use case: [[Anti-Joins]]