#spring #mvn 

[[#1. Transitive deps]]
[[#2. Dep scope]]
[[#3. Importing Deps]]
# 1. Transitive deps

Don't need to specify libs required by deps (deps of deps): automatically included by reading pom of deps from remote repo.

<u>To manage vers:</u>
- **Dep mediation**: when $\exists$ multiple same transitive deps, Mvn picks "nearest definition" in depth, if equal → in order of declaration.
- **Dep management**: to specify vers of artifacts if/when encountered in transitive deps (also for default of deps added w/o ver [[pom.xml]]).
> Rmk: Both skipped if dep explicitly decl $*1$

<u>To limit deps inclusion:</u>
- Dep scope
- Excluded deps
- Optional deps: with `<optional>true</optional>` = excluded by default
> Rmk: Good practice to explicitly specify deps directly used by source code (safer if deps change deps) $*1$
# 2. Dep scope

- **`compile`**: (default scope) available in all classpaths + propagated to dependent projects.
- **`provided`**: (like compile, but) at runtime you expect JDK or container to provide it.
  Ex: web app for JEE, depends on Servlet API and related JEE API → `provided` → web container provides those classes.
  Added to compilation & test classpath, not the runtime one.
- **`runtime`**: not required for compilation, is for execution.
  In runtime & test classpath, not the compile one.
- **`test`**: not required for normal use of the app.
  Only available for test compilation & exec phases. Ex: test libs → JUnit, Mockito, ...
- **`system`**: required for compilation & execution, however Mvn doesn't download it from the repo; instead looks for that jar in the local file sys at the specified path.
- **`import`**: supported only on pom-typed deps in the `<dependencyManagement>` section → indicates it's replaced w/ deps in `<dependencyManagement>` sect of the specified pom.

![[Pasted image 20261106004541.png|557]]

# 3. Importing Deps

Import managed deps by decl pom artifact w/ scope "import" → useful to "inherit" from multiple "parents"

<u>BOM (Bill of materials):</u> only `<dependencyManagement>` sect w/ vers of related artifacts ∈ "library" (generally ∈ multiproj build) to be imported → all consumers (vers centralized) inherit vers and change them automatically. Pattern:

![[Pasted image 20261106012118.png|681]]