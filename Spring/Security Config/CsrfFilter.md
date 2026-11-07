#spring

```java
.csrf(AbstractHttpConfigurer::disable)
```
Configures ==`CsrfFilter`==; here disables it (= CSRF protection off) ⇒ no CSRF token check on state-changing requests.

>Rmk: **Cross-Site Request Forgery** exploits the browser's <u>auto-attached cookies</u> to send legit requests to other sites w/ <u>session-based authentication</u> => [[server]] embeds a token in a header in form/page, protected by the <u>same-origin policy</u>.
>No pbs w/ stateless REST API (like jwt auth) since browsers can't auto-attach a header to cross-site requests

Related:  [[SessionManagementFilter]] (STATELESS ⇒ no session cookie ⇒ no CSRF risk), [[HttpSecurity]]