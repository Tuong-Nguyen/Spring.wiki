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

## Bean Scope

```java
Game game1 = context.getBean("game", Game.class);
Game game2 = context.getBean("game", Game.class);
```
**Q**: _game1 and game2 refer to the same Game instance or they are referring to 2 Game instances?_  
**A**: Single  

By default, all Spring managed beans are singletons!

**@Scope**:  
* singleton (default)  
* prototype: create new instance  
* request (web environment): singleton in Request context?  
* session (web environment): singleton in Session context?  

