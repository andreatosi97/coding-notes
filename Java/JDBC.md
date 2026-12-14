#java #db 

Java Database Connectivity: low-level standard Java APIs to talk to any relational DB (contained in JDK ==module `java.sql`==). Contains [[DataSource]] interface.
**JDBC driver**: DB-specific implementation of JDBC interfaces (Ex: [[PostgreSQL]]). 
**JDBC URL format**: `jdbc:db-type://host:port/dbname`.

>Rmk: Everything above ([[JPA]] -> [[JPA#Hibernate|HIbernate]]) use JDBC underneath.

### Use example

Core types: `Connection`, `PreparedStatement`, `ResultSet`, `DataSource`. Which are used also with raw SQL strings, manual:
```java
Connection c = dataSource.getConnection();
PreparedStatement ps = c.prepareStatement("SELECT * FROM table WHERE id = ?");
ps.setLong(1, 1L);

ResultSet rs = ps.executeQuery();

while (rs.next()) { rs.getString("column"); }
```