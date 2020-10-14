A collection of schemas for [Kafka topics](https://github.com/fasten-project/fasten/wiki/Kafka-Topics) of the [Fasten Project](https://github.com/fasten-project/fasten)

# Schemas
[fasten.mvn.full.rnd](#fasten.mvn.full.rnd)

# fasten.mvn.full.rnd

<details>
<summary>Schema</summary>
<br>

```
{
  "type" : "record",
  "name" : "fasten_mvn_full_rnd",
  "fields" : [ {
    "name" : "groupId",
    "type" : "string"
  }, {
    "name" : "artifactId",
    "type" : "string"
  }, {
    "name" : "version",
    "type" : "string"
  }, {
    "name" : "date",
    "type" : "long"
  } ]
}
```
</details>