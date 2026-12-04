## Contents
1. <a href="#scalar">Scalar</a>
    - <a href="#string-functions">String functions</a>
      - <a href="#char">char</a>
      - <a href="#charindex">char</a>
      - <a href="#concat">concat</a>
      - <a href="#format">format</a>
      - <a href="#isblank">isblank</a>
      - <a href="#lpad">lpad</a>
      - <a href="#left">left</a>
      - <a href="#length">length</a>
      - <a href="#lower">lower</a>
      - <a href="#ltrim">ltrim</a>
      - <a href="#replace">replace</a>
      - <a href="#reverse">reverse</a>
      - <a href="#right">right</a>
      - <a href="#rpad">rpad</a>
      - <a href="#rtrim">rtrim</a>
      - <a href="#substring">substring</a>
      - <a href="#trim">trim</a>
      - <a href="#upper">upper</a>
    - <a href="#mathematical-functions">Mathematical functions</a>
      - <a href="#abs">abs</a>
      - <a href="#ceiling">ceiling</a>
      - <a href="#floor">floor</a>
    - <a href="#date-time-functions">Date time functions</a>
      - <a href="#dateadd">dateadd</a>
      - <a href="#datediff">datediff</a>
      - <a href="#datepart">datepart</a>
      - <a href="#current_timezone">current_timezone</a>
      - <a href="#getdate">getdate</a>
      - <a href="#getutcdate">getutcdate</a>
      - <a href="#unix_timestamp">unix_timestamp</a>
    - <a href="#json-functions">JSON functions</a>
      - <a href="#isjson">isjson</a>
      - <a href="#isjsonarray">isjsonarray</a>
      - <a href="#isjsonobject">isjsonobject</a>
      - <a href="#json_value">json_value</a>
    - <a href="#misc-functions">Miscellaneous functions</a>
      - <a href="#array">array</a>
      - <a href="#cast">cast</a>
      - <a href="#coalesce">coalesce</a>
      - <a href="#contains">contains</a>
      - <a href="#distinct">distinct</a>
      - <a href="#greatest">greatest</a>
      - <a href="#hash">hash</a>
      - <a href="#isnull">isnull</a>
      - <a href="#least">least</a>
      - <a href="#object">object</a>
      - <a href="#randomint">randomint</a>
      - <a href="#regexp_like">regexp_like</a>
      - <a href="#regexp_match">regexp_match</a>
      - <a href="#typeof">typeof</a>
      - <a href="#toarray">toarray</a>
      - <a href="#totable">totable</a>
      - <a href="#base64_encode">base64_encode</a>
      - <a href="#base64_decode">base64_decode</a>
    - <a href="#lambda-functions">Lambda functions</a>
      - <a href="#all">all</a>
      - <a href="#any">any</a>
      - <a href="#filter">filter</a>
      - <a href="#flatmap">flatmap</a>
      - <a href="#map">map</a>
      - <a href="#none">none</a>
   - <a href="#aggregate-functions">Aggregate functions</a>
1. <a href="#aggregate">Aggregate</a>
   - <a href="#aggregate-array">array</a>
   - <a href="#aggregate-avg">avg</a>
   - <a href="#aggregate-count">count</a>
   - <a href="#aggregate-max">max</a>
   - <a href="#aggregate-min">min</a>
   - <a href="#aggregate-object">object</a>
   - <a href="#string_agg">string_agg</a>
1. <a href="#table-valued">Table valued</a>
   - <a href="#table-opencsv">opencsv</a>
   - <a href="#table-openjson">openjson</a>
   - <a href="#table-openxml">openxml</a>
   - <a href="#table-range">range</a>
   - <a href="#table-string_split">string_split</a>

1. <a href="#operator">Operator</a>
   - <a href="#operator-array">array</a>
   - <a href="#operator-object">object</a>
   - <a href="#operator-object_array">object_array</a>

<a name="scalar" />

# Scalar functions

<a name="string-functions" />

## String functions

<a name="char" />

- ## **char**
  Returns the ascii string for integer expression
  ```SQL
  CHAR(<integer expression>)
  ```
  ### *integer expression*
  Integer expression to return ascii represenation for
  ### *return type*: **String**

<a name="charindex" />

- ## **charindex**
  Finds the index of a string inside another string
  ```SQL
  CHARINDEX(<find expression>, <search expression> [, <start location expression>])
  ```
  ### *find expression*
  Expression to find in *search expression*. Is implicitly casted to **String**
  ### *search expression*
  Expression to search. Is implicitly casted to **String**
  ### *start location expression*
  Optional integer expression to specify start location for search.
  Defaults to 0.
  ### *return type*: **Long**
  NOTE! Is 0-based. Returns -1 if not found


<a name="concat" />

- ## **concat**
  Concatenates input expressions into a resulting string

  ```SQL
  CONCAT(<expression1>, <expression2> [, <expression3> ... , <expressionN>])
  ```
  ### *return type*: **String**
  Notes: Requires at least 2 arguments, all input arguments are implicitly cast to **String**

<a name="format" />

