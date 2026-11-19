#sql #db
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

**Common SQL data types:**

| Type                               | Category  | Notes                          |
| ---------------------------------- | --------- | ------------------------------ |
| INT                                | Numeric   |                                |
| DECIMAL                            | Numeric   | Fixed precision, decimal point |
| CHAR(n)                            | String    | Fixed length, pads with spaces |
| VARCHAR(n)                         | String    | Variable length, dynamic       |
| DATE                               | Date/Time | YYYY-MM-DD                     |
| TIME                               | Date/Time | HH:mm:ss...                    |
| TIMESTAMP/DATETIME2                | Date/Time | DATE + TIME                    |
| INTERVAL (Postgres, Oracle, MySQL) | Date/Time | Span of time                   |

>Rmk: **CHAR vs VARCHAR:**
>	- CHAR(5) always uses 5 chars storage
>	- VARCHAR(5) uses only needed space + overhead (for variable-length data like names, emails, ...)


### INTERVALs in Postgres

Are stored as 3 fields: months, days, microseconds (kept separated because month length vary and “1 day” across DST not always 24h). Can be ==negative==

Can be obtained:
1. Giving this type to a string (can be inserted as string in cols)
  Syntax: `INTERVAL 'n1 part1 n2 part2 ...'`. Ex: `SELECT INTERVAL '1 year 14 months 30 minutes'`
2. By `MAKE_INTERVAL` function:
  Syntax: `MAKE_INTERVAL(years, months, weeks, days, hours, mins, secs)`
  >Rmk: Positional is easy to mess up => named args `part => n` are used (skip unused params). Ex: `MAKE_INTERVAL(days => 3, hours => -2)`
3. Arithmetically:
   Syntax: `INTERVAL + INTERVAL` or `INTERVAL * n`