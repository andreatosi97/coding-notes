#spring 

= obj managed by Spring framework which org their deps: program run → first Spring Container is started → it creates Beans instances then inject deps → Beans destroyed when Container close.
1. [[#How to config]]
2. [[#Bean Naming and Qualifier]]
3. [[#Beans/Deps injection]]
4. [[#Bean scoping]]
## How to config

<u>1. For third party classes</u> (can't be annotated): `@Configuration` decls a non-final public class as "full" config class (= where to write Bean def) & `@Bean` decls Bean config inside a config class through a non-final non-private meth where deps can be given as params.
Ex:
```java
@Configuration
public class AppConfig {
	@Bean
	public AccountRepository accountRepository() {
		return new AccountRepository(dataSource() ⤵ );
	}

	@Bean
	public DataSource dataSource() ⤴ {
		return ...;
	}
}
```

<u>2. For own classes</u>: ∃ Spring stereotypes (= role label/category of classes) to tell it has to manage them (app scan for components → register & instantiate them as Beans), ∃ also sub-type as refinement:
- `@Component`: general, = should be managed by core container
- `@Repository`, `@Service`, `@Controller`, `@RestController`, ... as meta-annotation for `@Component`
- own stereotype annotation can be def
## Bean Naming and Qualifier

- Naming: 1. meth name, 2. `@Bean("beanName")`, 3. component class w/ first lowercase, 4. `@Component("beanName")`
  Obtained programmatically by: `ctx.getBean("beanName")` or `ctx.getBean(.class)`
- Qualifier: specify it at inj if ∃ != Bean config for same class, def by
```java
@Bean
@Qualifier("qualifierName")
```
> Rmk: Can be avoided using `@Primary` or names

## Beans/Deps injection

1. <u>Constructor inj</u>: `@Autowired` on constructor (not needed if Bean w/ only one constructor) => construction params automatically receive (/inject) deps during Bean construction
2. <u>Field inj</u> (<constructor): `@Autowired` on field, field definition to receive deps injected w/ reflection access (direct inj into field decl)
3. <u>Configuration meth inj</u>: `@Autowired` on meth, receive deps through meth params
4. ↳ <u>Setter inj</u>: specialized config meth w/ one param
>Rmk:
>	- 3. and 4. are auto-called on Bean creation
>	- Recommendation: constructor for mandatory dep, meth for optional

## Bean scoping

1. **Singleton** (default): one instance per app context, shared instance will be accessed by other components ⇒ component must be thread safe (ok if $\not\exists$ state or state is shared by users)
2. **Prototype**: new instance each time a Bean is requested from container
3. **Request**: new for each HTTP req
4. **Session**: new for each HTTP session
5. **Application**: bean valid for the lifecycle of Servlet context = scoped at app lvl
6. **Websocket**: bean valid for the lifecycle of a websocket = scoped at websocket lvl

Set by `@Scope("scopeName")`, `@SessionScope`, `@RequestScope`, ...