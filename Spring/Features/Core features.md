#spring

- <u>IoC Container</u> = Inversion of Control Container: obj doesn't create & config its deps, Container does & inject them (inversion: your code to framework).
  In SB: Spring container = `ApplicationContext` manage [[Beans]] lifecycle (creation, config, wiring/injection, provide on req `context.getBean(.class)`, destruction, manage scope)
- <u>AOP</u> = Aspect Oriented Programming: aim to provide > modularity to cross-cutting functs (auth, log, security, error handling, transaction, ...) + separate cross functs from business logic + < duplication
- Supports a lot of <u>DAF</u> = Data Access Framework
- <u>Spring MVC Framework</u>: allows devs to create custom MVC impl, core component is `DispatcherServlet` = class handling user reqs & forward them to correct controller = single entry pt routing reqs: Dispatcher (autoconfig in Embedded Tomcat) → Handler Mapping → Handler Adapter (map endpt to meth) → Controller → `ViewResolver`/`MessageConverter` → Response
- <u>Embedded Tomcat</u>: its `tomcat-embed-core.jar` ⊇ `spring-boot-starter-tomcat` pulled in by `spring-boot-starter-web` ⇒ seen on classpath by autoconfig ⇒ "import" the Bean starting the server (when not used, exclude transitive dep & set another server Ex: Jetty) & register Dispatcher Servlet into it. Is the Servlet container ⊇ Servlet context (wired to app context). It open socket on 8080, spawn thread pool, wait for HTTP req, ...

Prev: OS → starts Tomcat JVM process ⊇ `app.war` (Tomcat load app)
Now: `java -jar app.jar` ⇒ OS → starts app JVM process ⊇ running src code, Spring & libs (JVM opts apply to all) ⇒ Tomcat is just classes in a jar (app load Tomcat) like any other lib.