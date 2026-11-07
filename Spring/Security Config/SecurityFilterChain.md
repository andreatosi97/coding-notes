#spring

Built by [[HttpSecurity]], is an interface with:
1. `getFilters()` returning an **ordered list of security `Filter`**
2. a `RequestMatcher` (functional interface `boolean matches(HttpServletRequest req)`) deciding which requests the chain applies to (if not configured → to all requests) => possible != rules per path
```java
@Bean @Order(1)
public SecurityFilterChain apiFilterChain(HttpSecurity http) {
    http.securityMatcher("/api/**");   // configures chain's RequestMatcher
    ...
```
## Flow

1. Incoming HTTP request
2. Servlet container passes it to `FilterChainProxy` (registered as the real servlet filter)
3. Chain selection: `FilterChainProxy` checks each chain's `.matches` **in order**
4. Runs the filters of the **first match**
5. Reaches the Controller
