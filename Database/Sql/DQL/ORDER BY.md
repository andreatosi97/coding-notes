#db #sql[[SQL Command Types|DQL Type]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Syntax:
```sql
SELECT col1, ..., colN FROM table_name ORDER BY colY or idxY ASC; -- or DESC
```

>Rmk: 
>	1. Can use ==index positional reference==
>	2. ASC is the default if omitted, but always specify explicitly for clarity

### Nested sorting

```sql
... ORDER BY colX ASC, colY DESC;
```
**Priority**: first column sorts, second refines within equal first-column values

>Rmk: 1 order matters, 2 only useful when first column has duplicates