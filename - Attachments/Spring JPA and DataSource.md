Spring Data JPA + DataSource: setup summary

1. Big picture
   Your code (Service)
   → ExpenseRepository (Spring Data JPA)
   → Hibernate (JPA implementation / ORM)
   → JDBC (Java API for DB talk)
   → DataSource / HikariCP (connection pool)
   → JDBC driver (postgresql jar)
   → PostgreSQL server

Each layer sit on layer below. You only touch top. Bottom do real work.

2. Each layer

PostgreSQL: DB server. Separate process, listen port 5432. Store tables, run SQL.

JDBC (Java Database Connectivity)

Low-level standard Java API (in JDK, java.sql) to talk to any relational DB.
Core types: Connection, PreparedStatement, ResultSet.
Work with raw SQL strings, manual:
java
Connection c = dataSource.getConnection();
PreparedStatement ps = c.prepareStatement("SELECT \* FROM expense WHERE id = ?");
ps.setLong(1, 1L);
ResultSet rs = ps.executeQuery();
while (rs.next()) { rs.getString("description"); }
JDBC driver = DB-specific implementation of JDBC interfaces. For Postgres: org.postgresql:postgresql jar. No driver → Java can’t speak to DB.
JDBC URL format: jdbc:postgresql://host:port/dbname.
Everything above (Hibernate, JPA) use JDBC underneath. Nothing skip it.

DataSource

Java object (javax.sql.DataSource) that hand out JDBC Connections.
Opening DB connection is slow (network, auth, handshake) → don’t open new one per query → use pool.

HikariCP

Connection pool = DataSource implementation. Keep N open connections ready (default max 10). Borrow → use → return to pool.
Spring Boot default pool. Come with starter, auto-used.

JPA (Jakarta Persistence API)

Specification = written standard: set of interfaces + annotations + rules, no working code. Says what must exist (@Entity, @Id, EntityManager) and how it behave. Anyone can implement it. Like JDBC: standard interfaces, many implementations.
Define object ↔ table mapping (ORM = Object-Relational Mapping).
Package: jakarta.persistence (older: javax.persistence).

Hibernate

Most popular JPA implementation (the real code). ORM engine.
Read your @Entity classes → generate SQL → run through JDBC → convert ResultSet rows back into Java objects.
Also handle: dialect per DB, caching, lazy loading, dirty checking (change field on managed entity → auto UPDATE at commit).

Spring Data JPA

Spring layer on top of JPA/Hibernate. Remove boilerplate.
You write interface only, Spring generate implementation at runtime (proxy):
java
public interface ExpenseRepository extends JpaRepository<Expense, Long> {}
Free methods: findAll(), findById(), save(), deleteById(), count().
Custom queries by method name: findByDescription(String d) → Spring derive SQL from name. 3. Entity mapping
java
@Entity
public class Expense {
@Id
@GeneratedValue
private Long id;
private String description;
private Double amount;
// getters/setters + no-arg constructor needed
}
@Entity = class maps to table (expense default name).
@Id = primary key. @GeneratedValue = DB/Hibernate generate value.
Fields → columns. Class need no-arg constructor (Hibernate instantiate by reflection) + getters/setters.
Money: prefer BigDecimal over Double (floating point rounding errors). 4. Setup in Spring Boot

Dependencies (pom.xml):

spring-boot-starter-data-jpa → pull Spring Data JPA, Hibernate, HikariCP, spring-jdbc, JPA API.
org.postgresql:postgresql (runtime scope) → JDBC driver.

application.properties:

properties
spring.datasource.url=jdbc:postgresql://localhost:5432/expense_tracker
spring.datasource.username=postgres
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
datasource.\* → how HikariCP connect to DB.
ddl-auto → what Hibernate do with schema at startup:
none = nothing
validate = check entities match tables, fail if not
update = add missing tables/columns (dev only, never delete)
create = drop + recreate at startup
create-drop = create at startup, drop at shutdown
Production: none or validate + migration tool (Flyway/Liquibase).
show-sql=true → print generated SQL in console. 5. Why app fail without datasource config (autoconfig)

JPA starter on classpath → @EnableAutoConfiguration activate:

DataSourceAutoConfiguration → try build HikariCP DataSource. Need URL.
HibernateJpaAutoConfiguration → build EntityManagerFactory (Hibernate core object). Need DataSource bean.
JpaRepositoriesAutoConfiguration → scan repository interfaces, create proxies.

No spring.datasource.url and no embedded DB on classpath → step 1 can’t build DataSource → step 2 fail → app crash at startup:
Failed to configure a DataSource: 'url' attribute is not specified and no embedded datasource could be configured.

If H2/HSQL/Derby on classpath and no URL → Boot auto-create in-memory DB instead. That’s why tutorials with H2 “just work”.

6. Flow of one call: repository.save(expense)
   Service call repository.save(expense).
   Spring Data proxy → hand to Hibernate (EntityManager).
   Hibernate build INSERT INTO expense (...) VALUES (?, ?).
   Hibernate ask DataSource (Hikari) for connection → borrow from pool.
   Run statement via JDBC PreparedStatement + Postgres driver → PostgreSQL.
   Connection returned to pool. Result mapped back to Java object.
7. Recap table
   Piece Role
   PostgreSQL DB server
   JDBC Standard Java API to talk to DB (raw SQL)
   JDBC driver DB-specific JDBC implementation (postgresql jar)
   DataSource Object that provides connections
   HikariCP Connection pool, default DataSource impl in Boot
   JPA Specification: object ↔ table mapping rules
   Hibernate JPA implementation: generate SQL, map results
   Spring Data JPA Repository interfaces, no boilerplate, sit on Hibernate
   Autoconfig Wire all above from dependencies + properties

Key idea: JPA = spec, Hibernate = code, JDBC = wire to DB, DataSource = connection supplier, Spring Data = convenience on top.
