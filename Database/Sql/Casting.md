#db #sql 

Change [[SQL Data Types]] from one to another

Syntax: `CAST(val AS new_type)`

Alternatives:
- **Postgres**: shortcut `val::new_type`
- **SQL Server**: `CONVERT(new_type, val [, style])`