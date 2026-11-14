#db #sql[[SQL Command Types|DQL Type]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Aggregate rows by column value

Syntax:
```sql
SELECT category_col1, ..., AGG_FUNC1(value_col1), ... FROM table_name
WHERE condition
GROUP BY category_col1, ...;
```
>Rmk: 
>	1. `value_col` must be used in an aggregate function. 
>	   Common aggregate functions: `SUM`, `COUNT`, `AVG`, `MIN`, `MAX`
>	2. Can use ==aliases via `AS`== for naming aggregated `value_col` (name exists only in the query and its result).
>	   Ex: `SUM(score) AS total_score`

**Rules:**
- ==Non-aggregated columns== (`category_col`) in SELECT ==must appear in GROUP BY==
- Adding columns to GROUP BY increases row count (since it creates more unique combinations): ==rows are aggregated by **vector values**==