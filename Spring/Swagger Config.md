#spring

```java
@Configuration
public class SwaggerConfig {  
  
	@Bean  
    @Primary    
    public OpenAPI customOpenAPI() {

        Info info = new Info()
	        .title("...")  
            .description("...")  
            .version("0.0.1")  
            .contact(new Contact().name("...").url("https://..."));  
    
        final String securitySchemeName = "JWT";  
        SecurityScheme securityScheme = new SecurityScheme()  
			// Auth scheme that rides on standard HTTP Authorization header  
			.type(SecurityScheme.Type.HTTP)  
			.scheme("bearer")  
			.bearerFormat(securitySchemeName);  
  
        return new OpenAPI().info(info)  
			// Apply the security scheme "securitySchemeName" globally (= to all endpoints)  
			.addSecurityItem(new SecurityRequirement().addList(securitySchemeName))  
			// .components(...) 
			//		is a programmatic builder method used to define  
			//      and register globally reusable elements                
			// .addSecuritySchemes 
			//		link "securitySchemeName" with actual scheme
			//      (new Components = an empty container)                
			.components(new Components().addSecuritySchemes(securitySchemeName, securityScheme));  
    }  
}
```