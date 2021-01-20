An [Avro Schema](https://avro.apache.org/docs/current/spec.html) is needed for a topic to perform queries on it. KafkaQuery offers to either let your schema be generated or manually insert your own schema.

### Inferring a schema

KafkaQuery can generate a schema for your topic based on the latest message:
 
`--infer-schema <topic_name>`

If the program terminates with `Successfully generated schema for topic <topic_name>` you can start querying that topic.<br><br>



*While inferring, KafkaQuery might ask for your input to decide whether a construct should be considered a JSON object or map.

*Any numeric value will be mapped to type `long`

<details>
<summary>An example:</summary><br>


A schema for topic `color` is needed.

The latest message in the topic is: 
```
{
  "name":"Peter",
  "favoriteColors":{
                      "color1":"Red",
                      "color2":"Blue",
                      "color3":"Black"
                    }
}
```
Run the program with the following option:
<details>
<summary><code>--infer-schema color</code></summary>

```
Should this be a map (m) or an object (o)?
{
  "color1" : "Red",
  "color2" : "Blue",
  "color3" : "Black"
}
Please insert one of the following characters: m, o
```

`m`

`Successfully generated schema for topic color`

</details>

In this case, using a map (m) is appropriate.

Verify the schema with the following option:

<details><summary><code>--topic color</code></summary>

```
{
  "type" : "record",
  "name" : "color",
  "namespace" : "infer",
  "fields" : [ {
    "name" : "name",
    "type" : "string"
  }, {
    "name" : "favoriteColors",
    "type" : {
      "type" : "map",
      "values" : "string"
    }
  } ]
}
```

</details>

The topic `color` can now be queried on and has the fields `name` and `favoriteColors`.






</details>



### Manual schema insertion

Sometimes inferring a schema does not yield the expected result. 

For that case, it is possible to manually insert a schema: 

`--schema:<topic_name>=<avro_Schema_file>`

[Flink's data type mapping](https://ci.apache.org/projects/flink/flink-docs-release-1.12/dev/table/connectors/formats/avro.html#data-type-mapping) is quite helpful when deciding for data types for your own schema.

<details><summary>An example:</summary><br>

Renaming a field of topic `person`.

<details><summary>Current schema</summary>

```
{
  "type" : "record",
  "name" : "person",
  "namespace" : "infer",
  "fields" : [ {
    "name" : "name",
    "type" : "string"
  }, {
    "name" : "age",
    "type" : "long"
  }, {
    "name" : "height",
    "type" : "string"
  } ]
}
```
</details>

Create a file containing the updated schema:

<details><summary>schema.txt</summary>

```diff
{
  "type" : "record",
  "name" : "person",
  "namespace" : "infer",
  "fields" : [ {
+   "name" : "surname",
    "type" : "string"
  }, {
    "name" : "age",
    "type" : "long"
  }, {
    "name" : "height",
    "type" : "string"
  } ]
}
```
</details>

Run the program with the following option:

`--schema:person=path/to/schema.txt`

The schema for topic `person` is updated now.

</details>

### Next steps 

[Check out the Flink SQL documentation](https://ci.apache.org/projects/flink/flink-docs-release-1.12/dev/table/sql/queries.html#operations)

[KafkaQuery commands](https://github.com/codefeedr/kafkaquery/wiki/commands)

[Using User-defined functions](https://github.com/codefeedr/kafkaquery/wiki/User-defined-functions) 