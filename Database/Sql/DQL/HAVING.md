#db #sql[[SQL Command Types|DQL Type]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Filter after aggregation (post-`GROUP BY`)

Syntax:
```sql
SELECT category_col1, ..., AGG_FUNC1(value_col1), ... FROM table_name
WHERE condition_before_aggregating
GROUP BY category_col1, ...
HAVING condition_on_aggregated;
```

Example:
```sql
SELECT country, AVG(score) AS avg_score
FROM customers
WHERE score != 0              -- filter raw rows
GROUP BY country
HAVING avg_score > 430;       -- filter aggregated results
```