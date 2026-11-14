#db #sql[[SQL Command Types|DML Type]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Remove rows from table
```sql
DELETE FROM table_name WHERE condition;
```

>Rmk: Without WHERE deletes ALL rows => **Best practice:** test with SELECT first, confirm rows, then run DELETE. Also watch output: "N rows affected"
### TRUNCATE TABLE

Faster full table clear
```sql
TRUNCATE TABLE table_name;
```
= `DELETE FROM table` (no WHERE) but much faster (skips logging, no row count returned). Then better to use for large tables when removing all data