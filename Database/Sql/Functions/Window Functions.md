#db #sql

Perform calculations across row sets (subsets of data) w/o losing detail by `OVER` clause (which def a window or subset)
## Concept

| Aspect      | Window Functions                      | vs `GROUP BY`               |
| ----------- | ------------------------------------- | --------------------------- |
| Granularity | Preserved (= same rows)               | Changes (n rows → m groups) |
| Functions   | Aggregate + Ranking + Value           | Aggregate only              |
| Use case    | Complex analytics, since keep details | Simple aggregation          |

>Rmk: Since granularity is preserved, allows aggregation w/ != partitions/groupings in the same query

## Syntax

[[#1. Function Categories|1 FUNCTIONS]] OVER ([[#2. `PARTITION` clause|2 PARTITION]] [[#3. `ORDER` clause|3 ORDER]] [[#4. `FRAME` clause|4 FRAME]])
```sql
FUNCTION(expression) OVER (
  [PARTITION clause]    -- Ex: [PARTITION BY col1, col2, ...]
  [ORDER clause]        -- Ex: [ORDER BY col1 [ASC|DESC], ...]
  [FRAME clause]        -- Ex: [ROWS BETWEEN lower AND upper]
)
```

### 1. Function Categories
Perform calculations w/in a window. Categories: 
- **[[Window Aggregate|Aggregate]]**: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`         
- **[[Window Ranking|Ranking]] (Integer)**: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE` 
- **[[Window Ranking|Ranking]] (Percent)**: `CUME_DIST`, `PERCENT_RANK`                 
- **[[Window Value|Value / Analytic]]** (Access specific val): `LEAD`, `LAG`, `FIRST_VALUE`, `LAST_VALUE`

>Rmk: Input expression can be empty, col, static vals or conditional logic ([[CASE Statement]])

### 2. `PARTITION` clause
Split data into partitions (= windows), divide rows into groups based on cols combination.
It's **optional** for all functions.

### 3. `ORDER` clause
Sort within window.
**Optional** for Aggregate type. **Required** for Ranking and Value types.

### 4. `FRAME` clause
Define a subset of rows w/in each window that is relevant to the calculation. Must be used w/ `ORDER BY`.
**Optional** for Aggregate type and `FIRST`/`LAST` functions ($\in$ Value type). **Not allowed** for Ranking type and `LEAD`/`LAG` functions ($\in$ Value type).

**Syntax**: `FRAME_TYPE BETWEEN LOWER_VAL AND UPPER_VAL`
**Frame types**: 
- `ROWS`: counts rows => OFFSET = N rows before/after
- `RANGE`: counts vals def by `ORDER BY`, peering equal ones (==same result for all peers==) => OFFSET = how much to add/subtract to current val (must be only one ordering col + offset must be of associated type: numeric or interval) & `CURRENT ROW` = this row + all peers
**Frame boundaries**: for both lower and upper are `CURRENT ROW`, `UNBOUNDED PRECEDING`, `OFFSET PRECEDING`, `CURRENT ROW`, `UNBOUNDED FOLLOWING`, `OFFSET FOLLOWING`, only needing lower < upper.

>Rmk: W/ `ORDER BY` $\exists$ default frame: `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` (running total)

## Rules / Limitations

1. Can be used **only in `SELECT` and `ORDER BY`**: not in `WHERE`, `GROUP BY`, `HAVING`, ...
2. **No nesting**: window inside window = error
3. **Executes after `WHERE`**: ==filtering happens first==
4. Can be used **w/ `GROUP BY`**: window can only reference grouping columns/aggregated expression. Ex:
```sql
SELECT grouping_col, AGGR_F_X(col),
       WINDOW_F() OVER (ORDER BY AGGR_F_Y(col) or grouping_col DESC) -- OK
FROM table
GROUP BY grouping_col;

SELECT grouping_col, SUM(col),
       WINDOW_F() OVER (ORDER BY col DESC) -- ERROR
FROM table
GROUP BY grouping_col;
```