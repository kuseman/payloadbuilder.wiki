## Http

Catalog that transforms HTTP requests into table sources.

### Table Qualified Name

The qualified name must be of size 1 and acts as the endpoint to call if the qualifier starts with `http` else the qualifier is treated as a catalog property, this to enable dynamic endpoints since the qualifiers is not expressions.

Ie.

```sql
select *
from http#"http://path.to/endpoint" x
```

or

```sql
use http.endpoint = 'http://path.to/endpoint' -- this one can be set by Java code to enable configurable endpoints
select *
from http#endpoint x
```

The http requests can be modifed by specifying a set of table source options.

| Option | Description | Example |
|:-----|:------------|:--------|
| header."header name"| Provides Http headers to the request. Each option where the first qualified part equals `header` is added as a Http request header | header."Content-Type" = 'application/json' |
| method | Specifies which Http method that should be used (case insensitive), ie. get/post/put/patch/delete. Default: get | method = 'POST'
| querypattern | Appends a dynamic/evaluated part to the query of the request. Placeholders can be added here that will hint to the framework that a column is available as predicate/index. Placeholder values are URL encoded. | querypattern = '/api/v1/ids/{{id}}'<br/>  This will enable column `id` to be used as a predicate or indexed column
| bodypattern | Body to send in request. See querypattern for placeholder description. Placeholder values are encoded according to the `Content-Type` header (JSON escaped for `application/json`, otherwise as is). If no `Content-Type` header is specified `application/json` is used. | bodypattern = \`{ "filter": { "countryCode": "${@countryCode}", "ids":[ {{id}} ] } }\` <br/>This will enable column `id` to be used as a predicate or indexed column
| failonnon200 | Should request cause en exception on non 200 response (or a failed request, ie. connection refused) or not. If false then a 0 rows result will be returned. Defaults to: true | failonnon200 = true
| connecttimeout | Connect timeout in milliseconds. Defaults to: 1500 | connecttimeout = 5000
| receivetimeout | Receive (response) timeout in milliseconds. Defaults to: 15000 | receivetimeout = 60000
| printheaders | Print the response headers to the session output (same as PRINT statements). Useful when debugging. Defaults to: false | printheaders = true
| trustcertificate | Trust all server certificates and skip host name verification. Useful when calling HTTPS endpoints with self signed/unknown certificates (ie. `PKIX path building failed`). Can also be set for all requests of a catalog alias with a catalog property, see below. Table option takes precedence over catalog property. Defaults to: false<br/>**NOTE! This disables certificate validation, only use against trusted hosts.** | trustcertificate = true

**NOTE! If placeholders are used then ALL placeholders in both query and body parts must be processed by either a predicate or an index else a Http datasource cannot be created.**

**NOTE! Placeholders must be present as values in payload else predicates (WHERE/JOIN) will be evaluated to false and no result will be returned from query.**

**NOTE! Only IN and EQUAL predicate types are supported.**

### Catalog Properties

| Property | Description | Example |
|:-----|:------------|:--------|
| trustCertificate | Same as table option `trustcertificate` but applies to all requests (table sources and `query` function) for the catalog alias | use http.trustCertificate = true

### Response

Depending on Accept/Content-Type headers in request/response the stream will be processed by core table valued functions.
 - application/json will be sent to **openjson** function
 - text/xml will be sent to **openxml** function
 - text/csv will be sent to **opencsv** function.
If non matches the response will be transformed into a single row with a body column and a headers column.

Table options are forwarded to core table functions such as xmlPath/jsonPath/unpivot etc. For example a JSON response that is an object keyed by ids can be returned as one row per id with `WITH (unpivot = 'entries')`, see [openjson](Functions#table-openjson).

### Mustache Templating

Patterns (queryPattern/bodyPattern) are parsed as mustache templates which means one can build complex POST bodies etc.
when joining/filtering.
A model is prepared depending on if predicates and/or index seek keys exists that looks like:
```json
{
  "key1": 123,
  "Key2": "abc",
  "@seekValues": [
     {
       "id": 1,
       "type": "def"
     },
     {
       "id": 2,
       "type": "ghj"
     }
  ]
}
```

Assuming we are building a query to an http endpoint that accepts a json-like query filter as POST
The previous model would be genered from a query like this:

```sql
from catalog#table y
inner join http#"http://path/to/api" x with
(
  method = 'POST',
  header."Content-Type" = 'application/json',
  bodypattern = `
    {
      "filter": {
         "key1": {{key1}},
         "key2": "{{key2}}",
         "_or_": [
           {{#@seekValues}}
           {
              "id": {{id}},
              "type": "{{type}}"
           }
           {{#iterHasNext}},{{/iterHasNext}}
           {{/seekValues}}
         ]
      }
    }   
  `
)
  ON x.key1 = 123           (Predicate)
  AND x.key2 = 'abc'        (Predicate)
  AND x.id = y.id           (Index key)
  AND x.type = y.type       (Index key)
