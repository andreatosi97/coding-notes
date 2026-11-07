#spring

```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers("path1/**", "/path2", ...).permitAll()
    .requestMatchers("/endpt3").hasRole("ROLE_NAME")
    .anyRequest().authenticated()
)
```
Configures ==`AuthorizationFilter`== (last filter in the chain) w/ ordered list of path<->access rule.
## How it works

1. `AuthorizationFilter` gets the `Authentication` from the **`SecurityContext`** (unrelated to `ApplicationContext`), set by a <u>previous authentication filter</u>
2. Then checks it against the **`AuthorizationManager<T>`** (generic functional interface checking `Authentication` on a resource ⇒ defines the access rule) registered (by `RequestMatcher` set through `.requestMatcher`) for that request path

>Rmk: Deny -> `AccessDeniedException` or (w/ some config) `AuthenticationEntryPoint` (handles an unauthenticated user hitting a protected resource: 401, 403, redirect, ...)

Related: [[HttpSecurity]]
