#db #sql[[SQL Command Types|DQL Type]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Syntax:
```sql
SELECT col1, ..., colN FROM table_name WHERE condition;
```

For condition can use: [[WHERE Operators]] and `IS NULL` / `IS NOT NULL` for null checks.

>Rmk: In Comparison String values need single quotes (`WHERE country = 'Germany'`), Numeric values: no quotes (`WHERE score > 500`)