- ## **format**
  Formats input argument using a formatting string
  ```SQL
  FORMAT(<expression>, <format expression> [, <locale expression>])
  ```
  ### *expression*
  Expression to be formatted, can be any type
  ### *format expression*
  If input value is a number expression (**Int**, **Long**, **Float**, **Double**, **Decimal** or a wrapped number in **Any**), JDK DecimalFormat is used, see java doc. for more information about patterns.

  If input value is a date time expression (**DateTime**, **DateTimeOffset** or a date time value wrapped in **Any**), JDK DateTimeFormatter is used, see java doc. for more information abour patterns.

  Other types uses JDK String formatter string
  ### *locale expression*
  Optional argument to specify a JDK Locale to be used during formatting. Defaults to JVM instance Locale
  ### *return type*: **String**

<a name="isblank" />

- ## **isblank**
  Checks if first argument is blank (null or empty), if so returns second argument else returns first argument
  ```SQL
  ISBLANK(<expression1>, <expression2>)
  ```
  ### *expression1*
  Expression to check null or empty. Is implicilty cast to **String**
  ### *expression2*
  Expression to return if first *expression1* was null or empty. Is implicilty cast to **String**
  ### *return type*: **String**

<a name="lpad" />

- ## **lpad**
  Pads input string left to provided length
  ```SQL
  LPAD(<expression>, <length expression> [, <pad expression>])
  ```
  ### *expression*
  Expression to pad. Will implicitly be cast to **String**
  ### *length expression*
  Integer expression for the length of padding
  ### *pad expression*
  Optional string expression to be used as the pad string. Defaults to space
  ### *return type*: **String**

<a name="length" />

- ## **length**
  Returns the length of characters in provided input expression
  ```SQL
  LENGTH(<expression>)
  ```
  ### *expression*
  Expression to return length for. Is implicitly cast to **String**
  ### *return type*: **Long**

<a name="lower" />

- ## **lower**
  Lower cases input expression
  ```SQL
  LOWER(<expression>)
  ```
  ### *expression*
  Expression to lower case. Is implicitly cast to **String**
  ### *return type*: **String**

<a name="ltrim" />

