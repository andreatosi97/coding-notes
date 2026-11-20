#db #sql[[SQL Functions]]

Manipulate `Time`, `Date`, [[SQL Data Types#INTERVALs in Postgres|`Interval` (Postgres)]] or `Timestamp` (Oracle, Postgres, MySQL)/`DateTime2` (SQL Server) [[SQL Data Types]] that can be taken from different sources:

- Stored column
- Hardcoded string (Ex: `2025-08-20`, usually ISO format)
- From a function: `now()` or `CURRENT_TIMESTAMP` (Postgres) / `GETDATE()` (SQL Server): Current system date & time when query is exec
- `SYSDATETIME()` (not in Postgres): Higher precision (nanoseconds)

Types of functions: extraction, formatting, calculations, validation
[[#1. Part Extraction]]
[[#2. Formatting]]
[[#3. Date Calculations]]
[[#4. Date Validation]]

### 1. Part Extraction

- `EXTRACT` / `DATEPART`
  Syntax: `EXTRACT(part FROM date)` (Postgres) / `DATEPART(part, date)` (SQL Server)
  Returns specified keyword `part` ([[Date Parts & Patterns#EXTRACT Parts (Postgres)|Extract parts]] / [[Date Parts & Patterns#DATEPART/DATEDIFF/DATEADD Parts (SQL Server)|SQL Server parts]]) of `date` as ==number==
  > Rmk: **Postgres**, if input is [[SQL Data Types#INTERVALs in Postgres|`interval`]] it extracts the stored fields so `EXTRACT(DAY FROM INTERVAL '1 month 40 days') = 40`
- `DATE_PART`
  Syntax: `DATE_PART('part', date)` (Postgres)
  Prev w/ `part` as string and double precision ==number== output
- (`TO_CHAR` /) `DATENAME`
  Syntax: (`TO_CHAR(date, 'part')` (Postgres) /) `DATENAME(part, date)` (SQL Server)
  (Special case of `TO_CHAR`: `pattern = part` used as `DATENAME` /) Name of specified `part` of `date` as ==string== (Ex: March, Sunday, ...)
- `DATE_TRUNC` / `DATETRUNC`
  Syntax: `DATE_TRUNC('unit', date [, tz])` (Postgres) / `DATETRUNC(part, date)` (SQL Server)
  **Postgres**: Truncates `date` to specified precision ([[Date Parts & Patterns#EXTRACT Parts (Postgres)|`'unit'`]] $\subset$ `'part'`) returning ==same type of the input, except for `Date` -> `timestamptz`==. It always truncates in session time zone unless specified w/ optional `tz` (override default).
- `EOMONTH`
  Syntax: `EOMONTH(date [, offset])` (SQL Server)
  Returns last day of `date`'s month as ==`Date`== (+/- months)

Use cases:

- Aggregating data: Ex. `SELECT DATENAME(part, date) or DATE_TRUNC('unit', date) AS part, COUNT(*) FROM table GROUP BY 1`
- Filtering data: Ex. `SELECT * FROM table WHERE EXTRACT(part FROM date) = partVal`
  > Rmk: Using integer is faster than string for filtering

### 2. Formatting

= Changing format of a value from one to another = changing how data looks (!= casting).

> Pattern = date format representation composed by 1+ format specifier (Ex: YYYY). In SQL `Date` are always in International Standard format by default.

- `TO_CHAR` / `FORMAT`
  Syntax: `TO_CHAR(date, 'pattern')` (Postgres) / `FORMAT(date, 'pattern' [, culture])` (SQL Server)
  Format date or time value = write input `date` as ==string== in the specified `pattern` (both also for number). `culture`= shows `date` in specific country or region style.
  **Postgres**: `TO_CHAR` uses different [[Date Parts & Patterns#TO_CHAR Patterns (Postgres)|template patterns]] not parts name (also case matter).
  **SQL Server**: `FORMAT` uses [[Date Parts & Patterns#FORMAT Patterns (SQL Server)|different patterns]]
- [[Casting|`CONVERT`]]
  Syntax: `CONVERT(string, dateVal [, styleCode])` (SQL Server)
  Specific use of `CONVERT` to change date or time value to ==string== type formatting it w/ specified `styleCode` (Ex: 34 -> dd-mm-yyyy)

> Rmk: `FORMAT` return `nvarchar`, SQL Server 2012+, rely on .NET CLR => slow on big tables. Prefer `CONVERT(varchar, date, style)` for bulk. Don't use for filter/sort.

Use case:

- Data aggregation: Ex. `... GROUP BY FORMAT(date, 'pattern') or TO_CHAR(date, 'pattern')`
- Data standardization if coming from different db, sources, api, etc

### 3. Date Calculations

- `± INTERVAL` / `DATEADD`
  Syntax: `date ± interval` (Postgres) / `DATEADD(part, quantity, date)` (SQL Server)
  Add/subtract specific time `interval`/`part quantity` (like 3 months) to a `date`, ==returning a `Date` ==
- `-` / `DATEDIFF`
  Syntax: `date - date` (Postgres) / `DATEDIFF(part_unit, start_date, end_date)`
  **Postgres**: Difference between two `dates`. Between two `Dates` returns ==number== of days, between two `Timestamp` returns ==[[SQL Data Types#INTERVALs in Postgres|`Interval` (Postgres)]]== w/ no months part => extract from ==`age(end, start)`== to count full elapsed time
  **SQL Server**: Difference in `part` units between `end_date` and `start_date` counting crossed calendar boundaries, then returns a ==number==
  > Rmk: `DATEDIFF` useful w/ `LAG`

### 4. Date Validation

(`pg_input_is_valid`) / `ISDATE`
Syntax: (`pg_input_is_valid(date_text, 'date')` (Postgres) /) `ISDATE(val)` (SQL Server)
(Particular case of `pg_input_is_valid(input_text, type_text)`: general Postgres function to check type validity /) Check if `val` is a date: `1` if valid, `0` if not

> Rmk: - Used to find bad dates or for safe cast - `ISDATE` accepts ==only standard formats or year-only==. `'2025-08-20'` and `'2025'` ✓, `'20-08-2025'` ✗
