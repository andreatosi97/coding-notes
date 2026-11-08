#spring #mvn
Uses Plexus Classworlds classloading framework to create the classloader (load `.class` in memory at runtime) hierarchy graph, its jar to boot the graph ⊇ `${maven.home}/boot`

![[Pasted image 20261106013712.png|700]]

> Rmk:
> 	- GAV = Group Artifact Version
> 	- During build, Thread context classloader is set 1 to Plugin while exec Mojo/plugin goal and 2 to Project outside those exec