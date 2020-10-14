A collection of [Avro schemas](https://avro.apache.org/docs/current/spec.html) for [Kafka topics](https://github.com/fasten-project/fasten/wiki/Kafka-Topics) of the [Fasten Project](https://github.com/fasten-project/fasten)

# Schemas
[fasten.mvn.full.rnd](#fastenmvnfullrnd)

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

<details>
<summary>Example message</summary>
<br>

```
{
  "groupId": "org.glassfish.jersey.ext.rx",   // Maven group id
  "artifactId": "jersey-rx-client-rxjava2",   // Maven artifact id
  "version": "2.26-b07",                      // Version
  "date": 1498824450                          // Publication timestamp (on Maven)
}
```
</details>