#spring

<u>Environment</u> = env abstraction: 
- holds bean-def profiles (dev, prod, ...) to perform "logic" on: `Profiles.of("profile1Name","profile2Name",...)`, `Profiles.of("!profileName")`, ... are matcher that we can test by `env.acceptsProfile(matcher)`
- helps resolving props from external sources like config files, CLI args or sys props: `env.getProperty("dot.not.prop")`, `env.getProperty("dot.not.prop", .class, default)`

<u>Profile</u>: activated 
- programmatically: `ctx.getEnvironment().setActiveProfiles("profile1Name",...)` or `ctx.setDefaultProperties(Map w/ entry "spring.profiles.active")`
- by config: `spring.profiles.active=profileName1,...` (last override previous) in `application.yml`
- CLI args `--spring.profiles.active=profileName1,...`
- env var `SPRING_PROFILES_ACTIVE=profileName1,...`
>Rmk: when a profile is active, ==Spring autom. read `application-{profileName}.yml`== (override base one)

Beans ⊆ profile are set in 3 ways:
1. `@Component`/`Service`/...
   `@Profile("profileName")`
2. `@Configuration` 
   `@Profile("profileName")`
3. `@Bean` 
   `@Profile("profileName")`