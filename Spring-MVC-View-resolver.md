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
* Define a bean that return `ContentNegotiatingViewResolver` as ViewResolver in `WebConfig`
   * Set a list of `ViewResolver` for `ContentNegotiatingViewResolver`
   * Define a list of media types for `ContentNegotiationManager`
   * Set content manager for `ContentNegotiatingViewResolver`
   * Set a list of default `View` 
