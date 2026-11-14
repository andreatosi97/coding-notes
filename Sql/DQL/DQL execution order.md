#db #sql[[SQL Command Types|DQL Type]]

1. [[SELECT FROM|FROM]]: retrieve data from table
2. [[WHERE]]: filter raw rows (pre-aggregation)
3. [[GROUP BY]]: combine rows with same category value
4. Aggregate functions applied per group
5. [[HAVING]]: filter aggregated results
6. [[SELECT FROM|SELECT]]: choose columns to keep
7. [[DISTINCT]]: remove duplicates value
8. [[ORDER BY]]: sort
9. [[LIMIT or TOP]]: limit row count (last filter)

>Rmk: **Coding order**:
```sql
SELECT DISTINCT TOP n col1, ..., AGGR_FUNCT1(val_col1), ...
FROM table_name
WHERE condition
GROUP BY colX, ...
HAVING agg_condition
ORDER BY colY, ... DESC;
```