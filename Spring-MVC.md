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
* `SpittleController`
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
* `SpittleController`
```java
    @RequestMapping(value="/{spittleId}", method=RequestMethod.GET)
    public String spittle(@PathVariable long spittleId, Model model) {
        model.addAttribute(spittleRepository.findOne(spittleId));
        return "spittle";
    }
```