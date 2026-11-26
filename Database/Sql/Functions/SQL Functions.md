#db #sql

Built-in code block that processes an input and returns an output.
Categories:

- Single-Row function: input one value and output one value (Ex: `LOWER('Maria')`)
- Multi-Row function: input multiple values (from multiple rows) and output one value (Ex: `SUM(...)`)
  > Rmk: Obv can nest function, Ex: `LEN( LOWER( LEFT('Maria', 2) ) )`

Single-row:

1. [[String Functions]]
2. [[Numeric Functions]]
3. [[Date & Time Functions]]
4. [[Null Handling Functions]]

Multiple-row:

1. [[GROUP BY|Aggregate Functions]]
2. [[Window Functions]]
