#db #sql 
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Naming cols or tables for that query and its result:
- `col_name AS col_alias` or `FUNCT(col1, ...) col_alias` (don't need to specify `AS` after expressions w/ functs)
- `table_name AS table_alias`

>**Rmk**: Aliases are "retroactive" and can be used before been def.
>Ex: Useful in `JOIN`: `SELECT a.colX, b.colY FROM table1 AS a INNER JOIN table2 AS b ON condition`