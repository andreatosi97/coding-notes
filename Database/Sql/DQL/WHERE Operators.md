#db #sql[[WHERE]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Types:
	[[#1. Comparison Operators]]
	[[#2. Logical Operators]]
	[[#3. Range Operator]]
	[[#4. Membership Operator]]
	[[#5. Search Operator]]

## 1. Comparison Operators

Filter rows by comparing values: condition = `expression1 operator expression2`.
>Ex: 
>	- `col1 = col2`
>	- `funct(col1, ...) = val` (simplest is `col = val`)
>	- `subquery = ...` (Ex: `SELECT AVG(sales) FROM orders`)

**Operators**: `=`, `!=` or `<>`, `>` ,`>=` ,`<`, `<=`.

## 2. Logical Operators

Combine multiple conditions.

**Operators**: `AND`, `OR`, `NOT` (Reverse = exclude matching rows)
Precedence: `NOT` > `AND` > `OR`

>Rmk: Use parentheses to control order

## 3. Range Operator

Inclusive range check
```sql
WHERE col BETWEEN lower_boundary AND upper_boundary
-- equivalent: WHERE col >= lower_boundary AND col <= upper_boundary
```
>Rmk: 
>	- Boundary are included
>	- Works with numbers, dates, strings
>	- `NOT BETWEEN` for exclusion.

## 4. Membership Operator

Check value against a list
```sql
WHERE col IN (val1, ...)
-- useful with NOT
WHERE col NOT IN (val1, ...)
```
>Rmk: Values from subquery allowed: `WHERE id IN (SELECT id FROM other_table)`

## 5. Search Operator

Pattern matching in text with wildcards

Wildcards:
- `%`: zero or more of any characters
- `_`: exactly one character
- `[set]`: any single char in set (ex: `[A-C]`)
- `[^set]`: any single char NOT in set

Ex:
```sql
WHERE name LIKE 'J%'        -- starts with J
WHERE email LIKE '%@%.com'  -- jas @ and ends with .com
WHERE code LIKE 'INV____'   -- INV + 4 chars
WHERE name LIKE '[A-M]%'    -- starts with a letter between A-M
```
