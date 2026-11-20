#db #sql

Combine results of two queries (vertical concatenation)
Syntax:

```sql
SELECT col1, ..., colN FROM table_a

SET_OPERATOR

SELECT col1, ..., colN FROM table_b

ORDER BY colX;  -- only allowed here
```

### Types

| Operator         | Behavior                                    | Duplicates |
| ---------------- | ------------------------------------------- | ---------- |
| `UNION`          | A ∪ B (all distinct rows)                   | removed    |
| `UNION ALL`      | A + B (all rows)                            | kept       |
| `EXCEPT`/`MINUS` | A \ B (rows in A not in B => order matters) | removed    |
| `INTERSECT`      | A ∩ B (rows in both)                        | removed    |

**Performance Note**:

- `UNION ALL` faster than `UNION` (no deduplication sort)
- `EXCEPT` / `INTERSECT` internally use sort/merge or hash
- Prefer `NOT EXISTS` / `EXISTS` for large anti/inner joins

### Rules

1. **Same number of columns** in both queries
2. **Compatible data types** (implicit conversion allowed) per position not per column name (doesn't matter)
3. **No ORDER BY** in individual queries (only at end of final result)
4. **Col names taken from first query**, so use aliases there in case

> Rmk: - Can add a col (Ex: `source`) w/ a static value != for each query (`SELECT 'source_name' AS source, col1, ...`) - Keep attention to info you are combining and that they make sense

### Use Cases

- To obtain report, Ex: Get all `persons` data in a DB: combine `customers`, `suppliers`, `students`, ...
  For example when a DB is divided into multiple tables to optimize performance, Ex: An `orders` table for each year
- Analyse `customers` which are also `employees` (`INTERSECT`), Or analyse `customers` which are not `employees` (`EXCEPT`)
- Find the difference w/ previously loaded data `SECOND_BATCH_SELECT EXCEPT FIRST_ONE` or check completeness of data in a DB
- Find symmetric difference = `(A EXCEPT B) UNION (B EXCEPT A)`
