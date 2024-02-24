## Contents
1. <a href="#binaries">Getting Binaries</a>
1. <a href="#first-query">First query</a>

<a name="binaries" />

## Getting Binaries

Binaries and dependency information for Maven, Ivy, Gradle and others can be found at [http://search.maven.org](https://central.sonatype.com/search?q=g%3Ase.kuseman.payloadbuilder&smo=true).

Maven:

```xml
<dependency>
    <groupId>>se.kuseman.payloadbuilder</groupId>
    <artifactId>payloadbuilder-core</artifactId>
    <version>x.y.z</version>
</dependency>
```

Requirement Java 8

<a name="first-query" />

## First query

```java
// Create a registry
CatalogRegistry registry = new CatalogRegistry();
// Optionally register catalog implementations to registry
// Create a query session
QuerySession session = new QuerySession(registry);
String query = """
          SELECT CONCAT('Value from result set 1 ', x.Value) resultSet1 FROM range(1, 3) x
          SELECT CONCAT('Value from result set 2 ', x.Value) resultSet2 FROM range(3, 6) x
          """;

// Compile our query.
// NOTE! This compiled instance can be cached and reused for future queries.
CompiledQuery compiledQuery = Payloadbuilder.compile(session, query);

// Execute our compiled query to get a result
QueryResult result = compiledQuery.execute(session);
// Create a JSON output writer with pretty print and that combines all result sets into
// one big array
JsonOutputWriter.JsonSettings settings = new JsonOutputWriterJsonSettings();
settings.setPrettyPrint(true);
settings.setAllResultSetsAsOneArray(true);
JsonOutputWriter writer = new JsonOutputWriter(new PrintWrite(System.out), settings);
// Write the query result to our JSON output writer
while (result.hasMoreResults())
{
	result.writeResult(writer);
}

writer.close();
```

Which will yield the following in System.out:

```json
[ {
  "resultSet1" : "Value from result set 1 1"
}, {
  "resultSet1" : "Value from result set 1 2"
}, {
  "resultSet2" : "Value from result set 2 3"
}, {
  "resultSet2" : "Value from result set 2 4"
}, {
  "resultSet2" : "Value from result set 2 5"
} ]
```