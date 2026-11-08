#sql #db
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

**Common SQL data types:**

| Type       | Category  | Notes                          |
| ---------- | --------- | ------------------------------ |
| INT        | Numeric   |                                |
| DECIMAL    | Numeric   | Fixed precision, decimal point |
| CHAR(n)    | String    | Fixed length, pads with spaces |
| VARCHAR(n) | String    | Variable length, dynamic       |
| DATE       | Date/Time | YYYY-MM-DD                     |
| TIME       | Date/Time |                                |
| DATETIME   | Date/Time |                                |

>Rmk: **CHAR vs VARCHAR:**
>	- CHAR(5) always uses 5 chars storage
>	- VARCHAR(5) uses only needed space + overhead (for variable-length data like names, emails, ...)