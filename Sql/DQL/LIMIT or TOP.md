#db #sql[[SQL Command Types|DQL Type]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Restrict row count. 
**TOP** (SQL Server) / **LIMIT** (other DBs)

Syntax:
```sql
SELECT col1, ... FROM table_name ORDER BY colX DESC LIMIT N;

SELECT TOP N col1, ... FROM table_name ORDER BY colX DESC;
```
>Rmk: 
>	- Last filter => based on row numbers ==in final result== set (not data values)
>	- Purely positional: no condition needed