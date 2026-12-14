#java #db

Java interface that provides and manages connections to your database ($\in$ the not renamed ==`javax.sql` package in `java.sql`module==, so it's part of [[JDBC]]). 
Opening DB connection is slow (network, auth, handshake) => don't open new one per query, ==use pool==.

>Rmk: `spring.datasource.*` properties to configure DataSource.

### HikariCP

JDBC connection pool library for Java that implement `DataSource`.
Keep N open connections ready (default max 10). Borrow → use → return to pool.

>Rmk: Spring Boot default pool. Come with starter, auto-used.