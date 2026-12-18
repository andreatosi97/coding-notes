#spring #db 

Spring layer on top of JPA/Hibernate. Remove boilerplate (repeated code we write for every query) for DB access by generating repository code for us. 
Removes the need of DAO impl in favour of `Repository` interface, the `EntityManager` setup, ... which were still needed w/ plain [[JPA]]

==We write interface only, Spring generate implementation at runtime== (proxy). Ex:
```java
public interface ExampleRepository extends JpaRepository<Example, Long> {
	List<Example> findByFieldName(String value);
}
```

Free methods: `findAll()`, `findById()`, `save()`, `deleteById()`, `count()`.
Custom queries via `@Query` or by method name: `findByDescription(String d)` => Spring derive SQL from name.

>Rmk: Added through `spring-boot-starter-data-jpa` dependency (pull Spring Data JPA, JPA API, Hibernate, spring-jdbc, HikariCP)

## Spring Auto-configuration

Spring Boot JPA starter on classpath => `@EnableAutoConfiguration` activate:
1. **DataSourceAutoConfiguration** → build [[DataSource#HikariCP|HikariCP]] DataSource, need URL.
2. **HibernateJpaAutoConfiguration** → build `EntityManagerFactory` ([[JPA#Hibernate|Hibernate]] core object), need DataSource bean.
3. **JpaRepositoriesAutoConfiguration** → scan Repository interfaces then create proxies
Then needs:
```yml
spring:  
  datasource:  
    url: jdbc:postgresql://localhost:5432/example
    username: user
    password: password
    driver-class-name: org.postgresql.Driver
```

>Rmk: No `spring.datasource.url` and no [[In-Memory DB|embedded DB]] on classpath (like H2) => fails at first step. But if [[In-Memory DB#Ex H2|H2]]/HSQL/Derby on classpath and no URL => Boot auto-create in-memory DB instead. 

## Configuration

```yml
spring:
  jpa:
    show-sql: true  # Print generated SQL
    hibernate:
      ddl-auto: update  # Set what Hibernate do w/ schema at startup
```

>Rmk: `ddl-auto` options:
> - `none` = nothing (ok in prod)
> - `validate` = check entities match tables, fail if not (ok in prod)
> - `update` = add missing tables/columns (dev only, never delete)
> - `create` = drop + recreate at startup
> - `create-drop` = create at startup, drop at shutdown

## DB interaction flow

1. Service
2. Spring Data [[JPA]] generated Repository which uses [[JPA#Hibernate|Hibernate]] impl
3. Hibernate calls [[JDBC]] w/ its driver impl (like postgresql) and its interface [[DataSource]] w/ [[DataSource#HikariCP|HikariCP]] impl
4. PostgreSQL receive the query