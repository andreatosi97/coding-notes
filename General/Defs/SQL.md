#def #sql #db

Structured Query Language: Language to talk to relational DBs. Its declarative so it says what and DB engine decide how.

There is a core part (ANSI/ISO standard), but each [[DBMS]] has its own SQL language (because of own parser) sharing a big common subset by convention (no DBMS implement whole standard: each implement subset + own extensions + own quirks)
>Rmk: Query path: text → DBMS parser → parse tree → planner/optimizer → execute. Parser accept only known syntax
