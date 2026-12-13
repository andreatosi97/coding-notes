# Index

Catalog of all wiki pages. Organized by folder → tag.

---

## General/Defs ( #def #web)

- [[General/Defs/API]] — Application Programming Interface: standardized shared boundary for program communication
- [[General/Defs/Body]] — Data following Header in transmissions (user data)
- [[General/Defs/Browser]] — App for finding, accessing, displaying internet content
- [[General/Defs/Client]] — Program that send requests.
- [[General/Defs/DBMS]] — Database Management System: create, store, organize, query, protect data; sits between apps/users and raw data files
- [[General/Defs/DNS]] — Domain Name System: servers mapping FQDN → IP with caching
- [[General/Defs/DHCP]] — Dynamic Host Configuration Protocol: assigns IP on boot/expiry, provides DNS & gateway
- [[General/Defs/Header]] — Supplemental data at start of stored/transmitted block
- [[General/Defs/HTTP]] — Hypertext Transfer Protocol: request-response for browser↔server communication
- [[General/Defs/HTTP Methods]] — GET/POST/PUT/PATCH/DELETE/OPTIONS/HEAD meanings
- [[General/Defs/IP]] — Internet Protocol: uses routers & IP addresses, header carries source/dest IP + fragments
- [[General/Defs/IP address]] — Unique network identifier (IPv4 `#.#.#.#`), with port `#.#.#.#:#`
- [[General/Defs/Java Specification]] — Formal document define rules for feature/API; say what must exist and how behave; no code implementation
- [[General/Defs/Mvn plugin]] — Maven plugin: adds goals/tasks to build lifecycle
- [[General/Defs/Mvn goal]] — Maven goal: single executable task within a plugin (e.g., `compile`, `test`, `package`)
- [[General/Defs/Port]] — Numeric service identifier (80=HTTP, 443=HTTPS, 53=DNS, 25=mail)
- [[General/Defs/REST]] — Representational State Transfer: 6 constraints (client-server, stateless, cacheable, uniform interface, layered, code on demand)
- [[General/Defs/Router]] — Server routing traffic via software
- [[General/Defs/Server]] — Computer providing info/services to clients on network
- [[General/Defs/TCP]] — Transmission Control Protocol: guarantees delivery order & correct program via Port
- [[General/Defs/URL]] — Uniform Resource Locator: protocol, host, domain, TLD, path breakdown
- [[General/Defs/Classpath]] — Java classpath: paths where JVM finds classes/resources at runtime

---

## General/General theory ( #theory #prog-lang)

- [[General/General theory/Compiler & Intepreter]] — Interpreter (slower, needs translator) vs Compiler (faster, produces .exe, architecture-specific); C compile pipeline: Editor → Pre-processor → Compiler → Assembler → Linker
- [[General/General theory/Machine Code Exec]] — FDE cycle: FETCH (PC→IR, PC+=instr size) → DECODE (IR→activate ALU/CU registers) → EXECUTE (control signals to functional units); max 2 args per op; ops on registers → need load/store
- [[General/General theory/Nr representation]] — ℕ₀: n bits = 0 to 2ⁿ-1; ℤ: sign-magnitude or two's complement (computers use two's complement: -2ⁿ⁻¹ to 2ⁿ⁻¹-1); ℝ: IEEE 754 float (1 sign, 8 exp, 23 mantissa = (-1)ˢ·1.M·2ᴱ⁻¹²⁷) not uniformly distributed, dense near 0
- [[General/General theory/Terminal]] — (empty)

---

## General/Tools ( #tool)

