#def #db 

Database Management System: software that create, store, organize, protect and query (= manage request) data in database. Sit between apps/users and raw data files.

There is a core part (ANSI/ISO standard), but each [[DBMS]] has its own SQL language (because of own parser) sharing a big common subset by convention (no DBMS implement whole standard: each implement subset + own extensions + own quirks)
>Rmk: Query path: text → DBMS parser → parse tree → planner/optimizer → execute. Parser accept only known syntax
