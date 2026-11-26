#db #sql

$\approx$ switch in other prog lang

## Syntax

```sql
CASE
  WHEN condition1 THEN result1
  WHEN condition2 THEN result2
  ...
  ELSE default_result
END
```

- **Order matters**: evaluates top-down, stops at first true
- **ELSE optional**: if omitted default is `NULL`
- All results must have **same data type**
- Can be used in different clauses: `SELECT`, `WHERE`, `GROUP BY`, `ORDER BY`, `JOIN ON`, `HAVING`
  Ex: Custom sort, `ORDER BY CASE status WHEN 'urgent' THEN 1 WHEN 'high' THEN 2 ELSE 3 END`
### Simple Form Syntax
Used for columns mapping only: we evaluate only on **one col** and it's like using **only `=`** operator
```sql
CASE column WHEN value1 THEN result1 ... ELSE default END`
```

## Use Cases

Main pt = data transformation: derive new info/create new col based on existing data

1. Categorize Data (Bucketing) + Data Aggregation: Associate data w/ categories based on conditions => we can use categories to aggregate 
   Ex:
```sql
CASE
  WHEN cond1 THEN category1_val
  WHEN cond2 THEN category2_val
  ...
  ELSE defaultCategory_val
END AS category
...
GROUP BY category
```

2. Map Values (Encode/Decode Codes): Transform data from one to another (ex: code/abbreviation <-> readable meaning). Usually w/ [[CASE Statement#Simple Form Syntax||simple form]]
   Ex:
```sql
CASE col WHEN code1 THEN val1 WHEN ... ELSE default END
```

3. Handle NULLs Before Aggregation: `WHEN expression IS NULL THEN val`, otherwise keep using `COALESCE(expression, val)`

4. Conditional Aggregation ($\approx$ Flag + Aggregation): Apply aggregate function only on subset of data fulfilling certain conditions
   Ex:
```sql
-- Count orders with sales > 30 per customer
AGGR_FUNCT(CASE WHEN expression THEN 1 ELSE 0 END AS flag) ... GROUP BY col
```