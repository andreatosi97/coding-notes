#spring

Trigger reading of `AutoConfiguration.imports` file in `.m2/.../spring-boot-autoconfigure` jar for `@Configuration` classes, each one guarded by conditional annotation => scan classpath to select only the needed auto-configured Beans.

> **Idea**: Deps could have no Beans (Spring related) => Spring auto-config default ones giving `@Configuration` classes.

Related: [[@SpringBootConfiguration]], [[@ComponentScan]]
