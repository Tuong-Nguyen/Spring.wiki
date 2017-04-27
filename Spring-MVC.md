# Request input
Client can pass data into a controller's handler method by 3 ways:
* Query parameters
* Path variable
* Form parameters

## Query parameters
Use annotation `@RequestParam`
   * `defaultValue` attribute: default value of the request parameter if it's not specified.

### Example
* Request URL: `/spittles?max=238900&count=50`
* `SpitterController`
```java
    @RequestMapping(method=RequestMethod.GET)
    public List<Spittle> spittles(
            @RequestParam(value="max", defaultValue=MAX_LONG_AS_STRING) long max,
            @RequestParam(value="count", defaultValue="20") int count) {
        return spittleRepository.findSpittles(max, count);
    }
```

## Path parameters
* Use annotation `@PathVariable`
* If no value attribute is given for `@PathVariable`, it assumes the placeholder’s name is
the same as the method parameter name.

### Example
* Request URL `/show/{spittleId}`. Two ways are the same:
   * `@PathVariable long spittleId`
   * `@PathVariable("spittleId") long spittleId`
* `SpitterController`
```java
    @RequestMapping(value="/{spittleId}", method=RequestMethod.GET)
    public String spittle(@PathVariable long spittleId, Model model) {
        model.addAttribute(spittleRepository.findOne(spittleId));
        return "spittle";
    }
```
## Form parameters
### Example
JSP page `registerForm.jsp`
```jsp
<form method="POST">
    First Name: <input type="text" name="firstName" /><br/>
    Last Name: <input type="text" name="lastName" /><br/>
    Username: <input type="text" name="username" /><br/>
    Password: <input type="password" name="password" /><br/>
    <input type="submit" value="Register" />
</form>
```
`SpitterController`

```java
    @RequestMapping(value="/register", method=POST)
    public String processRegistration(Spitter spitter) {
        spitterRepository.save(spitter);
    }
```
   * `Spitter` parameter has `firstName`, `lastName`, `username`, and `password` properties that will be populated from the request parameters of the same name.
# Validation Annotations
## Annotations list
| Annotation   | Description                                                                                                                     |
|--------------|---------------------------------------------------------------------------------------------------------------------------------|
| @AssertFalse | The annotated element must be a Boolean type and be false.                                                                      |
| @AssertTrue  | The annotated element must be a Boolean type and be true.                                                                       |
| @DecimalMax  | The annotated element must be a number whose value is less than or equal to a given BigDecimalString value.                     |
| @DecimalMin  | The annotated element must be a number whose value is greater than or equal to a given BigDecimalString value.                  |
| @Digits      | The annotated element must be a number whose value has a specified number of digits.                                            |
| @Future      | The value of the annotated element must be a date in the future.                                                                |
| @Max         | The annotated element must be a number whose value is less than or equal to a given value.                                      |
| @Min         | The annotated element must be a number whose value is greater than or equal to a given value.                                   |
| @NotNull     | The value of the annotated element must not be null.                                                                            |
| @Null        | The value of the annotated element must be null.                                                                                |
| @Past        | The value of the annotated element must be a date in the past.                                                                  |
| @Pattern     | The value of the annotated element must match a given regular expression.                                                       |
| @Size        | The value of the annotated element must be either a String, a collection, or an array whose length fits within the given range. |
## How to use
### Define
Add [validation annotation](https://github.com/Tuong-Nguyen/Spring/wiki/Spring-MVC#annotations-list) before class's properties that need to be validated.
```java
public class Spitter {
    private Long id;
    @NotNull
    @Size(min=5, max=16)
    private String username;
    
    @NotNull
    @Size(min=5, max=25)
    private String password;

    @NotNull
    @Size(min=2, max=30)
    private String firstName;

    @NotNull
    @Size(min=2, max=30)
    private String lastName;
    //...
}
```
### Check errors
* Add `@Valid` annotation before object declaration
* Add `Errors` as parameter of method
```java
    public String processRegistration(
            @Valid Spitter spitter,
            Errors errors) {
        if (errors.hasErrors()) {
            return "registerForm";
        }
        spitterRepository.save(spitter);
    }
```