#db #sql[[SQL Command Types|DQL Type]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Remove duplicate values

Syntax:
```sql
SELECT DISTINCT col1, ..., colN FROM table_name;
```

Applies to entire row (combination of selected columns), so each unique ==vectorial combination== appears once

>**Warning:** don't use blindly
>	- Expensive operation (DB must check uniqueness)
>	- If column is already unique (ex: id), `DISTINCT` adds overhead with no benefit, so only use when duplicates exist and you need to remove them