```

And the http request would look like the following (for the first batch):
```
POST http://path/to/api
Content-Type: application/json

{
  "filter": {
    "key1": 123,
    "key2": "abc",
    "_or_": [
      {
        "id": 1,
        "type": "def"
      },
      {
        "id": 2,
        "type": "ghj"
      }
    ]
  }
}  
```
A set of custom mustache functions are available

| Name            | Description | Example |
|:----------------|:--------------|:---------------------------------------------------|
| iterHasNext     | A marker inserted in sequences to tell if there are more elements coming, this to overcome hurdle with commas in json etc. | {{#iterHasNext}},{{/iterHasNext}} |
| toJsonArray    | Extension to a field that turns the value into a JSON array with escaping etc. Note! Function inserts brackets. | "values": {{field#toJsonArray}} |
| Join    | Extension to a field that joins it's values if the value is a sequence. Default delimiter is a comma but can be specified with a colon and delimiter. | {{field#Join}}  {{field#join:;}} |

### Examples

#### Predicate

```sql
SET @customer = 'tenant-xyz' -- Can be provided by code

SELECT *
FROM http#"http://path.to.endpoint/api/v1" x
WITH
(
  method = 'GET',
  header."Accept" = 'application/json',
  header."x-tenant" = @customer,
  querypattern = '/products/{{productId}}'
)
WHERE x.productId IN ('product-010203', 'product-405060')
```

This will send a GET request like this:
```
GET http://path.to.endpoint/v1/api/products/product-010203,product-405060
Accept: application/json
x-tenant: tenant-xyz
```

#### Index


```sql
use http.orderservice = 'http://orderservice.svc.int.company/api'

SELECT *
FROM jdbc#query('
select orderId
from order
where createdAt > DATEADD(HOUR, -5, GETUTCDATE())
') order
INNER JOIN http#orderservice orderSummary
WITH
(
  method = 'POST',
  header."Content-Type" = 'application/json',
  header."Accept" = 'application/json',
  querypattern = '/orderSummary',
  bodypattern = '
  {
    "query": {
      "orderIds": [{{orderId}}]
    }
  }'
)
  ON orderSummary.orderId = order.orderId
```

This will send a POST request for each batch like this:
```
POST http://orderservice.svc.int.company/api/orderSummary
Accept: application/json
Content-Type: application/json

{
  "query": {
    "orderIds": [100,200,300,400]
  }
}

```

### Functions

| Name            | Type          | Description                                        | Arguments                     | Example |
|:----------------|:--------------|:---------------------------------------------------|:------------------------------|---------|
| query | Table | Performs a HTTP query. As with table sources this function takes a set of options to customize Http request. <br/> - **header."header-name"** See previous section <br/> - **method** See previous section <br/> - **body** Sets body to send <br/> - **failonnon200** See previous section <br/> - **connecttimeout** See previous section <br/> - **receivetimeout** See previous section <br/> - **printheaders** See previous section <br/> - **trustcertificate** See previous section <br/><br/>NOTE! `body` is sent as is, no mustache templating is applied. Use expressions/template strings to build dynamic bodies. | endpoint (string) | select * <br/>from http#query(\'http://path.to.endpoint/') x <br/> WITH<br/>(<br/>header."Accept" = 'application/json'<br/>)