- [[General/Tools/VSC]] — Shortcuts (cursor, view, lines, search, refactor, navigation, run, terminal), settings (format on save, linked editing, terminal cwd), extensions (GitLens, Live Server, SonarQube, Bookmarks, Find It Faster)
- [[General/Tools/Intellij]] — Shortcuts, settings (Maven home/JRE), extensions (SonarQube, VSCode Keymap, Copilot)
- [[General/Tools/Claude Chat & Code]] — Chat: projects, artifacts, skills, MCP; Code: modes (standard/accept edits/plan), commands (/model, /context, /compact, /clear, /init, /mcp, /plugin, /skills, /tasks, /agents), token efficiency tips, review options
- [[General/Tools/Git & Github]] — Auth (HTTPS OAuth/SSH ed25519), cmds (init/add/commit/log/checkout/config/remote/clone/fetch/push/pull), aliases
- [[General/Tools/Copilot]] — Chat/agent types (local/cli/cloud/Claude), model selection (OpenRouter), .github/ (hooks, prompts, instructions, workflows, agents, skills), commands (/explain, /fix, /tests, /doc, /model, /compact, /clear, /init, /plugins, /skills, /agents), context vars (#file, #codebase), participants (@...)
- [[General/Tools/PostgreSQL]] — Software both a [[Server]] and a relational [[DBMS]]; RDBMS = manage relational data; Server = background process, listen on port; JDBC driver org.postgresql.Driver; URL jdbc:postgresql://host:port/dbname

---

## Java ( #java #db)

- [[Java/JDBC]] — Java Database Connectivity: low-level standard Java APIs in JDK module `java.sql`; contains DataSource class; DB-specific driver impl; URL format jdbc:db-type://host:port/dbname; core types Connection, PreparedStatement, ResultSet, DataSource
- [[Java/DataSource]] — Java object provides/manages DB connections (javax.sql package in java.sql module); pooling via HikariCP (default max 10, borrow→use→return); Spring Boot default pool, auto-used; configured via spring.datasource.\*
- [[Java/JPA]] — Jakarta Persistence API: Java Specification for ORM (objects ↔ tables); package jakarta.persistence; key annotations @Entity, @Id, @GeneratedValue; no-arg constructor + getters/setters; removes manual connection/SQL/ResultSet mapping; uses Hibernate impl; Spring Data JPA removes DAO boilerplate

---

## Spring/Init ( #spring)

- [[Spring/Init/Basic Structure]] — Project coords (group, artifact, name, package), packaging (jar/war), default files, package by layer vs feature
- [[Spring/Init/@ComponentScan]] — Triggers scan of current package & sub-packages for @Component, @Service, @Repository, @Controller to register as Beans
- [[Spring/Init/@EnableAutoConfiguration]] — Reads AutoConfiguration.imports from spring-boot-autoconfigure jar, conditional @Configuration classes scan classpath for needed Beans
- [[Spring/Init/@SpringBootConfiguration]] — Marks main config source, extends @Configuration, 1 per app
- [[Spring/Init/MyAppApplication.java.md]] — @SpringBootApplication ≈ @SpringBootConfiguration + @EnableAutoConfiguration + @ComponentScan; main calls SpringApplication.run → creates ConfigurableApplicationContext, runs auto-config, starts embedded server, wires Beans

---

## Spring/Springboot Features ( #spring)

- [[Spring/Springboot Features/Beans]] — Bean = obj managed by Spring; config via @Configuration+@Bean (3rd party) or stereotypes @Component/@Service/@Repository/@Controller; injection: constructor/field/setter; scopes: singleton/prototype/request/session/application/websocket
- [[Spring/Springboot Features/Core features]] — IoC Container (ApplicationContext manages Bean lifecycle), AOP (cross-cutting concerns), DAF support, Spring MVC (DispatcherServlet → HandlerMapping → HandlerAdapter → Controller → ViewResolver/MessageConverter), Embedded Tomcat (tomcat-embed-core via spring-boot-starter-web)
- [[Spring/Springboot Features/Env Bean & Profiles]] — Environment abstraction: profiles (dev/prod), property resolution from config/CLI/env; profile activation: programmatic, config, CLI, env var; auto-loads application-{profile}.yml
- [[Spring/Springboot Features/Props Management]] — Read at runtime: @Value on field/class, @ConfigurationProperties for prefix mapping; sources: application.yml, application-{profile}.yml, @PropertySource

---

## Spring ( #spring)

- [[Spring/Spring Data JPA]] — Spring layer on JPA/Hibernate; write Repository interface only, Spring generate impl at runtime (proxy); free methods findAll/findById/save/deleteById/count; custom queries via @Query or method name; dependency spring-boot-starter-data-jpa + org.postgresql:postgresql; flow: Service → Repository → Hibernate → JDBC → DataSource/HikariCP → PostgreSQL; auto-config: DataSourceAutoConfiguration → HibernateJpaAutoConfiguration → JpaRepositoriesAutoConfiguration; ddl-auto modes (none/validate/update/create/create-drop); show-sql=true
- [[Spring/Spring REST]] — (empty)
- [[Spring/Swagger Config]] — OpenAPI config: @Configuration + @Bean @Primary OpenAPI customOpenAPI() with Info, SecurityScheme (JWT bearer), global SecurityRequirement, Components with securitySchemes

---

## Spring/Security Config ( #spring)

- [[Spring/Security Config/@EnableWebSecurity]] — Disables auto-configured security, enables custom SecurityFilterChain beans; imports WebSecurityConfiguration (FilterChainProxy), HttpSecurityConfiguration (HttpSecurity bean), AuthenticationConfiguration (AuthenticationManager)
- [[Spring/Security Config/HttpSecurity]] — Builder DSL for SecurityFilterChain; each method configures/modifies/filters; order of methods ≠ filter order
- [[Spring/Security Config/SecurityFilterChain]] — Ordered list of Filters + RequestMatcher; FilterChainProxy selects first matching chain; flow: request → FilterChainProxy → chain selection → filters → Controller
- [[Spring/Security Config/AuthorizationFilter]] — Last filter; checks Authentication from SecurityContext against AuthorizationManager for path; deny → AccessDeniedException or AuthenticationEntryPoint
- [[Spring/Security Config/CsrfFilter]] — CSRF protection via token in header; disable for stateless REST APIs (no session cookie = no CSRF risk)
- [[Spring/Security Config/SessionManagementFilter]] — sessionCreationPolicy: ALWAYS/IF_REQUIRED(default)/NEVER/STATELESS; STATELESS = no session, scales better, no CSRF risk

---

## Spring/Maven ( #spring #maven)

- [[Spring/Maven/Pom.xml]] — Project Object Model: coordinates, parent, dependencies, dependencyManagement, build (plugins, pluginManagement, filters, extensions), profiles
- [[Spring/Maven/Mvn Dependencies]] — Transitive deps (mediation: nearest wins; management: version defaults), scopes (compile/provided/runtime/test/system/import), BOM import pattern
- [[Spring/Maven/Build lifecycle]] — Built-in: default/clean/site; phases delegate to plugin goals; packaging types pre-bind goals; execution order: packaging → pom → parent → child → position
- [[Spring/Maven/Main goals]] — compile/test/package/install/site/process-resources (filtering via `<filtering>true</filtering>`)
- [[Spring/Maven/Filtering variables]] — 8 var sources: env, project, settings, java sys props, pre-defined, pom props, filter files, CLI `-D`
- [[Spring/Maven/Classloader Hierarchy]] — Plexus Classworlds hierarchy; Thread context classloader set to Plugin during Mojo exec, Project outside

---

## Database/Security ( #db #postgres #sql #theory)

- [[Database/Security/DB Access Control]] — Postgres roles: user = role w/ LOGIN, group = role w/o LOGIN; isolated DB creation (CREATE USER + CREATE DATABASE OWNER + REVOKE CONNECT FROM PUBLIC)
- [[Database/Security/Postgres Access Control]] — General DB privilege/role/user/group concepts; cross-DB comparison table (Postgres, MySQL, Oracle, SQL Server); NoSQL note

---

## Tags Index

#def #web #theory #prog-lang #tool #spring #maven #java #db
