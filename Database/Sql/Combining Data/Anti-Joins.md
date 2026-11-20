2#db #sql

[[JOINs]] can be used for data enrichment but also for checking existence/filtering, the main examples are Anti-Joins:

- `LEFT ANTI JOIN`: Returns all A rows w/o match in B - A \ (A ∩ B)
  Idea: Use `LEFT JOIN` + `WHERE` checking non-existence ([[Null Handling Functions#Check `NULL` (Boolean)|`IS NULL`]]) in B
  Syntax: `SELECT ... FROM A LEFT JOIN B ON A.key = B.key WHERE B.key IS NULL`
- `RIGHT ANTI JOIN`: Opposite of `LEFT ANTI` = Returns all B rows w/o match in A - B \ (A ∩ B)
  Idea & Syntax: As `LEFT ANTI` but using `RIGHT`
  **Rmk**: = `B "LEFT ANTI JOIN" A`
- `FULL ANTI JOIN`: Returns unmatching from both only - (A ∪ B) \ (A ∩ B)
  Idea: Use `FULL JOIN` + `WHERE` checking non-existence in either of the two
  Syntax: `SELECT ... FROM A FULL JOIN B ON A.key = B.key WHERE A.key IS NULL OR B.key IS NULL`
  **Rmk**: Order doesn't change result
