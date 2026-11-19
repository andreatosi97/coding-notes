#db #sql[[SQL Command Types|DDL Type]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

```sql
CREATE TABLE table_name (
    var_name VAR_TYPE VAR_CONSTRAINT,
    ...,
    CONSTRAINT constraint_name TABLE_CONSTRAINT
);
```
>Rmk: 
>	- `VAR_TYPE` = [[SQL Data Types]]
>	- `var TYPE CONSTRAINT constraint_name VAR_CONSTRAINT` if we want to name it
### Constraints

Rule DB enforces on data. Violate rule => DB reject the `INSERT`/`UPDATE`.
- `DEFAULT value`: fallback if no value given
- `NOT NULL`: column can’t be empty
- `UNIQUE`: no duplicate values
- `PRIMARY KEY`: `NOT NULL` + `UNIQUE`, one per table and can be composite key (multiple columns) => every row must be identifiable by own key..
- `FOREIGN KEY ... REFERENCES`: value must exist in parent table. Supports `ON DELETE` / `ON UPDATE` (`CASCADE`, `SET NULL`, `RESTRICT`, `NO ACTION`).
- `CHECK (condition)`: value must satisfy expression

Last four can be used at table-lvl, also to perform combination 
- `PRIMARY KEY (col_name1, ...)`
- `UNIQUE (col_name1, ...)`
- `FOREIGN KEY (col_name1, ...) REFERENCES other_table(col_name1, ...)`
- `CHECK (condition)`