## Filesystem

Simple catalog that provides file system access.
Does not provide any tables.

### Catalog Properties
N/A

### Table Qualified Name
N/A

### Functions

| Name          | Type          | Description                                  | Arguments                             | Example                                                     |
|:------------- |:--------------|:---------------------------------------------|:--------------------------------------|-------------------------------------------------------------|
| list          | Table         | Lists files in provided path                 | path (String) [, recursive (Boolean)] | select *<br/>from fs#list('/tmp', true)                         |
| file          | Table         | Opens a single file with provided path       | path (String)                         | select *<br/>from table t<br/>cross apply fs#file(t.file) f |
| contents      | Scalar        | Returns contents of provided path as a String. <br/> NOTE! This function returns a `java.io.InputStream` as an **Any** value to be passed to functions that can read those. Ie. openjson/csv/xml functions. The wrapped value fallbaks to reading the file into a String value.    | path (String)                         | select fs#contents('/tmp/file').                             |
