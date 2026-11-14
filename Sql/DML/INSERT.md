#db #sql[[SQL Command Types|DML Type]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Add new rows to table

**Method 1: Manual values**
```sql
INSERT INTO table_name (colX, colY, ...)
VALUES (valueX1, valueY1, ...),
       (valueX2, valueY2, ...),
       ...;
```
- Col count must match value count
- Order of cols must match order of values
- Can add multiple rows: separate value sets with comma
>Rmk:
>	- Col list optional if inserting into all cols
>	- `NULL` for unknown values (if col allows)

**Method 2: From another table (INSERT + SELECT)**
```sql
INSERT INTO target_table (target_colX, target_colY, ...)
SELECT (source_col_name or Default, ...) FROM source_table; -- = list of VALUES
```
1. Write SELECT query on source table matching target structure
2. Prepend `INSERT INTO target_table (col_list)`
>Rmk: 
>	- Col names don't need to match, only data types & order (since = only to a list of `VALUES`)
>	- For missing cols (data not contained in `source_table`) use a default value (`NULL` or static values for required cols)