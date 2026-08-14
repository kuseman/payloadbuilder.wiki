## Filesystem

Catalog that provides file system access through tables and utility functions.

### Catalog Properties

A table name can refer either to a file path or to a catalog property containing a file path. Catalog properties make it possible to configure paths without hard coding them in queries.

```sql
USE fs.orders = '/data/orders.json';

SELECT *
FROM fs#orders;
```

### Table Qualified Name

Filesystem table names have exactly one part containing the file path or the name of a catalog property. Quote paths that contain characters that are not valid in an identifier.

```sql
SELECT *
FROM fs#"/data/orders.csv";
```

### Datasource

Files can be queried directly as tables. The catalog detects the format from the file extension and delegates parsing to the corresponding system table function.

| Extension | Format | System function |
|:----------|:-------|:----------------|
| `.csv` | CSV | `opencsv` |
| `.json` | JSON | `openjson` |
| `.xml` | XML | `openxml` |

Use the `format` table option to override detection. Supported read formats are `CSV`, `JSON`, and `XML`. All other table options are forwarded to the selected system function, for example `columnSeparator`, `columnHeaders`, `jsonPath`, or `xmlPath`.

```sql
SELECT *
FROM fs#"/data/orders.data" o
WITH (format = 'json', jsonPath = '/orders');
```

Files with an unknown extension and no explicit format are read line by line as CSV with a single String column named `value`.

### Datasink

The catalog supports both `SELECT INTO` and `INSERT INTO`. The destination file is created if it does not exist and the output format is detected from its extension.

| Extension | Output format |
|:----------|:--------------|
| `.csv` | CSV |
| `.json` | JSON |
| `.txt` | Text |
| Any other extension | Text |

Use the `format` table option to override detection. Supported write formats are `CSV`, `JSON`, and `TEXT`. Writer-specific options are also supported, including `columnSeparator`/`separatorChar` and `escapeChar` for CSV, and `prettyPrint` for JSON.

```sql
SELECT orderId, total
INTO fs#"/data/orders.csv" WITH (columnSeparator = ';')
FROM source#orders;

INSERT INTO fs#"/data/orders.json" (id, amount)
WITH (format = 'json', prettyPrint = true)
SELECT orderId, total
FROM source#orders;
```

Column names supplied to `INSERT INTO` become the output column names.

**NOTE! Both `SELECT INTO` and `INSERT INTO` append to an existing file. They do not truncate it or require it to be absent. Each statement starts a new writer, so appending CSV can add another header and appending JSON can produce consecutive JSON arrays. Remove or rename an existing destination first when a single valid document is required.**

### Drop Table

`DROP TABLE` deletes the referenced file. Directories cannot be dropped. Use `IF EXISTS` to ignore a missing file.

```sql
DROP TABLE IF EXISTS fs#"/data/orders.csv";
```

### Functions

| Name          | Type          | Description                                  | Arguments                             | Example                                                     |
|:------------- |:--------------|:---------------------------------------------|:--------------------------------------|-------------------------------------------------------------|
| list          | Table         | Lists files in provided path                 | path (String) [, recursive (Boolean)] | select *<br/>from fs#list('/tmp', true)                         |
| file          | Table         | Opens a single file with provided path       | path (String)                         | select *<br/>from table t<br/>cross apply fs#file(t.file) f |
| contents      | Scalar        | Returns a `java.io.InputStream` as an **Any** value for functions that can stream it, such as `opencsv`, `openjson`, and `openxml`. The wrapped value falls back to reading the file as a String when converted to text. | path (String) | select fs#contents('/tmp/file') |
