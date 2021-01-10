The following example will go through setting up and using KafkaQuery. We will consume data from an example topic called `Person` which contains messages of the following format  

```json
{	
	"name":"John Smith",
	"age":32,
	"height":"172cm"
}
```

### Set up your environment

Download the latest KafkaQuery release [here](SOMELINKHERE) and extract its content. 

```
<details>
	<summary>Optional: Set environment variables for your ZooKeeper and Kafka addresses</summary>
	//TBD
</details>
```



For any usage of KafkaQuery you need to execute the `codefeedr` script that can be found in the `bin` folder. <!--Maybe more details on how to execute the script? Maybe add a nice link on how to execute scripts-->

For information on how to use the commands use the `help` command:

`./codefeedr --help`

//TBD Insert Help output here



### Your first query

To perform queries on a topic the corresponding schema is needed!

Infer the schema of the `Person` topic <!--Alternatively, if inferrer fails, refer to avro schemas and the manual way of adding the schema (collapse stuff I assume)-->

`./codefeedr --infer-schema Person`

We decide for an object schema here. <!--Maybe make a collapse box with a small example on how when to decide for map-->



Examine the generated schema

`./codefeedr --topic Person`

//TBD Insert Person schema here



Perform your first query

`./codefeedr --query "SELECT name, age FROM Person"`

//TBD Insert query output here

<!--Congratulations on your first output.-->



### The next steps <!--possibly advanced features-->

//TBD

### Using a User-defined function

//TBD <!-- UDF example where we convert the height String to a number depending on the unit it is given in -->