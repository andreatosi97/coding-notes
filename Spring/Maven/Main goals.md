#spring #mvn

- **`compile`** → compile `/src/main/java`: .class in `/target/classes`
- **`test`** → compile & run tests
- **`package`** → create `.jar`/`.war` in `./target` (`<packaging>pom</packaging>` = no artifact, just manage modules)
- **`install`** → install artifact in local repo: jar in `~/.m2`
- **`site`** → create a site with description, deps, plugins, ...
- **`process-resources`** → resources are copied & filtered (= vars substitution, supplied at build time). To activate filtering on a resource:
  ```
  <resources>
	  <resource>
		  <directory>[rel path]</directory>
		  <filtering>true</filtering>
  ```
  and inside it these [[Filtering variables|placeholders]]