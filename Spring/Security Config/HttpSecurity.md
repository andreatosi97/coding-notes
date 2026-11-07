#spring

Builder object configured through DSL lambdas to produce a [[SecurityFilterChain]].

```java
@Bean
public SecurityFilterChain apiFilterChain(HttpSecurity http) {
    http.methName1(...).methName2(...) ...
    return http.build();
}
```

Each `http.methName(...)` configures / modifies / adds / removes a filter of the chain (the order of the meths doesn't change filter order)
## Examples

- `.csrf(...)` → [[CsrfFilter]]
- `.authorizeHttpRequests(...)` → [[AuthorizationFilter]]
- `.sessionManagement(...)` → [[SessionManagementFilter]]
- `.addFilterBefore(Filter, Filter.class)` / `.addFilterAfter(...)` / `.addFilterAt(...)` manually insert a **custom `Filter`** in the chain.

Related: [[@EnableWebSecurity]]
