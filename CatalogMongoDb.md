# CatalogMongoDb

## MongoDB

Catalog that provides read-only access to MongoDB. Supports full table scans, index seeks (`_id` and single-field secondary indexes), predicate/sort/projection pushdown, and two escape hatches for anything the read path can't express: the `aggregate` table function (raw aggregation pipelines) and the `runCommand` table function (raw server commands - the driver equivalent of mongosh's `db.runCommand(...)`, covering maintenance/administrative operations that aren't pipeline stages at all).

### Table Qualified Name

Tables are addressed as `<database>.<collection>`:

```sql
use mongo.connectionString = 'mongodb://localhost:27017'

select *
from mongo#mydb.mycollection
```

### Catalog Properties

| Name | Required | Description |
|------|----------|-------------|
| connectionString | Yes | MongoDB connection string (e.g. `mongodb://host1:27017,host2:27017/?replicaSet=rs0`). Does not include credentials. |
| authUsername | No | Username to authenticate with |
| authPassword | No | Password to authenticate with |
| authDatabase | No | Authentication database (defaults to `admin`) |
| cache.meta.ttl | No | Cache TTL in minutes for index metadata used for seeks/`sys#indices`/`sys#columns`. Defaults to 60 minutes. |

One `MongoClient` is cached per connection string + authentication identity and reused across queries. Idle clients (no query for 10 minutes) are automatically closed - this matters for connection strings that point at short lived environments, e.g. a docker container spun up for a test run.

### Columns / Schema

Collections are schema-less, so `select *` dynamically discovers columns from the documents actually returned - the reported column set can grow as new fields are encountered across batches, mirroring how the Elasticsearch catalog handles dynamic mappings.

Each column value is lazily converted from its underlying BSON representation on first access and cached per row, so predicates/sorts that only touch a few fields never pay to convert large/expensive ones that are never read.

BSON -> PLB type mapping:

| BSON type | PLB value |
|-----------|-----------|
| ObjectId | String (hex) |
| Decimal128 | Decimal |
| Date | DateTime |
| Binary | Any (byte[]) |
| Document | Object (dynamic map, navigable with dot notation) |
| Array | Array (dynamic, navigable with index/for-each) |
| everything else | passed through as-is |

The reverse conversion happens when evaluating predicate/seek values, e.g. a string compared against `_id` is converted to an `ObjectId` if it's a valid 24 char hex string.

### Predicate Pushdown

| Predicate | Pushed down as |
|-----------|-----------------|
| `=`, `!=`, `<`, `<=`, `>`, `>=` | `$eq`/`$ne`/`$lt`/`$lte`/`$gt`/`$gte` |
| `IN` / `NOT IN` | `$in` / `$nor: [{ $in: ... }]` |
| `LIKE` / `NOT LIKE` (no custom escape char) | `$regex` (SQL `%`/`_` wildcards translated to a regex) |
| `IS NULL` / `IS NOT NULL` | `{ field: null }` / `$nor: [{ field: null }]` (Mongo already treats a missing field the same as an explicit null, matching SQL semantics) |

Multi part column references (e.g. `address.city`) are pushed down using Mongo's native dot-path filter syntax.
Anything else (function calls, nested AND/OR) is left for the engine to apply after the scan.

### Sort / Projection Pushdown

