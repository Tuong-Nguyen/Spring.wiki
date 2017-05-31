# Enviroment:
 To use Spring Data you must add some librabies:
> slf4j-api |
> slf4j-log4j12 |
> log4j |
> spring-data-jpa |
> hibernate-entitymanager |
# Config Spring Data in Spring MVC project:
In this config we use the H2 to soter our database.
```java
@Configuration
@EnableJpaRepositories("spitter.web.models")
@EnableTransactionManagement
@ComponentScan("spitter.web.models")
public class DataConfiguration {
    @Bean
    public DataSource dataSource(){
        EmbeddedDatabaseBuilder builder = new EmbeddedDatabaseBuilder();
        return builder.setType(EmbeddedDatabaseType.H2).build();
    }

    @Bean
    public EntityManagerFactory entityManagerFactory(){
        HibernateJpaVendorAdapter vendorAdapter = new HibernateJpaVendorAdapter();
        vendorAdapter.setGenerateDdl(true);

        Properties jpaProperties = new Properties();
        jpaProperties.put("hibernate.hbm2ddl.auto", "create-drop");
        jpaProperties.put("hibernate.dialect", "org.hibernate.dialect.HSQLDialect");

        LocalContainerEntityManagerFactoryBean factory = new LocalContainerEntityManagerFactoryBean();
        factory.setDataSource(dataSource());
        factory.setPackagesToScan("spitter.web.models");
        factory.setJpaProperties(jpaProperties);
        factory.setJpaVendorAdapter(vendorAdapter);
        factory.afterPropertiesSet();
        return factory.getObject();
    }

    @Bean
    public PlatformTransactionManager transactionManager(){
        JpaTransactionManager  transactionManager = new JpaTransactionManager();
        transactionManager.setEntityManagerFactory(entityManagerFactory());
        return transactionManager;
    }
}
```
Import `DataConfiguration` to web config
```java

@Configuration
@EnableWebMvc
@MultipartConfig
@ComponentScan("spitter.web")
@Import(DataConfiguration.class) //import DataConfiguration
public class WebConfig extends WebMvcConfigurerAdapter {
...
}
```
