
Define a custom formatter to binds fields value using annotation.

## Steps to create a new custom formatter annotation:

### - Creating Formatter

Implement `Formatter<Date>` interface with `<Date>` is data type that is expected to bind.

![Create Formatter](https://github.com/Tuong-Nguyen/Spring/blob/master/wiki_images/Formatter.png)

Declare parameters for Formatter as `pattern` field and override two methods `parse` and `print` to custom for binding.


### - Creating Annotation

![Create annotation](https://github.com/Tuong-Nguyen/Spring/blob/master/wiki_images/Annotation.png)

The name of interface is name of annotation.
In the body of interface, initialize default value for parameters of Formatter i.e `VNDateFormatter `as shown above.


### - Binding annotation to Formatter

Create a class implements `AnnotationFormatterFactory<VNDateFormat>` interface with data type is annotation that have been created above.

![Binding Annotation to Formatter](https://github.com/Tuong-Nguyen/Spring/blob/master/wiki_images/Binding%20Annotation%20to%20Formatter.png)

```java
class Test {
}
```

Override:

 `getFieldTypes `method to return the types of fields the annotation may be used on.

 `getPrinter `and `getParser ` method by getting arguments (i.e `pattern `value) from annotation to pass into Formatter.



### - Registering the AnnotationFormatterFactory

In the `WebConfig `file, override `addFormatters `method to register `AnnotationFormatterFactory `above (i.e `VNDateFormatAnnotationFormatterFactory`)

![Register Annotation](https://github.com/Tuong-Nguyen/Spring/blob/master/wiki_images/Register%20Annotation.png)


### - Trigger Formatter

Annotate fields with a new annotation as `@VNDateFormat`

![Trigger Formatter](https://github.com/Tuong-Nguyen/Spring/blob/master/wiki_images/Trigger%20Formatter.png)

