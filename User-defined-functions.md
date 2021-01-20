KafkaQuery allows to make use of Flink's [User-defined Functions](https://ci.apache.org/projects/flink/flink-docs-stable/dev/table/functions/udfs.html#user-defined-functions). 

#### Example usage of UDF's in KafkaQuery

Create your function:

MyFunctionExample.java

```java
import org.apache.flink.table.functions.ScalarFunction;

public class MyFunctionExample extends ScalarFunction {
    public String eval(String input) {
        return "MyFunction has been invoked - " + input;
    }
}
```

*As described in the [Flink documentation](https://ci.apache.org/projects/flink/flink-docs-stable/dev/table/functions/udfs.html#us) for function inputs and outputs make use of Java's wrapper types instead of primitives (e.g. Long instead of long)



Pass the function over in the `udf` command and make use of it in a query:

`-q "SELECT MyFunctionExample(name) FROM People" --udf "some/path/to/MyFunctionExample.java"`

It is possible to add multiple Functions like in the following:

`-q "SELECT MyFunctionExample(name), Multiply(age, height) FROM People" --udf "MyFunctionExample.java","Multiply.java", ...`