- ## **ltrim**
  Left trims input expression
  ```SQL
  LTRIM(<expression> [, <chars expression>])
  ```
  ### *expression*
  Expression to trim. Is implicitly cast to **String**
  ### *chars expression*
  String expression with chars to trim. Defaults to whitespace (see JDK Character#isWhitespace)
  ### *return type*: **String**

<a name="replace" />

- ## **replace**
  Searches input expression and replaces with provided replacement expression
  ```SQL
  REPLACE(<expression>, <search expression>, <replacement expression>)
  ```
  ### *expression*
  Expression to be searched. Is implicitly cast to **String**
  ### *search expression*
  Expression to searched for. Is implicitly cast to **String**
  ### *replacement expression*
  Expression to be used as replacement. Is implicitly cast to **String**
  ### *return type*: **String**

<a name="rpad" />

- ## **rpad**
  Pads input string right to provided length
  ```SQL
  RPAD(<expression>, <length expression> [, <pad expression>])
  ```
  ### *expression*
  Expression to pad. Is implicitly cast to **String**
  ### *length expression*
  Integer expression for the length of padding
  ### *pad expression*
  Optional string expression to be used as the pad string. Defaults to space
  ### Return type: **String**

<a name="rtrim" />

- ## **rtrim**
  Right trims input expression
  ```SQL
  RTRIM(<expression> [, <chars expression>])
  ```
  ### *expression*
  Expression to trim. Is implicitly cast to **String**
  ### *chars expression*
  String expression with chars to trim. Defaults to whitespace (see JDK Character#isWhitespace)
  ### *return type*: **String**

<a name="substring" />

- ## **substring**
  Returns the sub string of provided input string expression
  ```SQL
  SUBSTRING(<expression>, <start expression> [, <length expression>])
  ```
  ### *expression*
  Expression to return sub string for. Is implicitly cast to **String**
  ### *start expression*
  Integer expression for start of sub string.
  NOTE! Is 0-based.
  ### *length expression*
  Optional integer expression to be used as length of sub string. Defaults to the remaining length of input string expression
  ### *return type*: **String**

<a name="trim" />

- ## **trim**
  Trims input expression
  ```SQL
  TRIM(<expression> [, <chars expression>])
  ```
  ### *expression*
  Expression to trim. Is implicitly cast to **String**
  ### *chars expression*
  String expression with chars to trim. Defaults to whitespace (see JDK Character#isWhitespace)
  ### *return type*: **String**

<a name="upper" />

- ## **upper**
  Upper cases input expression
  ```SQL
  UPPER(<expression>)
  ```
  ### *expression*
  Expression to upper case. Is implicitly cast to **String**
  ### *return type*: **String**

<a name="mathematical-functions" />

<a name="abs" />

- ## **abs**
  Returns the absolute value of provided numeric expression
  ```SQL
  ABS(<expression>)
  ```
  ### *expression*
  Expression to return absolute value of.
  NOTE! Only applicable for numeric expressions
  ### *return type*: Same type as input

<a name="ceiling" />

- ## **ceiling**
  Returns the ceil value of provided numeric expression
  ```SQL
  CEILING(<expression>)
  ```
  ### *expression*
  Expression to return ceil value of.
  NOTE! Only applicable for numeric expressions
  ### *return type*: Same type as input

<a name="floor" />

- ## **floor**
  Returns the floor value of provided numeric expression
  ```SQL
  CEILING(<expression>)
  ```
  ### *expression*
  Expression to return floor value of.
  NOTE! Only applicable for numeric expressions
  ### *return type*: Same type as input

<a name="date-time-functions" />

## Date time functions

<a name="dateadd" />

- ## **dateadd**
  Adds a date part to a date time expression
  ```SQL
  DATEADD(<part>, <long expression>, <date time expression>)
  ```
  ### *part*
  See **datepart** function
  ### *long expression*
  Long expression that will be added to *date time expression*
  ### *date time expression*
  Expression to return part for. Is implicitly cast to **DateTime** (If type is **DateTimeOffset** no cast will be made)
  ### *return type*: **DateTimeOffset** if input was **DateTimeOffset** else **DateTime**

<a name="datediff" />

- ## **datediff**
  Returns the difference between two date time expression for a given date part
  ```SQL
  DATEDIFF(<part>, <start date time expression>, <end date time expression>)
  ```
  ### *part*
  See **datepart** function
  ### *start date time expression*
  Start date time expression
  ### *end date time expression*
  End date time expression
  ### *return type*: **Long**

<a name="datepart" />

- ## **datepart**
  Returns part of date time expression
  ```SQL
  DATEPART(<part>, <date time expression>)
  ```
  ### *part*
  Date part to return can be any of:
  - YEAR (abbreviations: YY, YYYY)
  - MONTH (abbreviations: M, MM)
  - DAY (abbreviations: D, DD)
  - WEEK (abbreviations: WK, WW)
  - WEEKDAY (abbreviations: DW)
  - HOUR (abbreviations: HH)
  - MINUTE (abbreviations: MI, N)
  - SECOND (abbreviations: S, SS)
  - MILLISECOND (abbreviations: MS)
  - MICROSECOND (abbreviations: MCS)
  - NANOSECOND (abbreviations: NS)
  ### *date time expression*
  Expression to return part for. Is implicitly cast to **DateTime** (If type is **DateTimeOffset** no cast will be made)
  ### *return type*: **Long**

<a name="current_timezone" />

- ## **current_timezone**
  Returns the current system time zone
  ```SQL
  CURRENT_TIMEZONE()
  ```
  Can be used in combination with `AT TIME ZONE` expression to convert an date expression to the systems time zone
  ```SQL
  <date expression> AT TIME ZONE CURRENT_TIMEZONE()
  ```

  ### *return type*: **String**

<a name="getdate" />

- ## **getdate**
  Returns the current system date time
  ```SQL
  GETDATE()
  ```
  ### *return type*: **DateTime**

<a name="getutcdate" />

- ## **getutcdate**
  Returns the current UTC date time
  ```SQL
  GETUTCDATE()
  ```
  ### *return type*: **DateTime**

<a name="unix_timestamp" />

- ## **unix_timestamp**
  Returns input date time expression to unix epoch milliseconds
  ```SQL
  UNIX_TIMESTAMP(<date time expression>)
  ```
  ### *date time expression*
  Expression to return unix timestamp for. Is implicitly cast to **DateTime** (If type is **DateTimeOffset** no cast will be made)
  ### *return type*: **Long**

<a name="json-functions" />

## JSON functions

<a name="isjson" />

- ## **isjson**
  Returns true if input expression is a json string otherwise false
  ```SQL
  ISJSON(<expression>)
  ```
  ### *expression*
  Expression to check for json-ness. Is implicitly cast to **String**.
  NOTE! Scalar values are considered as valid JSON
  ### *return type*: **Boolean**

<a name="isjsonarray" />

- ## **isjsonarray**
  Returns true if input expression is a json array otherwise false
  ```SQL
  ISJSONARRAY(<expression>)
  ```
  ### *expression*
  Expression to check for json-array-ness. Is implicitly cast to **String**
  ### *return type*: **Boolean**

<a name="isjsonobject" />

- ## **isjsonobject**
  Returns true if input expression is a json object otherwise false
  ```SQL
  ISJSONOBJECT(<expression>)
  ```
  ### *expression*
  Expression to check for json-object-ness. Is implicitly cast to **String**
  ### *return type*: **Boolean**

<a name="json_value" />

- ## **json_value**
  Converts provided input json expression to a Payloadbuilder data type
  ```SQL
  JSON_VALUE(<json expression>)
  ```
  ### *json expression*
  Expression to transform into a Payloadbuilder value. Is implicitly cast to **String**
  NOTE! Supports all types of JSON. Objects, arrays, scalars
  ### *return type*: **Any**
  NOTE! Returns different data types depending on input that will be resolved during runtime.
  For example:
  ```SQL
  JSON_VALUE('[1, 2, 3]')
  ```
  Will return an **Array** wrapped in **Any** data type.

<a name="misc-functions" />

## Misc functions

<a name="array" />

- ## **array**
  Creates an **Array** of provided input expressions
  ```SQL
  ARRAYOF(<expression> [, <expression1> ... , <expressionN>])
  ```
  ### *expression*
  Expresson to be part of result array
  ### *return type*: **Array**

<a name="cast" />

- ## **cast**
  Casts expression to data type
  ```SQL
  CAST(<expression> AS <type>)
  ```
  ### *expression*
  Expression to cast
  ### *type*
  One of supported data types:
  - **String**
  - **Boolean**
  - **Int**
  - **Long**
  - **Decimal**
  - **Float**
  - **Double**
  - **DateTime**
  - **DateTimeOffset**
  - **Array**
  ### *return type*: Target type

<a name="coalesce" />

- ## **coalesce**
  Returns the first non null argument expression
  ```SQL
  COALESCE(<expression> [, <expression1> ... , <expressionN>])
  ```
  ### *expression*
  Expressions to check for null ness
  ### *return type*: The type with highest precedence of input expressions

<a name="contains" />

- ## **contains**
  Returns true if input expression contains search expression otherwise false
  ```SQL
  CONTAINS(<expression>, <search expression>)
  ```
  ### *expression*
  Expression to search.
  NOTE! If type is **Array** then it's elements are searched otherwise an equals check is made to determine result.
  ### *search expression*
  Expression to search for
  ### *return type*: **Boolean**

<a name="distinct" />

- ## **distinct**
  Returns distinct values from input expression
  ```SQL
  DISTINCT(<expression>)
  ```
  ### *expression*
  Expression to return distinct values from.
  NOTE! If type is **Array** then it's elements are returned distinct all other types are returned as is.
  ### *return type*: the same type as input

<a name="greatest" />

- ## **greatest**
  Return the maximum value among input expressions
  ```SQL
  GREATEST(<expression1>, <expression2> [, <expression3> ... , <expressionN>])
  ```
  ### *expression*
  Input expression to be used in maximum check
  NOTE! All inputs are implicitly cast to the type with the highest precedence among input.
  ### *return type*
  Input with highest precedence

<a name="hash" />

- ## **hash**
  Hashes input expressions
  ```SQL
  HASH(<expression1>, ... , <expressionN>)
  ```
  ### *expression*
  Expression to include in resulting hash
  ### *return type*: **Integer**

<a name="isnull" />

- ## **isnull**
  Checks if first argument is null, if so returns second argument else returns first argument
  ```SQL
  ISNULL(<expression1>, <expression2>)
  ```
  ### *expression1*
  Expression to check for null
  ### *expression2*
  Expression to return if first expression was null
  ### *return type*: Type of the arguments with the highest precedence

<a name="least" />

- ## **least**
  Return the minimum value among input expressions
  ```SQL
  LEAST(<expression1>, <expression2> [, <expression3> ... , <expressionN>])
  ```
  ### *expression*
  Input expression to be used in minimum check
  NOTE! All inputs are implicitly cast to the type with the highest precedence among input.
  ### *return type*
  Input with highest precedence

<a name="object" />

- ## **object**
   Creates an object of provided arguments. Function requires an even amount of arguments or zero.
   ```SQL
   OBJECT(<string literal expression>, <value expression> [, <string literal expression>, <value expression>])
   ```
   ### *string literal expression*
   A string literal denoting the key of next value expression. NOTE! This must be a string literal and cannot be computed in any form.
   ### *value expression*
   Value expression for previous key
   ### *return type*: **Object**
   ### Example
   ```SQL
   OBJECT('key', 1234, 'key2', 4567)
   ```
   Will return an object like:
   ```JSON
   {
      "key": 1234,
      "key2": 4567
   }
   ```

<a name="randomint" />

- ## **randomint**
  Returns a random integer from input bound
  ```SQL
  RANDOMINT(<bound expression>)
  ```
  ### *bound expression*
  Integer expression to be used as bound for random
  ### *return type*: **Int**

<a name="regexp_like" />

- ## **regexp_like**
  Matches input expression with a regular expression, returns true if match otherwise false
  ```SQL
  REGEXP_LIKE(<expression>, <regexp expression>)
  ```
  ### *expression*
  Expression to check with regular expression. Is implicitly cast to **String**
  ### *regexp expression*
  String expression with regular expression to use
  ### *return type*: **Boolean**

<a name="regexp_match" />

- ## **regexp_match**
  Matches input expression with a regular expression, returns matched groups
  ```SQL
  REGEXP_MATCH(<expression>, <regexp expression>)
  ```
  ### *expression*
  Expression to check with regular expression. Is implicitly cast to **String**
  ### *regexp expression*
  String expression with regular expression to use.
  All matching match groups in regular expression is returned
  Ie.
  ```SQL
  REGEXP_MATCH('123-abc-456', '([0-9][0-9][0-9])')
  ```
  Will return: `[123, 456]`
  ### *return type*: **Array** of **String**

<a name="typeof" />

- ## **typeof**
  Returns a string represenation of the input type expression
  ```SQL
  TYPEOF(<expression>)
  ```
  ### *expression*
  Expression to check type for
  NOTE! If input type is **Any** it's actual JDK type class is returned
  ### *return type*: **String**

<a name="toarray" />

- ## **toarray**
  Converts input to type **Array**
  ```SQL
  TOARRAY(<expression>)
  ```
  ### *expression*
  Expression to convert to **Array**
  ### *return type*: **Array** of **Any**
  NOTE! Is the same as using a Cast expression
  ```SQL
  CAST(<expression> AS ARRAY)
  ```

<a name="totable" />

- ## **totable**
  Converts input to type **Table**
  ```SQL
  TOTABLE(<expression>)
  ```
  ### *expression*
  Expression to convert to **Table**
  Currently supported inputs:
  - **Object** which is transformed into a single row table.
  - **Array** where containng elements are `java.lang.Map`'s
  - **Array** with mixed values will be transformed into a single column (Value) table
  ### *return type*: **Table**
  ### Example
  Transforming a classic json array of maps into a table can be done by using following:
  ```SQL
  SELECT *
  FROM (TOTABLE(JSON_VALUE('[ { "key": 123 }, { "key": 456 } ]'))) x
  ```
  Will yield the following result:
  ```
  key
  ---
  123
  456
  ```

<a name="base64_encode" />

- ## **base64_encode**
  Encodes a string to it's base64 representation
  ```SQL
  BASE64_ENCODE(<expression>)
  ```
  ### *expression*
  Expression to encode to base64 representation. NOTE! Will be implicitly casted to **String**
  ### *return type*: **String**

<a name="base64_decode" />

- ## **base64_decode**
  Decodes input base64 represented string to bytes
  ```SQL
  BASE64_DECODE(<expression>)
  ```
  ### *expression*
  Base64 expression to decode to bytes.
  ### *return type*: byte[] wrapped in **Any**
  NOTE! If value is a UTF-8 encoded string the resulting bytes value can be casted to a **String**.

<a name="lambda-functions" />

## Lambda functions
Lambda functions operate depending on it's input. Folowing list describes what lambda variable inside lambda expression will be bound to regarding the input:
- **Table** => **Object**
- **Array**> => The arrays sub type
- **Any** => Runtime check of underlying value. If **Table**/**Array** it's values will be applied regarding previous rules
- All other types are passed as is

Payloadbuilder can chain function calls and hence making the writing more fluent. This works by adding the dereference expression as the first argument to the function.
Ie.
```SQL
ALL(<expression>, <predicate lambda expression>)
```
is eqvivalent to:
```SQL
<expression>.ALL(<predicate lambda expression>)
```
And multiple calls can be chained together like
```SQL
<array expression>
  .FILTER(<filter predicate lambda expression>)
  .MAP(<mapping lambda expression>)
```
... which is eqvivalent to the formal syntax:
```SQL
MAP(FILTER(<array expression>, <filter predicate lambda expression>), <mapping lambda expression>)
```

<a name="all" />

- ## **all**
  Returns true if predicate evaluates to true for **all** input elements
  ```SQL
  ALL(<expression>, <predicate lambda expression>)
  ```
  ### *expression*
  Expression to apply predicate on
  ### *predicate lambda expression*
  Lambda expression that expects a **Boolean** result
  ### *return type*: **Boolean**
  NOTE! Returns null when predicate evalautes to null
  NOTE! Returns **true** if there are no elements

<a name="any" />

- ## **any**
  Returns true if predicate evaluates to true for **any** input elements
  ```SQL
  ANY(<expression>, <predicate lambda expression>)
  ```
  ### *expression*
  Expression to apply predicate on
  ### *predicate lambda expression*
  Lambda expression that expects a **Boolean** result
  ### *return type*: **Boolean**
  NOTE! Returns null when predicate evalautes to null
  NOTE! Returns **false** if there are no elements

<a name="filter" />

- ## **filter**
  Filters input expression returning only matching elements
  ```SQL
  FILTER(<expression>, <predicate lambda expression>)
  ```
  ### *expression*
  Expression to apply predicate on
  ### *predicate lambda expression*
  Lambda expression that expects a **Boolean** result
  ### *return type*: Input type

<a name="flatmap" />

- ## **flatmap**
  Flat maps input expression, maps all input elements regarding lamda expression and if result is an **Array** it will be flattened
  ```SQL
  FLATMAP(<expression>, <mapping lambda expression>)
  ```
  ### *expression*
  Expression to apply the mapping expression on
  ### *mapping lambda expression*
  Lambda expression to apply on elements in input.
  ### *return type*
  If input is of **Table**/**Array** types the result will be an **Array** of the lambda expression type else result will be the lamba expression type.
  ### Example
  ```SQL
  ARRAY(1,2,ARRAY(3,4),5).FLATMAP(x -> x)
  ```
  Will yeild the following result:
  ```JSON
  [1, 2, 3, 4, 5]
  ```

<a name="map" />

- ## **map**
  Maps input expression with provided lambda expression
  ```SQL
  MAP(<expression>, <mapping lambda expression>)
  ```
  ### *expression*
  Expression to apply the mapping expression to
  ### *mapping lambda expression*
  Lambda expression to apply on elements in input.
  ### *return type*
  If input is of **Table**/**Array** types the result will be an **Array** of the lambda expression type else result will be the lamba expression type.

<a name="none" />

- ## **none**
  Returns true if predicate evaluates to false for **all** input elements
  ```SQL
  NONE(<expression>, <predicate lambda expression>)
  ```
  ### *expression*
  Expression to apply predicate on
  ### *predicate lambda expression*
  Lambda expression that expects a **Boolean** result
  ### *return type*: **Boolean**
  NOTE! Returns null when predicate evalautes to null
  NOTE! Returns **true** if there are no elements

<a name="aggregate-functions" />

## Aggregate functions
Since Payloadbuilder has an **Array** datatype some aggregate functions can operate in scalar mode aswell as in aggregate mode (GROUP BY).
These can be combined with lambda functions like:
```SQL
tbl.map(x -> x.value).sum()
```
This will return the sum of the mapped values provided by the map lambda function.
NOTE! Input types that is not **Array** or **Table** are returned as is since there are nothing to aggregate.

- ## **avg**
  See <a href="#aggregate-avg">avg</a>
- ## **count**
  See <a href="#aggregate-count">count</a>
- ## **max**
  See <a href="#aggregate-max">max</a>
- ## **min**
  See <a href="#aggregate-min">min</a>
- ## **sum**
  See <a href="#aggregate-sum">sum</a>

<a name="aggregate" />

# Aggregate functions

<a name="aggregate-array" />

- ## **array**
  Transforms the group rows into an **Array** using argument expressions
  See <a href="#array">Array</a>

<a name="aggregate-avg" />

- ## **avg**
  Returns the average value from input expression in each group
  ```SQL
  AVG(<expression>)
  ```
  ### *expression*
  Expression to be applied on each row in group
  ### *return type*: Same type as input expression

<a name="aggregate-count" />

- ## **count**
  Counts the number of rows in each group
  ```SQL
  COUNT(* | <expression>)
  ```
  ### *expression*
  Expression to be applied on each row in group. All non null values are counted. Asterisk count will count all rows no matter null
  ### *return type*: **Int**

<a name="aggregate-max" />

- ## **max**
  Returns the maximum value from input expression in each group
  ```SQL
  MAX(<expression>)
  ```
  ### *expression*
  Expression to be applied on each row in group
  ### *return type*: Same type as input expression

<a name="aggregate-min" />

- ## **min**
  Returns the minimum value from input expression in each group
  ```SQL
  MIN(<expression>)
  ```
  ### *expression*
  Expression to be applied on each row in group
  ### *return type*: Same type as input expression

<a name="aggregate-object" />

- ## **object**
  Transforms the group rows into an **Object** using input expressions
  See <a href="#object">Object</a>
  ### *expression*
  Expression to include in object
  ### *return type*: **Objet**

<a name="aggregate-object_array" />

- ## **object_array**
  Transforms the group rows into an **Array** of **Object**'s using input expressions
  ```SQL
  OBJECT_ARRAY(<expression1>, .... , <expressionN>)
  ```
  ### *expression*
  Expression to include in object array
  ### *return type*: **Array**

<a name="aggregate-sum" />

- ## **sum**
  Returns the sum from input expression applied to each row in group
  ```SQL
  SUM(<expression>)
  ```
  ### *expression*
  Expression to be applied on each row in group
  ### *return type*: Same type as input expression

<a name="string_agg" />

- ## **string_agg**
  Returns a concated string from input expression applied to each row in group
  ```SQL
  STRING_AGG(<expression>, <delimiter_expression>)
  ```
  ### *expression*
  Expression to be applied on each row in group. NOTE! Will be implicitly casted to string
  ### *delimiter_expression*
  Delimiter to be applied between each value in *expression*
  ### *return type*: **String**
  NOTE! This function can be used in a non aggregated context, for example to aggregate **Array** values.

<a name="table-valued" />

# Table valued functions

<a name="table-opencsv" />

- ## **opencsv**
  Creates a table source from a CSV String expression
  ```SQL
  SELECT *
  FROM opencsv(<string expression>) x
  WITH
  (
    columnSeparator =',',
    columnHeaders = 'col1,col2'
  )
  ```

  ### *string expression*
  String expression with CSV contents. Note! A `java.io.Reader` / `java.io.InputStream` can be passed as an `Any` expression to stream large contents. See [Filesystem Catalog contents function](https://github.com/kuseman/payloadbuilder/wiki/CatalogFilesystem#functions).

  ### Table Options
  - *columnSeparator* A string expression with a character that acts as the column separator for headers and rows. Defaults to `,`
  - *columnHeaders* A character separated string expression with headers. Note! Should use the same separator as *columnSeparator* option.

  ### Result Schema
  - Schema will be all **String** columns with the names present in the header row or *columnHeaders* option.

  ### Example

  Select CSV with headers on first row
  ```SQL
  SELECT *
  FROM opencsv(
  'col1,col2
  key1,key2') x
  ```
  ```JSON
  [ {
  "col1" : "key1",
  "col2" : "key2"
  } ]
  ```

  Select CSV columnHeaders option
  ```SQL
  SELECT *
  FROM opencsv(
  'key1;key2
  value1;value2') x
  WITH (columnSeparator = ';', columnHeaders ='col1;col2')
  ```
  ```JSON
  [ {
  "col1" : "key1",
  "col2" : "key2"
  }, {
  "col1" : "value1",
  "col2" : "value2"
  } ]
  ```

<a name="table-openjson" />

- ## **openjson**
  Creates a table source from a JSON String expression
  ```SQL
  SELECT *
  FROM openjson(<string expression>) x
  WITH
  (
    jsonPath ='/path/to/rows',
    unpivot = 'values' | 'entries' | 'keyvalue',
    unpivotKey = 'Key'
  )
  ```
  ### *string expression*
  String expression with JSON contents. Note! A `java.io.Reader` / `java.io.InputStream` can be passed as an `Any` expression to stream large contents. See [Filesystem Catalog contents function](https://github.com/kuseman/payloadbuilder/wiki/CatalogFilesystem#functions)

  ### Table Options
  - *jsonPath* A string expression with a path (slash delimited) in the json from where to build rows. Note! This is NOT regular JsonPath but rather a very primitive variant that digs down through JSON objects until destination is found.
  - *unpivot* (since 1.18.0) A string expression that turns each field of the target JSON Object into a row. Useful when the object's keys are data (ids, order numbers, dates) rather than field names, which otherwise results in one wide row with one column per key. Applies to the object at the root, or at *jsonPath* when set. Valid values (case insensitive):
    - `values` One row per value. Object values are expanded into columns. The keys are dropped. Same result as if the object was an array of its values.
    - `entries` Like `values` but with a key column first.
    - `keyvalue` Two columns, the key column and *Value*, where *Value* is the whole value in one cell (like MSSQL `OPENJSON` without a `WITH` clause).

    When the target is a JSON Array the key is the item's 0-based index, and `values` gives the same result as no *unpivot*. When the target is a scalar the key is null. Only the first root JSON value is unpivoted; in a stream of several JSON documents in a row the rest are skipped.
  - *unpivotKey* (since 1.18.0) Name of the key column, default *Key*. Only allowed with *unpivot* `entries` or `keyvalue`, and cannot be *Value*.

  ### Result Schema
  - Schema will be all **Any** columns with the names found in target json. A JSON Object will be transformed into a row a JSON Array will be transformed into multiple rows. If a pointer targets an array with mixed types and not all JSON Objects a single column named *Value* will be present with all values found.
  - With *unpivot* the fields of the target object are treated like array items: the columns are the union of the values' fields (so a batch where all values are empty objects has no value columns). If not all values are JSON Objects a single *Value* column is used. With `entries` and `keyvalue` the key column comes first. In `entries`, a field with the same name as the key column (ignoring case) is hidden; use *unpivotKey* to see both.
  - NOTE! Columns are calculated per batch, so with differently shaped values two batches of the same result can have different columns.

  ### Example

  Select non structed values. One row with each value.
  ```SQL
  SELECT *
  FROM openjson('[1,true,null,{"key":"value"}]') x
  ```
  ```JSON
  [ {
    "Value" : 1
  }, {
    "Value" : true
  }, {
    "Value" : null
  }, {
    "Value" : {
      "key" : "value"
    }
  } ]
  ```

  Selecting a JSON Object
  ```SQL
  SELECT *
  FROM openjson('{"col1":"value", "col2": 1234}')
  ```
  ```JSON
  [ {
  "col1" : "value",
  "col2" : 1234
  } ]
  ```

  Selecting a JSON Array of Objects. NOTE! Each batch will contain the union of columns found hence null in col3 on first row.
  ```SQL
  SELECT *
  FROM openjson('[{"col1":"value", "col2": 1234}, {"col2":"foo bar", "col3": 9876}]')
  ```
  ```JSON
  [ {
  "col1" : "value",
  "col2" : 1234,
  "col3" : null
  }, {
  "col1" : null,
  "col2" : "foo bar",
  "col3" : 9876
  } ]
  ```

  Using jsonPath table option
  ```SQL
  SELECT *
  FROM openjson('{ "hits": { "hits": [ { "key": 123 }, { "key2": 456 } ] } }')
  WITH ( jsonPath = '/hits/hits' )
  ```
  ```JSON
  [ {
  "key" : 123,
  "key2" : null
  }, {
  "key" : null,
  "key2" : 456
  } ]
  ```

  Unpivot an object keyed by data. Without *unpivot* this would be one row with the columns *1000-01* and *1000-02*.
  ```SQL
  SELECT *
  FROM openjson('{ "1000-01": { "status": "shipped", "amount": 10 }, "1000-02": { "status": "open", "amount": 20 } }')
  WITH ( unpivot = 'values' )
  ```
  ```JSON
  [ {
  "status" : "shipped",
  "amount" : 10
  }, {
  "status" : "open",
  "amount" : 20
  } ]
  ```

  Include the keys with a custom key column name
  ```SQL
  SELECT *
  FROM openjson('{ "orders": { "1000-01": { "status": "shipped" }, "1000-02": { "status": "open" } } }')
  WITH ( jsonPath = '/orders', unpivot = 'entries', unpivotKey = 'orderNo' )
  ```
  ```JSON
  [ {
  "orderNo" : "1000-01",
  "status" : "shipped"
  }, {
  "orderNo" : "1000-02",
  "status" : "open"
  } ]
  ```

  Keep each value whole in a single cell
  ```SQL
  SELECT *
  FROM openjson('{ "1000-01": { "status": "shipped" }, "1000-02": { "status": "open" } }')
  WITH ( unpivot = 'keyvalue' )
  ```
  ```JSON
  [ {
  "Key" : "1000-01",
  "Value" : { "status" : "shipped" }
  }, {
  "Key" : "1000-02",
  "Value" : { "status" : "open" }
  } ]
  ```

<a name="table-openxml" />

- ## **openxml**
  Creates a table source from an XML String expression
  ```SQL
  SELECT *
  FROM openxml(<string expression>) x
  WITH
  (
    xmlPath = '/path/to/rows',
    xmlColumns = 'column1,column2'
  )
  ```
  ### *string expression*
  String expression with XML contents. Note! A `java.io.Reader` / `java.io.InputStream` can be passed as an `Any` expression to stream large contents. See [Filesystem Catalog contents function](https://github.com/kuseman/payloadbuilder/wiki/CatalogFilesystem#functions)

  ### Table Options
  - *xmlPath* A string expression with a path (slash delimited) in the XML from where to build rows. Note! This is NOT regular XmlPath but rather a very primitive variant that digs down through XML elements until destination is found.
  - *xmlColumns* A comma separated string expression with element names to fetch this to limit amount of data to read.

  ### Result Schema
  - Schema will be all **Any** columns with the names found in target XML. Nested XML in elements found in path will be included as a whole in the resulting table. If option xmlColumns is used those will be the schema columns. XML attributes will be transformed into columns prefixed with it's element name. If multiple values is encountered with the same element name the value will be transformed into an **Array**

  ### Example

  Selecting XML
  ```SQL
  SELECT *
  FROM openxml(
  '
  <rows>
    <row>
      <col1 locale="sv_SE">foo</col1>
      <col2>hello</col2>
    </row>
    <row>
      <col1>bar</col1>
      <col2>world</col2>
      <col3>1337</col3>
    </row>
  </rows>
  ')
  WITH ( xmlPath = '/rows/row' )
  ```
  ```JSON
  [ {
  "col1" : "foo",
  "col1_locale" : "sv_SE",
  "col2" : "hello",
  "col3" : null
  }, {
  "col1" : "bar",
  "col1_locale" : null,
  "col2" : "world",
  "col3" : "1337"
  } ]

  ```

  Selecting XML with nested xml
  ```SQL
  SELECT *
  FROM openxml(
  '
  <rows>
    <row>
      <col1>foo</col1>
      <col2>hello</col2>
      <values>
        <value>1</value>
        <value>2</value>
        <value>3</value>
        <value>4</value>
      </values>
    </row>
    <row>
      <col1>bar</col1>
      <col2>world</col2>
      <col3>1337</col3>
    </row>
  </rows>
  ')
  WITH ( xmlPath = '/rows/row' )
  ```
  ```JSON
  [ {
  "col1" : "foo",
  "col2" : "hello",
  "values" : "<values><value>1</value><value>2</value><value>3</value><value>4</value></values>",
  "col3" : null
  }, {
  "col1" : "bar",
  "col2" : "world",
  "values" : null,
  "col3" : "1337"
  } ]
  ```

  Selecting XML with multiple values
  ```SQL
  SELECT *
  FROM openxml(
  '
  <rows>
    <row>
      <col1>foo</col1>
      <value>1</value>
      <value>2</value>
      <value>3</value>
      <value>4</value>
    </row>
    <row>
      <col1>bar</col1>
      <value>30</value>
      <value>40</value>
    </row>
  </rows>
  ')
  WITH ( xmlPath = '/rows/row' )
  ```
  ```JSON
  [ {
  "col1" : "foo",
  "value" : [ "1", "2", "3", "4" ]
  }, {
  "col1" : "bar",
  "value" : [ "30", "40" ]
  } ]
  ```

<a name="table-range" />

- ## **range**
  Creates a table source from a range of integers
  ```SQL
  SELECT *
  FROM range(<to/from expression> [, <to expression> ]) x
  ```
  ### *to/from expression*
  Integer expression to specify to or from depending on 1 or 2 arguments provided. If 1 argument provided this specifies to and from defaults to 0
  ### *to expression*
  Integer expression to specify to.

  ### Result Schema
  - **Value** Integer with range value

<a name="table-string_split" />

- ## **string_split**
  Splits input expression into strings thats is returned as a table source
  ```SQL
  SELECT *
  FROM STRING_SPLIT(<expression>, <delimiter expression>)
  ```
  ### *expression*
  Expression to split. Is implicitly cast to **String**
  ### *delimiter expression*
  Expression to use as a split delimiter. Is implicitly cast to **String**

  ### Result Schema
  - **Value** String value
  - **Ordinal** Integer value of the ordinal of current splitted value.

<a name="operator" />

# Operator functions
Operator functions are functions that are used in a **FOR**-clause and who's purpose is to transform a whole input to a scalar value.

Ie.
```sql
SELECT *
FROM table
FOR object_array
```

<a name="operator-array" />

- ## **array**
  Transforms input into an array **Array**
  See <a href="#array">array</a>

<a name="operator-object" />

- ## **object**
  Transforms input into an **Object**
  See <a href="#object">object</a>

<a name="operator-object_array" />

- ## **object_array**
  Transforms input into an object array **Array** of **Object**'s
