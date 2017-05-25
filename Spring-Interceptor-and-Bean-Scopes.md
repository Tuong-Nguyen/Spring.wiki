Interceptors are for intercepting the controller methods. These are called before the control is passed to the controller method. We can intercept HTTP request and perform some actions on it and then hand over it to controller methods.

## Creating a Interceptor

In order to use `Interceptor`, we can implement `HandlerInterceptor `interface or extend `HandlerInterceptorAdapter `class and override the following three methods:
```java
    public class GlobalInterceptor extends HandlerInterceptorAdapter {

    @Autowired
    private HitCounter counter;

    public GlobalInterceptor(){
        System.out.println("Instantiate Interceptor");
    }

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {

        counter.setHits(counter.getHits() + 1);
        System.out.println("Hits :" + counter.getHits());
        request.setAttribute("currentDate", new Date());
        return super.preHandle(request, response, handler);
    }

    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView) throws Exception {
        super.postHandle(request, response, handler, modelAndView);
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception {
        super.afterCompletion(request, response, handler, ex);
    }

}
```

- **boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)** : used to intercept the request before it goes to handler method. This method returns the boolean value.

  If **true** is returned, then request is processed through another interceptor or to send it to handler method if there are no further interceptors. 

  If **false** is returned, then there is no further processing of this request. Use response object to send response to the client request. 

  **Object handler** is object to handle the request and will point to a HandlerMethod.

- **void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView)** : Called after HandlerAdapter actually invoked the handler, but before the DispacherServlet renders the view.

  **ModelAndview object** is injected to additional attributes that can be used in the view page.

- **void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex)** : is called after the view is rendered and will be called on any outcome of handler execution, thus allows for proper resource cleanup.

## Registering Interceptor

In the WebConfig file, declare a bean to return our interceptor and override `addInterceptors `method to register it.

```java
    @Bean
    public GlobalInterceptor globalInterceptor(){
        return new GlobalInterceptor();
    }

    @Override
    public void  addInterceptors(InterceptorRegistry registry){
        registry.addInterceptor( globalInterceptor()).addPathPatterns("/courses/**");
    }
``` 

With this `WebConfig `file, the Interceptor will be active. All requests send to application will be intercepted and `preHandle() `method will be executed.

If multiple Interceptors are configured the `preHandle()` method is executed in the order of configuration, whereas `postHandle()` and `afterCompletion()` methods are invoked in the reverse order.