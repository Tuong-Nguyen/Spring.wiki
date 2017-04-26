## How Spring implements AOP

```java
@EnableAspectJAutoProxy //Enable AOP
public class AppConfig{
}
```

Proxy class is generated which wraps the used class.

## Spring limitation

AOP is applied for public methods of Spring managed beans.

## Terminologies

Join Cross
Join Point
Advice
@Before
@After
@Throw
@Finally
@Around