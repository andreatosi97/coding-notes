#spring

1. @SpringBootApplication $\approx$ [[@SpringBootConfiguration]] + [[@EnableAutoConfiguration]] + [[@ComponentScan]]
2. Can run the class to start the application, since its `main` method calls `SpringApplication.run(ApplicationName.class, args)` that:
	- creates & returns `ConfigurableApplicationContext`
	- runs auto-config
	- starts embedded server (could need Mvn reload)
	- wires all Beans