#spring 

```java
.sessionManagement(sess -> 
    sess.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
```
Configures ==`SessionManagementFilter`== and related session-creation behaviour.

Options:

| Policy        | behaviour                                             |
| ------------- | ----------------------------------------------------- |
| `ALWAYS`      | always create a session                               |
| `IF_REQUIRED` | **default**; created when needed (ex: for form login) |
| `NEVER`       | don't create, but use $\exists$ one                   |
| `STATELESS`   | never create, never use                               |

>Rmk: Stateless =>
>1. Nothing remembered server-side ⇒ every request must prove identity (JWT, API key, ...)
>2. No session cookie ⇒ **no CSRF risk** ⇒ [[CsrfFilter]] can be disabled
>3. Scales better

Related: [[HttpSecurity]]
