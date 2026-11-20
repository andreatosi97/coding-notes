#db #sql[[SQL Functions]]

| Function                                              | Description                                                                  |
| ----------------------------------------------------- | ---------------------------------------------------------------------------- |
| `CONCAT(str1, str2, ...)`                             | Join 2+ strings (NULL → empty)                                               |
| `UPPER(str)`                                          | Convert all to uppercase                                                     |
| `LOWER(str)`                                          | Convert all to lowercase                                                     |
| `TRIM(str)`                                           | Remove leading & trailing spaces                                             |
| `LTRIM(str)`                                          | Remove leading spaces only                                                   |
| `RTRIM(str)`                                          | Remove trailing spaces only                                                  |
| `REPLACE(str, old, new)`                              | Replace all occurrences of `old` w/ `new`                                    |
| `LENGTH(str)` / `LEN(str)`                            | Character count (SQL Server exclude trailing spaces)                         |
| `OCTET_LENGTH(str)` / `DATALENGTH(str)`               | Byte count (incl. trailing spaces)                                           |
| `LEFT(str, n)`                                        | First `n` characters                                                         |
| `RIGHT(str, n)`                                       | Last `n` characters                                                          |
| `SUBSTRING(str, start, len)`                          | Extract substring (1-indexed & `len` can exceed `str`)                       |
| `STRPOS(str, find)` / `CHARINDEX(find, str)`          | Position of first occurrence (1-indexed, 0 if not found)                     |
| `REGEXP_INSTR(str, regex)` / `PATINDEX(pattern, str)` | Position of pattern match (wildcards)                                        |
| `FORMAT(text_with_placeholders, args...)`             | Format the input string inserting `args...` in placeholder: like C `sprintf` |

> Rmk: `CONCAT` vs `+`: - `CONCAT`: NULL treated as empty string, auto-converts types - `+`: NULL + anything = NULL, no auto-convert

```sql
-- Concat is safe
SELECT CONCAT(first_name, ' ', last_name) AS full_name;

-- + with COALESCE fallback
SELECT COALESCE(first_name, '') + ' ' + COALESCE(last_name, '') AS full_name;
```

### FORMAT

Syntax: `FORMAT(text, VARIADIC "any")`

Placeholders Syntax: `%[position][flags][width]type`
Types:

- `%s` string (NULL → empty)
- `%I` SQL identifier (quote if needed)
- `%L` SQL literal (quote, NULL → `NULL`)
- `%%` literal `%`
  Flags/width:
- `width` min chars. `-` left-align.
- `%1$s` position arg.
- `%*s` width from arg.
