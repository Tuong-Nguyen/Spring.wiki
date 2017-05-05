# Setup
Use `junit` and `mockito` https://github.com/Tuong-Nguyen/Spring/wiki/Dependency-injection-practice-and-unit-test#setup

# Example
![](https://github.com/Tuong-Nguyen/Spring/raw/master/wiki_images/DI_practice.jpg)

## Manual mock test
* Mock dependency class `Writer`
```java
IWriter mockWriter = mock(IWriter.class);
```
* Inject to `WriterRunner` class via constructure
```java
WriterRunner myDI = new WriterRunner(mockWriter);
```
**Test code**
```java
    @Test
    public void run_IWriter_WriteWasCalled(){
        IWriter mockWriter = mock(IWriter.class);
        WriterRunner myDI = new WriterRunner(mockWriter);
        myDI.run();
        verify(mockWriter, times(1)).write("This is my test");
    }
```

## Auto inject and test mock
* Define dependency mock object `Writer`
```java
    @Mock
    private Writer writer;
```
* Define injected mock object `WriterRunner`
```java
    @InjectMocks
    private WriterRunner writerRunner;
```
**Test code**
```java
    @Test
    public void run_MockWriter_WriteWasCalled(){
        writerRunner.run();
        verify(writer, times(1)).write("This is my test");
    }
```