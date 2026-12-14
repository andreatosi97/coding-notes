#java #db

Jakarta Persistence API: [[Java Specification]] (interfaces + annotations + rules) for ORM (Object-Relational Mapping), meaning java objects ↔ tables mapping (fields ↔ columns). It also manage connection and generate queries.

==1== We don't have to open connection from `DataSource`, write SQL, bind params, loop ResultSet, map columns to fields, close resources, handle `SQLException`: it's done by JPA impls. 
==2== But still needs DAO per entity, repeating CRUD meths for every entity (=> [[Spring Data JPA]] to remove DAO impl in favour of `Repository` interface, `EntityManager` setup, ...).

>Rmk:  DAO = Data Access Object: class that hold all DB code/meths for one entity = old Repository

Package: `jakarta.persistence` (older: `javax.persistence`).
Class needs no-arg constructor (Hibernate instantiate by reflection) + getters/setters

>Rmk: **Key annotations**
>	- `@Entity`: class maps to table (default name = class name lowercase)
>	- `@Id`: primary key
>	- `@GeneratedValue`: DB/Hibernate generate value

## Hibernate

Most popular JPA implementation (the real code). ORM engine.
Used by [[Spring Data JPA]] under the hood.

Read `@Entity` classes → ==generate SQL== (using `EntityManager`) → ==run through JDBC and get connection from `DataSource`== → convert `ResultSet` rows back into Java objects.
