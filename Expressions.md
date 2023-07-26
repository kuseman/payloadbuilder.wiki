## Contents
1. <a href="#data-types">Data types</a>
    - <a href="#precedence">Precedence</a>
2. <a href="#expressions">Expressions</a>
    - <a href="#columnreference">Column reference</a>
    - <a href="#arithmetic">Arithmetic</a>
    - <a href="#logical">Logical</a>
    - <a href="#subscript">Subscript</a>
    - <a href="#case">Case</a>

<a name="data-types" />

## Data types
- **Any**  
  An arbitrary object (represented as a JDK Object). This is the value that is used when having an schema less query where types are not known during compile time. This is also the data type that has the lowest precedence.
- **String**  
  An UTF8 String. Is backed by a UTF8 byte array.
- **Boolean**  
  A boolean value that can be either true or false backed by JDK primitive boolean.
- **Int**  
  An integer value backed by JDK primitive int.
- **Long**  
  A big integer value backed by JDK primitive long.
- **Decimal**  
  A decimal value backed by JDK BigDecimal
- **Float**  
  A floating point value backed by JDK primitive float.
- **Double**  
  A double precision floating point value backed by JDK primitive double.
- **DateTime**  
  A date and time value represented by a JDK long pointing at en epoch millisecond
- **DateTimeOffset**  
  A date and time value with a time zone represented by a JDK long pointing at en epoch millisecond plus a JDK ZoneId value
- **Object**  
  A complex type consiting of a Schema with columns along with a single value for each column.
- **Array**  
  A complex type of multiple values of the same type.
- **Table**    
A complex value consisting of a Schema with columns and a list of rows  

<a name="precedence" />  

### Precedence  
When performing operations where more than one expression are participaiting the resulting data type is determined by using the one with the **highest** precedence. That means that the ones with lower precedence will be implicitly promoted to the higher type. The precedence order of data types are the order of the bullet list above.

Taking this expression as an example:  
```SQL
1 + '20'
```
Since **Int** has higher precedence than a **String** the value `'20'` will be auto casted to an **Int**. If a cast cannot be performed a runtime exception will occur.

<a name="expressions" />  

## Expressions

All expressions evaluated in Payloadbuilder are evaluated from left to right and they have a resulting data type. There are unary and binary expressions.

<a name="columnreference" />  

### Column reference
Column references are specified as a dot separated qualifier. When having multiple parts the first part is usually an alias referencing a table source but can also mean a dereference chain to a complex type in the uderlaying value.

Referencing a column in a table source:
```SQL
SELECT a.column
FROM table a
```  
Dereference a value in a column in a table source. Here **column** is a value of type **Object** and we are dereferencing **subKey** from that object.
```SQL
SELECT a.column.subkey
FROM table a
```  

<a name="arithmetic" />  

### Arithmetic

Arithmetic expressions (both binary and unary) operates on numeric types (**Int**, **Long**, **Float**, **Decimal**, **Double**). A special case is for addition in combination with **String**'s which simply concatenates the values. If either side is null, result will be **null**.

<a name="logical" />  

### Logical

Logical expressions operates on **Boolean** values. 