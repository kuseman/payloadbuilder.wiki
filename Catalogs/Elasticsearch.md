## Elasticsearch

Catalog that provides access to elasticsearch.

### Catalog Properties

| Name          |  Description              |
|:------------- |:--------------------------|
| endpoint      | (string) Endpoint to elasticsearch |
| index         | (string) Index in elasticsearch    |
| type          | (string) Type in index             |
| cache.mappings.ttl | (integer) Cache TTL for mappings. To avoid excessive queries against ES for mappings etc. that is needed to properly utilize indices, predicate push downs, order by's etc. that information is put to PLB's GENERIC cache. Defaults to 60 minutes. |


### Table Qualified Name

| Parts | Description                                                           | Example                                                                                       |
|-------|-----------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| 1     | Type<br/> Expected catalog properties: <b>endpoint</b>, <b>index</b>  | use es.endpont = 'http://localhost:9200'<br/>use.es.index = 'myIndex'<br/> select * from type |
| 2     | Index, Type<br/> Expected catalog properties: <b>endpoint</b>         | use es.endpont = 'http://localhost:9200'<br/> select * from myIndex.type                      |
| 3     | Endpoint, Index, Type                                                 | select * from "http://localhost:9200".myIndex.type                                            |
| ...   | Not supported                                                         |                                                                                               |

NOTE! For ES versions where type is not longer present the qualified name **_doc** is used.

### Functions

| Name            | Type          | Description                                        | Arguments                     | Example |
|:----------------|:--------------|:---------------------------------------------------|:------------------------------|---------|
| mustachecompile | Scalar        | Compiles provided mustasch template with arguments | template (Sting), model (Map) |         |
| rendertemplate  | Scalar        | Render provided mustasch template with arguments   | template (Sting), model (Map) |         |
| search          | Table         | Queries Elasticsearch with a nativ query           | **Named arguments:**<br/> endpoint (String) (Optional if provided in catalog properties <br/>index (String) (Optional if provided in catalog properties <br/>type (String) <br/>body (String) Mutual exclusive with template <br/>template (String) Mutual exclusive with body <br/>scroll (Boolean)<br/>params (Map) Model provided to template| use es.endpoint = 'http://localhost:9200'<br/>use es.index='myIndex'<br/><br/>select *<br/>from es#search(<br/>body: '{ "filter": { "match_all": {} }',<br/>scroll: true<br/>) |
|match|Scalar|Function that utilizes ES match operator as a predicate. NOTE! Only applicable in query predicates for ES catalog tables.|matchFields (Qualified name or String with comma separated field names. If multiple fields are used then a multi_match query is used.)<br/>field(s) (String), query (String)|select *<br/>from es#_doc<br/>where match(name, 'some phrase')<br/><br/>select *<br/>from es#_doc<br/>where es#match('name,message', 'some phrase')|
|query|Scalar|Function that utilizes ES query_string operator as a predicate. NOTE! Only applicable in query predicates for ES catalog tables.|query (String)<br/>|select *<br/>from es#_doc<br/>where es#query('type:log AND severity:200')|
|cat|Table|Function that exposes elastic search cat-api as a table|optional endpoint (String), catspec (String)|select * from es#cat('nodes?s=name:desc')|

### Misc

LIKE operator is pushed down as a Elastic WILDCARD query
