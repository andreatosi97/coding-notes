#spring 

Used w/ `@Configuration` on the `SecurityConfig` class.

When `spring-boot-starter-security` is on the classpath, `@EnableAutoConfiguration` gives an auto-configured default security setup and default chain => the annotation tells Spring Boot to disable them and use our own security config if we define a [[SecurityFilterChain]] bean.
## In practice

It imports Spring Security classes via `@Import({...})`, like:
1. `WebSecurityConfiguration` → instantiates `FilterChainProxy`
2. `HttpSecurityConfiguration` → exposes the [[HttpSecurity]] bean
3. `AuthenticationConfiguration` → exports global authentication utilities like `AuthenticationManager`
## Default

Standard case: `UsernamePasswordAuthenticationFilter.doFilter`
1. `attemptAuthentication`:
	- Calls the functional interface `AuthenticationManager` 
	  (= `Authentication authenticate(Authentication auth)`)
	- Its implementation `ProviderManager` cycles through the `AuthenticationProvider` interfaces
	  ```java
	  AuthenticationProvider {
	      boolean supports(Class);                      // against the Authentication class
	      Authentication authenticate(Authentication);  // called on the first one that returns true
	  }
	  ```
	- `.authenticate` retrieves user and checks password by calling the functional interface `UserDetailsService` customizable in `SecurityConfig`
	  (= `UserDetails loadUserByUsername(String username)`)
2. `successfulAuthentication`: sets the `Authentication` in the `SecurityContext` → later read by [[AuthorizationFilter]].

>Rmk: Default pairings:
>- `UsernamePasswordAuthenticationToken` → `DaoAuthenticationProvider` (Auth → Provider)
>- `DaoAuthenticationProvider` → `InMemoryUserDetailsManager` (Provider → user Service)


