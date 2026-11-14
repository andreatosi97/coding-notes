#db #sql[[SQL Command Types|DDL Type]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Modify existing table structure
```sql
-- Add column (always at end)
ALTER TABLE table_name ADD new_col TYPE CONSTRAINT;

-- Drop column (loses data!)
ALTER TABLE table_name DROP COLUMN new_col;
```
>Rmk:
>	- Can't insert column in middle without dropping/recreating table
>	- Dropping column = permanent data loss


