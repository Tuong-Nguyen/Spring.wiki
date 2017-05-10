# Features
## Web framework MVC
## Spring IoC -> Dependency Injection
## Integrate with other Spring objects (Spring core)
## Controller
   * @RequestMapping
   * Autowiring Controller Services
   * URI template
   * Method arguments, ex: `HttpSession`, `HttpServletRequest`
## Data binding
   * Single object
   > Parameter's names mapping to Model's properties name
   * Composite objects, ex: One product belongs to a category 
   * Binding lists, ex: One person has a list of contacts (One-many relationship)
## Annotations
### @ModelAttribute
   * Option 1: build list items of attribute in controller method
   ```java
   List<String> checks = new LinkedList<>(Array.asList(new String[]{
      "Lead Time", "Special Rate", "Requires Approval"
   }));
   model.addAttribute("checkOptions", checks);
   ```
   * **Option 2**: Use annotation `@ModelAttribute`
   ```java
   @ModelAttribute("checkOptions")
   public List<String> getChecks(){
      return new LinkedList<>(Array.asList(new String[]{
         "Lead Time", "Special Rate", "Requires Approval"
      }));
   }
   ```
   > Use this option, we need to define model attribute only. When a request sent, all model attributes are populated for the model.
### @SessionAttribute
Allow we decide which model's attributes will be copied to HttpSession before render the view
```java
@Controller
@SessionAttributes("myModelAttribute")
public class MyController {
   //...
   @ModelAttribute("myModelAttribute")
   public MyModel getMyModel(){
       //...
   }
}
```
#### SessionStatus
The session attribute is removed **only when** `sessionStatus.setComplete()` was called
```java
@RequestMapping(method = RequestMethod.POST)
public void doSomething(@ModelAttribute("myModel") MyModel model, SessionStatus sessionStatus){
   //...
   sessionStatus.setComplete();
}
```
### @ResponseBody and @RequestBody
* @ResponseBody: method returned value will be written to the http response automatically.
* @RequestBody: incoming request body will be converted to the parameter object.
   * HttpMessageConverter is used to convert request body *string* to parameter *object*. The string can be a serialized JSON object.
```java
@RequestMapping("/request")
@ResponseBody
public String request(@RequestBody Resource resource) {
    System.out.println(resource);
    // Send out an email for request
    return "The request has been sent for approval";
}
```
## Spring tag library
### Configuration
   ```jsp
   <%@ taglib prefix="form" uri="http://www.springframework.org/tags/form"%>
   ```
### Usage:
   ```jsp
	<form:form method="post" modelAttribute="userForm" action="${userActionUrl}">
		<form:input path="name" type="text" /> <!-- bind to user.name-->
		<form:errors path="name" />
	</form:form>
   ```
## Error handling & validation
Validate a model class
### Use validators
#### Create a validator
* Create a class implement `Validator` interface
* Override `supports` and `validate` method
   * `supports`: check if a specific instance of a class can be validate from this validator'
   * `validate`: define the rules

#### Indicate the controller use the validator
* Init a binder
* Add the validator to it
```java
@InitBinder
public void initBinder(WebDataBinder binder) {
    binder.addValidators(new MyValidator());
}
```
#### Check valid a model attribute
* Import `validation-api` library
* Use **@Valid** annotation before @ModelAttribute parameter and add **Errors** as parameter
```java
public String saveModel(@Valid @ModelAttribute MyModel myModel, Errors errors) {
    if (!erros.hasErrors()){
        // validated!
    } else {
        // not validated!
    }
}
```
### Use Hibernate validators
* Import `hibernate-validator` library
* Use annotations as:
   * Field-level constraints
   ```java
   @NotNull
   private String manufacturer;
   ```
   * Property-level constraints
   ```java
   @NotNull
   public String getManufacturer() {
       return manufacturer;
   }
   ```
   * Class-level constraints 
   ```java
   @ValidPassengerCount
   public class Car { ... }
   ```
> Hibernate Validator 5.x is the reference implementation [Bean Validation 1.1](http://beanvalidation.org/1.1/spec/)
### Exception handling
#### @ExceptionHandler
Handling exceptions in specific handler *classes* or *methods*
```java
  @ExceptionHandler(Exception.class)
  public String handleError(HttpServletRequest req) {
     return "controller_error";
  }
```
#### Handle global exception with HandlerExceptionResolver
* Create a class that implements `HandlerExceptionResolver`

## File upload support
## View resolution
View name resolution is configurable through:
   * File extension
   * Accept header content type
   * Bean names
   * A properties file
   * Custom `ViewResolver` implementation

# Practice project
* Build an web application that allows user register and enroll a course. 
* A logged user can view his registered courses list and unenroll them only.
* Hard-coded admin account, only admin can add course info.
## Wire frames
### Register and Login
![Register](https://www.researchgate.net/profile/Jesus_Sanchez_Cuadrado/publication/283526120/figure/fig12/AS:307259440680968@1450267767530/Figure-A29-Wireframe-for-the-%27search%27-screen.png)
![Login](http://www.welie.com/patterns/images/login-wf.gif)
### Course catalog
![Course catalog](http://www.malloryhaackdesign.com/img/portfolio/beo_wireframe.jpg)
## Update
### Models
* Course model
   * ID
   * Title
   * Description
   * StartDate
   * EndDate
   * IsActive
   * Lessons
* Lesson model
   * ID
   * Title
