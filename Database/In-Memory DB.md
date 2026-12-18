#db #theory #def

In-memory DB = tables & data live in RAM (ex: JVM heap), nothing on disk => when process stops data are gone.
Pro: fast, isolated, no external deps.

## Ex: H2

**H2** = [[SQL]] DB written in Java (so lives in JVM heap: data structure created on first connection & gone on JVM exit), ships as a jar. 

>Rmk: `DB_CLOSE_DELAY=-1` keeps DB alive when no connections are open, until JVM exits.

It's a [[DBMS]] but usually not started as [[Server]]: it's ==embedded = library in your app's process== (no port, no network) => is used by ==**in-process call**== (= normal Java method call inside same running program/process, not 2 processes as for DBMS).

>Rmk: Ex. `statement.executeQuery("...")`:
>- **Postgres**: driver encodes SQL to bytes → sends on socket to other process which exec
>- **H2**: `executeQuery` calls H2 driver's Java classes → they parse SQL, read tables from heap, ...

**Config**:
```yaml
spring:
  datasource:
    url: jdbc:h2:mem:testdb;MODE=PostgreSQL
  jpa:
    hibernate:
      ddl-auto: create-drop
```