#spring #mvn

- Built-in lifecycles: `default`, `clean`, `site`
- Each is defined by **phases** (abstract steps): `mvn [lifecycle1 phase] [lifecycle2 phase] ...`  executes every phase up to the chosen ones
- Maven knows how to parse the config (`pom.xml`) & manage deps; **not** how to compile source, run tests, package jar, ... => delegates the phase-"how" to bound **[[Mvn plugin|plugin]] goals**

## Assign tasks = goals

1. **Packaging types** (can be added through extensions) have a standard set of goal bindings (Maven pre-binds core goals/plugins automatically, ex: `org.apache.maven.plugins:maven-compiler-plugin`)
2. **Plugin pom.xml config**: specify its goals we want + can have ==1== the plugin's default phase-bindings or ==2== bindings specified (rebind default). `<executions>` => more config & ids

> Rmk: A phase can have 0, 1 or more goals ⇒ execution order:
> 	1. packaging type ones
> 	2. pom declarations
> 	3. parent before child
> 	4. `<phase>phaseName[position]</phase>`

Ex:
```xml
<plugin>
    <groupId>[group id]</groupId>
    <artifactId>[artifact id]</artifactId>
    <executions>
        <execution>
            <id>[id]</id>
            <phase>[phase name][position]</phase>
            <goals>
                <goal>[goal 1]</goal>
                <goal>[goal 2]</goal>
            </goals>
        </execution>
        ...
        <execution/>
    </executions>
</plugin>
```