`ORDER BY` is pushed down to a native `$sort` as long as every sort item is on a plain column with no explicit `NULLS FIRST/LAST` (Mongo's `$sort` has no null-ordering control) - all or none, same convention as the other catalogs here.

Requested columns (`select col1, col2 from ...`) are pushed down as a native projection document, so unneeded fields are never even sent over the wire.

### Index Seeks

- Every collection exposes a seekable index on `_id`.
- Single field secondary indexes (ascending/descending) are discovered via `listIndexes()` and also exposed as seekable.
- Compound indexes are discovered but **not** currently exposed as seek targets (a v1 limitation, mirroring the Elasticsearch catalog's own single-column-index restriction) - they're still visible via `sys#mongo.indices` for reference.

### System Tables

| Table | Description |
|-------|-------------|
| `sys#mongo.tables` | All `<database>.<collection>` pairs, excluding MongoDB's own `admin`/`local`/`config` databases |
| `sys#mongo.columns` | `_id` plus indexed fields per table, sourced from the same cached index metadata used for seeks. Deliberately **not** sampled from document bodies - that's unbounded cost against a realistically sized cluster |
| `sys#mongo.indices` | All indexes per table, including compound ones (informational only, see Index Seeks above) |
| `sys#mongo.functions` | Registered catalog functions |

### Functions

| Name | Type | Description | Arguments | Example |
|:-----|:-----|:------------|:----------|:--------|
| aggregate | Table | Runs a raw MongoDB aggregation pipeline against a collection. Deliberately unrestricted, including `$out`/`$merge`/`$currentOp` etc. - this is the intended escape hatch for anything the read path (scan/seek/predicate pushdown) can't express. What it's actually allowed to do server side is gated by the connected user's Mongo role, same as any other Mongo client. | database.collection (String)<br/>pipeline (String, JSON array) | select *<br/>from mongo#aggregate('mydb.mycollection', '[{"$match": {"active": true}}]') |
| runCommand | Table | Runs a raw MongoDB [server command](https://www.mongodb.com/docs/manual/reference/command/) against a database - the driver equivalent of mongosh's `db.runCommand(...)`. Complements `aggregate()`: most maintenance/administrative operations (`dbStats`, `serverStatus`, `currentOp`, `createIndexes`, `dropIndexes`, `collMod`, `compact`, `renameCollection`, ...) are server commands, not aggregation pipeline stages, and are only reachable this way. Returns the command's result document as a single row. Same unrestricted posture as `aggregate()` - gated only by the connected user's Mongo role. | database (String)<br/>command (String, JSON document) | select *<br/>from mongo#runCommand('mydb', '{"dbStats": 1}') |

### Examples

**Setup**
```sql
use mongo.connectionString = 'mongodb://localhost:27017'
```

**Scan with predicate/sort/projection pushdown**
```sql
select name, key
from mongo#mydb.mycollection
where key > 100
order by key desc
```

**Seek by primary key**
```sql
select *
from mongo#mydb.mycollection
where _id = '507f1f77bcf86cd799439011'
```

**Raw aggregation pipeline**
```sql
select *
from mongo#aggregate('mydb.mycollection', '[
  {"$match": {"active": true}},
  {"$group": {"_id": "$country", "count": {"$sum": 1}}}
]')
```

**Server command (mongosh `db.runCommand(...)` equivalent)**
```sql
-- mongosh: db.runCommand({dbStats: 1})
select *
from mongo#runCommand('mydb', '{"dbStats": 1}')
```

```sql
-- mongosh: db.serverStatus()  -- runs against the admin database
select *
from mongo#runCommand('admin', '{"serverStatus": 1}')
```

```sql
-- mongosh: db.currentOp()  -- runs against the admin database
select *
from mongo#runCommand('admin', '{"currentOp": 1}')
```

**Run a pipeline/command against every collection**

Both `aggregate()` and `runCommand()` operate on exactly one collection/database per call, so "for every collection" (the mongosh idiom `db.getCollectionNames().forEach(function(c) { ... })`) is expressed as a `cross apply` over `sys#mongo.tables` - the table function is invoked once per row, with `t.name` (already in `<database>.<collection>` form) fed straight in as the target:

```sql
-- mongosh: db.getCollectionNames().forEach(function(c) { print(c, db[c].countDocuments()) })
select t.name
,      counts.count
from sys#mongo.tables t
cross apply mongo#aggregate(t.name, '[{"$count": "count"}]') counts
```

```sql
-- mongosh: db.getCollectionNames().forEach(function(c) { printjson(db[c].stats()) })
select t.name
,      stats.storageStats
from sys#mongo.tables t
cross apply mongo#aggregate(t.name, '[{"$collStats": {"storageStats": {}}}]') stats
```

```sql
-- mongosh: db.getCollectionNames().forEach(function(c) { db[c].aggregate([{$indexStats:{}}]).forEach(printjson) })
select t.name
,      stats.name
,      stats.accesses
from sys#mongo.tables t
cross apply mongo#aggregate(t.name, '[{"$indexStats": {}}]') stats
```

NOTE! `runCommand()` isn't used in a `cross apply` above - `sys#mongo.tables.name` is a single `<database>.<collection>` string and most `runCommand` maintenance commands (`dbStats`, `serverStatus`, `currentOp`) are database-wide or cluster-wide rather than per-collection anyway. For per-collection stats in a loop, `aggregate()` with `$collStats`/`$indexStats` (above) is the natural fit since it already takes the qualified name as-is.

### Misc

- Read-only from the core engine's point of view: `INSERT INTO`/`SELECT INTO`/`DROP TABLE` are not implemented by this catalog. `aggregate()` and `runCommand()` are separate, deliberately unrestricted escape hatches - see Functions above.
- `DESCRIBE`/`ANALYZE` output includes the pushed down predicate/sort/projection/query, and - once a scan has actually run - the live request count, document count and elapsed request time, mirroring the Elasticsearch catalog's describe output.
