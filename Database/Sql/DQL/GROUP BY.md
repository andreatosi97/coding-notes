#db #sql[[SQL Command Types|DQL Type]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Aggregate rows by column value

Syntax:
```sql
SELECT FUNCT(category_col1), ..., AGG_FUNC1(value_col1), ... FROM table_name
WHERE condition
GROUP BY FUNCT(category_col1) or idx1, ...;
```
>Rmk: 
>	1. Can use ==index positional reference==
>	2. Common aggregate functions: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`
>	3. Can use ==aliases via `AS`== for naming aggregated `AGG_FUNC1(value_col1)` (name exists only in the query and its result). Ex: `SUM(score) AS total_score`

**Rules:**
- ==Non-aggregated columns== (`FUNCT(category_col1)`) ==must appear in GROUP BY exactly how they are in SELECT==
- Adding columns to GROUP BY increases row count (since it creates more unique combinations): ==rows are aggregated by **vector values**==