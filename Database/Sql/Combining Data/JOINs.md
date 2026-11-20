#db #sql

Syntax: `... FROM tableA JOIN_TYPE tableB ON condition`, where condition uses a key for comparison

> Rmk: [[Aliases]] can be useful since they are "retroactive"

## Join Types

1. `INNER JOIN` (default): Returns matching rows only - A ∩ B
   Idea: For each A row adds every matching B row ==duplicating A part if has multiple matching==, depending on `condition` we can also see ==B part duplicated when matches on multiple A's rows==
   **Rmk**: Order doesn't change result. Also = `LEFT JOIN ... WHERE A.key IS NOT NULL`
2. `LEFT JOIN`: Returns all A rows + matching B - A ∪ (A ∩ B)
   Idea: As `INNER JOIN` but completing w/ `NULL, ..., NULL` row as B part if no matches
3. `RIGHT JOIN`: Opposite of `LEFT JOIN` = Return all B rows + matching A - B ∪ (A ∩ B)
   Idea: As `LEFT JOIN` but starting from B
   **Rmk**: = `B LEFT JOIN A`
4. `FULL JOIN`: Returns all A rows + all B rows - A ∪ B
   Idea: As `LEFT JOIN` + all unmatching B rows completed w/ `NULL, ..., NULL` as A part
   **Rmk**: Order doesn't change result
5. `CROSS JOIN`: Returns all possible combinations of every A row w/ every B row (Cartesian Product) - A × B
   Syntax: `SELECT * FROM A CROSS JOIN B` since we combine everything, we don't care about matches => no `ON condition`
   **Rmk**: Order doesn't change result

> Rmk: - `JOINs` can be used for data enrichment but also for checking existence/filtering, the main examples are [[Anti-Joins]] - Multi-table joins: `SELECT * FROM A JOIN_TYPE1 B ON a.id = b.a_id JOIN_TYPE2 C ON b.id = c.b_id` - **NULL Handling**: If join key col contains NULLs, matches fail (NULL ≠ NULL) => fix with same default on both side `ON COALESCE(a.key, Default) = COALESCE(b.key, Default)` or better with `ON a.key IS NOT DISTINCT FROM b.key`

## Join Decision Tree

- Do I need only matches? => INNER
- Do I need to not filter rows? =>
  - Is there a main side/master table? => LEFT JOIN
  - Are both side equals? => FULL JOIN
- Do I need only unmatching for some checks? =>
  - Is there a main side/master table? => LEFT ANTI JOIN
  - Are both side equals? => FULL ANTI JOIN
