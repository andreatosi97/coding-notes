#spring 

Props can be read at runtime from files.

- Read by: ==1) On field==: `@Value("{dot.not.prop}")` or `@Value("#beanNam.field")` (resolve dynamic expression accessing other beans), ==2) On class:== `@ConfigurationProperties("dot.not.prefix")` to map dot notation props to camel field
- From: 1) `application.yml` auto-scanned, 2) `application-{profile}.yml` auto-scanned when that profile is active, 3) `file-name.yml` scanned w/
  ```java
	 @PropertySources({
		 @PropertySource("classpath:filePath"),
		 ...
	 })
  ```
  on class (only `@PropertySource` if one source)