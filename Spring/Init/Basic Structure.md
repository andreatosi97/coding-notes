#spring
## Proj coords

- **Group** ≈ project's org/domain (convention: reversed domain) = identifier of org/group
- **Artifact** = name of build output / primary artifact generated (ex: `demo-0.1.0.jar` = `artifact-version.jar`)
- **Name** = human-friendly name, usually ≡ artifact or camelCase → `@SpringBootApplication`: `NameApplication.java` $\supset$ `main` $\supset$ `SpringApplication.run`
- **Package name** = base Java package $\supset$ sub-packages/classes (default = group + artifact)

## Packaging

- `.jar` = embed Tomcat → run standalone (`java -jar`): no server needed
- `.war` = deploy to external server → need container

## Default files

.mvn/
└── wrapper/
    └── maven-wrapper.properties   --> Config file: holds Mvn version & wrapper download URL
src/
├── main/
│   ├── java/com/example/myapp/
│   │   └── [[MyAppApplication.java]]
│   └── resources/
│       └── application.properties   --> Runtime config/props (runtime => different from `pom.xml`
│                                                          `<props>` for build & `settings.xml` for Mvn)
└── test/
    └── java/com/example/myapp/
        └── MyAppApplicationTests.java
.gitignore
.gitattributes    ---> Tells Git how to handle files (Ex: `/mvnw text eol=lf`, 
				`text` → treat as text `eol=lf` → store & check out with `\n` line ends)
[[pom.xml]]    --------> Maven config
mvnw        ----┬---> Mvn wrapper script, run Mvn w/o local install: auto-download the Mvn to 
mvnw.cmd   --┘        `~/.m2/wrapper/dists` (Ex: can run `./mvnw spring-boot:run`)

## Package
### By layer
```
src/main/java/com/company/project/
├── controller/                        # REST controllers
├── service/                           # business logic, interfaces + impl
├── repository/                        # data access, Spring Data interfaces
├── model/ (or domain/, entity/)       # JPA entities
├── dto/                               # request/response objects
├── config/                            # @Configuration classes
├── exception/                         # custom exceptions + @ControllerAdvice
├── mapper/                            # entity <-> dto conversion
├── security/                          # auth/JWT/filters
└── util/                              # helpers
```
### By feature
```
src/main/java/com/company/project/
├── features/
│   ├── feature1/
│   │   ├── Feature1.java               # entity
│   │   ├── Feature1Controller.java
│   │   ├── Feature1Service.java
│   │   ├── Feature1Repository.java
│   │   ├── Feature1Dto.java
│   │   └── Feature1Mapper.java
│   └── feature2/
│       ├── Feature2.java
│       ├── Feature2Controller.java
│       ├── Feature2Service.java
│       └── Feature2Repository.java
└── common/               
   ├── config/               
   ├── exception/        
   ├── security/
   ├── model/
   ├── dto/            
   └── util/
```