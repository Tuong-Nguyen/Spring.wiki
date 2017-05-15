# XmlViewResolver
* Use bean definitions in a dedicated XML file for view definitions, specified by resource location.
* XML file default location is `/WEB-INF/views.xml`

## How to use
* Define a bean that return XmlViewResolver as ViewResolver in `WebConfig`
* Create a `views.xml` in `/WEB-INF/views.xml` by default or in `resources` (path `src/main/resources`)
   ```xml
    <bean id="home" class="org.springframework.web.servlet.view.RedirectView">
        <property name="url" value="http://www.google.com" />
    </bean>
   ```
   * If XmlViewResolver is applied, when `HomeController` runs, the browser is redirected to Google website
* We can set location for dedicated XML file
* Set order
```java
    @Bean
    public ViewResolver xmlViewResolver() {
        XmlViewResolver resolver = new XmlViewResolver();
        Resource resource = new ClassPathResource("/views.xml"); // src/main/resources/views.xml
        resolver.setLocation(resource);
        resolver.setOrder(1);
        return resolver;
    }
```
# ContentNegotiatingViewResolver
* Delegates to other `ViewResolver` to resolve a view based on the request file name or *Accept* header
* Set `order` for the view resolvers to help work properly.
* View resolver uses request **media type** to select a suitable **view** for request.

**Example:** The following requests has the same result:
* If request path is `/view.html`, the view resolver will look for a view that has `text/html` content type (base on file extension)
* A request for `/view` with `text/html` request `Accept` header.

## How to use
* Override `configureContentNegotiation`, set default content is `html`, supports `xml` and `json` only.
> * Creates a `ContentNegotiationManager` and configures it with one or more `ContentNegotiationStrategy` instances. 
> * The order in which strategies are configured is fixed
```java
    @Override
    public void configureContentNegotiation
            (ContentNegotiationConfigurer configurer) {
        configurer
                .defaultContentType(MediaType.TEXT_HTML)
                .mediaType("xml", MediaType.APPLICATION_XML)
                .mediaType("json", MediaType.APPLICATION_JSON);
    }
```

* Define a bean that return `ContentNegotiatingViewResolver` as ViewResolver in `WebConfig`
```java
    @Bean
    public ViewResolver contentNegotiatingViewResolver(ContentNegotiationManager manager){
        ContentNegotiatingViewResolver cnViewResolver = new ContentNegotiatingViewResolver();
        cnViewResolver.setContentNegotiationManager(manager);
        return cnViewResolver;
    }
```
* Import `com.fasterxml.jackson.core` library
```xml
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>2.8.7</version>
        </dependency>
```
* **Must do:**
   * Open *Project Structure*, go to **Artifacts**, add all `com.fasterxml.jackson.core:jackson-xxxx` libraries to    output
   * Build Artifacts

* Define a custom view resolver, ex: `JsonViewResolver`
```java
public class JsonViewResolver implements ViewResolver {
    @Override
    public View resolveViewName(String viewName, Locale locale)
            throws Exception {
        MappingJackson2JsonView view = new MappingJackson2JsonView();
        view.setPrettyPrint(true);
        return view;
    }
}
```
* Add `JsonViewResolver` bean
```java
    @Bean
    public ViewResolver jsonViewResolver(){
        JsonViewResolver resolver = new JsonViewResolver();
        return resolver;
    }
```
* Add `@XmlRootElement(name="user")` before `AccountModel` class

***
**Ref: https://spring.io/blog/2013/05/11/content-negotiation-using-spring-mvc**

