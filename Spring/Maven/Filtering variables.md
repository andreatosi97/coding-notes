#spring #mvn 

1. `${env.var.dot.notation}` → for shell's env var (ex: `env.PATH`)
2. `${project.pomElement.dot.notation}` → for pom fields that are single value elems
3. `${settings.elem.dot.notation}` → for `settings.xml` (machine-lvl Mvn props)
4. `${java.prop.dot.notation}` → for props got by `java.lang.System.getProperties()`
5. Pre-defined vars (`project.basedir`, `project.baseUri`, `maven.build.timestamp`)
6. `${property.dot.notation}` → for props set in pom (proj-lvl props) / settings
7. `${property.dot.notation}` → also from file:
   ```xml
   <filters>
       <filter>src/main/filters/filter.properties</filter>
   </filters>
   ```
8. Can add from CLI w/ `-Dprop.dot.notation=value`

> Rmk: Are processed after inheritance => parent can use a var and take it from child's def