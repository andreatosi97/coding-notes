#tool #db 

Software which is ==both a [[Server]] and a relational [[DBMS]]==
- **RDBMS** = what it _does_: manage relational data (store tables, run SQL, transactions).
- **Server** = how it _runs_: background process, listen on port, answer client requests.

Its [[JDBC]] Driver: `org.postgresql.Driver` from `org.postgresql:postgresql` jar (runtime scope).
Its JDBC URL: `jdbc:postgresql://host:port/dbname`

Access Control: everything is a [[Postgres Access Control|role]].

## psql

PostgreSQL command-line client: connect to Postgres DB, run SQL and see results in terminal.
Syntax: `psql -U user -d db` to connect, w/ `-f queries.sql` to exec query directly.
`
Useful commands inside psql:
- `\l` list databases
- `\c dbname` switch database
- `\dt` list tables
- `\d tablename` show table structure
- `\q` quit