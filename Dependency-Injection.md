## Dependency Injection

### Java-based
### Annotations
@AutoWired
### XML


## Constructor vs. Setter injection

```java
public class Game{
   // Construction injection
   public Game(Team home, Team away){
      // ...
   }

   // Setter injection
   public void setDataSource(DataSource dataSource){
      // ...
   }
}
```

**Constructor**: mandatory dependency  
**Setter**: optional dependency - Client is able to not call the setter and the class uses the default dependency.  

