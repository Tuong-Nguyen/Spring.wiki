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