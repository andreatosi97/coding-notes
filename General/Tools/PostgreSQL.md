#tool #db 

Software which is ==both a [[Server]] and a relational [[DBMS]]==
- **RDBMS** = what it _does_: manage relational data (store tables, run SQL, transactions).
- **Server** = how it _runs_: background process, listen on port, answer client requests.

Its [[JDBC]] Driver: `org.postgresql.Driver` from `org.postgresql:postgresql` jar (runtime scope).
Its JDBC URL: `jdbc:postgresql://host:port/dbname`