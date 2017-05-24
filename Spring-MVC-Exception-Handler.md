# Exception Handler
* Exception handler in spring MVC is use to control the exceptions in our code.
# Using Exception Handler
* You can use spring MVC handler by `@ExceptionHandler` antation in the Controller class or declear new exception handler class to control exceptions.
* In the controller class you declare an method to control exception with annotation `@ExceptionHandler`
```java
    @ExceptionHandler(NullPointerException.class)
    public String exceptionControl(){
        return "exceptions/controllerExceptionHandler";
    }
```
* Or you can declare an class that implement Spring MVC Exception Handle Abtract classes.
```java
@Component
public class GlobalException implements HandlerExceptionResolver {
    @Override
    public ModelAndView resolveException(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) {
        ModelAndView view = new ModelAndView();
        view.setViewName("exceptions/globalExceptionHandler");
        return view;
    }
}
```
* **Note: **
* When you declare an exception class you must mark that class is an Bean object.


