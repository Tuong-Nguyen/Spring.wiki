Define a custom formatter to binds fields value using annotation.

Steps to create a new custom formatter annotation:
- Creating our Formatter implements `Formatter<Date>` interface with `<Date>` is data type that is expected to bind.

![Create Formatter](https://github.com/Tuong-Nguyen/Spring/blob/master/wiki_images/Formatter.png)

Declare parameters for Formatter as `pattern` field and override two methods `parse` and `print` to custom for binding.

- Creating Annotation

![Create annotation](https://github.com/Tuong-Nguyen/Spring/blob/master/wiki_images/Annotation.png)

The name of interface is the name of annotation.
In the body of interface, initial default value for parameters of Formatter i.e `VNDateFormatter `as shown above.

- Binding annotation to formatter by implementing `AnnotationFormatterFactory `interface

Create a class implements `AnnotationFormatterFactory<VNDateFormat>` interface with data type is annotation that have created above.

![Binding Annotation to Formatter](https://github.com/Tuong-Nguyen/Spring/blob/master/wiki_images/Binding%20Annotation%20to%20Formatter.png)

Override:

 `getFieldTypes `method to return the types of fields the annotation may be used on.

 `getPrinter `and `getParser ` method by getting arguments (e.g `pattern `value) from annotation to pass into Formatter.