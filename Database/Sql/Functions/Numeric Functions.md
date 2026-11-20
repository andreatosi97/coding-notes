#db #sql[[SQL Functions]]

| Function                                                         | Description                                               |
| ---------------------------------------------------------------- | --------------------------------------------------------- |
| `ROUND(num, n)`                                                  | Round up to `n` decimals (banker's rounding)              |
| `ABS(num)`                                                       | Absolute value                                            |
| `CEILING(num)`                                                   | Smallest integer ≥ value                                  |
| `FLOOR(num)`                                                     | Largest integer ≤ value                                   |
| `SIGN(num)`                                                      | -1, 0, or 1                                               |
| `SQRT(num)`                                                      | Square root                                               |
| `POWER(base, exp)`                                               | Base raised to exponent                                   |
| `RANDOM()` / `RAND([seed])`                                      | Random float 0-1                                          |
| `TO_CHAR(num, 'pattern')` / `FORMAT(num, 'fmtChar' [, culture])` | Format number as numeric value, currency, percentage, ... |

> Rmk: - Use `NULLIF(old, 0)` to avoid divide-by-zero. Ex: `ROUND(part * 100.0 / NULLIF(tot, 0), 2)` - Negative decimals: rounds to tens, hundreds, etc. Ex: `ROUND(1234, -2)` → `1200`

`TO_CHAR` patterns for number:

| Pattern | Meaning                            |
| ------- | ---------------------------------- |
| `9`     | digit, leading zeros suppressed    |
| `0`     | digit, forced (zero pad)           |
| `,`     | group separator (literal comma)    |
| `.`     | decimal point (literal dot)        |
| `G`     | group separator **locale-aware**   |
| `D`     | decimal separator **locale-aware** |
| `L`     | currency symbol **locale-aware**   |
| `$`     | literal dollar sign                |
| `FM`    | strip padding spaces               |
| `MI`    | trailing minus for negative        |
| `PR`    | negative in `<angle brackets>`     |
