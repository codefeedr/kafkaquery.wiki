KafkaQuery allows making use of [Flink's User-defined Functions](https://ci.apache.org/projects/flink/flink-docs-stable/dev/table/functions/udfs.html#user-defined-functions), short UDFs. 

* Consider [Flink's type mapping for UDFs](https://ci.apache.org/projects/flink/flink-docs-release-1.12/dev/table/connectors/formats/avro.html#data-type-mapping)
* As described in the [Flink documentation](https://ci.apache.org/projects/flink/flink-docs-stable/dev/table/functions/udfs.html#us) for function inputs and outputs make use of Java's wrapper types instead of primitives (e.g. Long instead of long)


#### Example usage of UDF's

Create your function according to [the documentation](https://ci.apache.org/projects/flink/flink-docs-stable/dev/table/functions/udfs.html#user-defined-functions):

`FeetToCm.java`

```java
import org.apache.flink.table.functions.ScalarFunction;

public class FeetToCm extends ScalarFunction {

    /**
     * Evaluates the argument height. Converts heights ending with 'ft' to centimeters.
     * @param height
     * @return height in centimeters
     */
    public String eval(String height) {
        if(height.endsWith("ft")) {
            return (Double.parseDouble(height.substring(0, height.length()-2)) * 30.48) + "cm";
        }
        return height;
    }
}
```


Pass the function over in the `udf` option and make use of it in a query:

<details><summary><code>-q "SELECT FeetToCm(height) FROM person" --udf "path/to/FeetToCm.java"</code></summary>

```
182cm
174cm
171cm
172cm
162cm
167cm
175cm
160cm
152.4cm
172cm
```
</details>

It is possible to add multiple Functions like in the following:

<details><summary><code>-q "SELECT name, CmToFeet(FeetToCm(height)) FROM person" --udf "FeetToCm.java","CmToFeet.java"</code></summary>

```
John Smith,5.97ft
Galen Evan,5.70ft
Rowen Alexa,5.61ft
Celine Lita,5.64ft
Paula Bess,5.31ft
Noble Leanna,5.47ft
Tami Bethany,5.74ft
Jessye Joby,5.24ft
Ike Marlowe,5.00ft
Emmeline Vale,5.64ft
```

</details>
