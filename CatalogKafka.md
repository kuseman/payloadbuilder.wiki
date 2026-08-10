# CatalogKafka

## Kafka

Catalog that provides read-only access to Apache Kafka topics, cluster metadata and consumer group offsets.

The catalog treats Kafka as a bounded, partitioned log accessed via deterministic splits. It operates in **viewer mode** &mdash; it never commits offsets, never joins consumer groups, and never calls `subscribe()`. All reads use `assign()` + `seek()`.

### Table Qualified Name

```
<alias>#<entity_type>.<entity_name>
```

| Entity Type | Description | Example |
|-------------|-------------|---------|
| topic | Read messages from a topic | `kafka#topic.orders` |
| metadata | Cluster introspection (topics, partitions, consumers) | `kafka#metadata.topics` |
| consumer_group | Consumer group offset inspection | `kafka#consumer_group.my_group` |

For the `topic` entity type the entity name can be omitted if the catalog property `topic` is set:

```sql
use kafka.topic = 'orders'

select *
from kafka#topic
```

### Catalog Properties

| Name | Required | Description |
|------|----------|-------------|
| bootstrap_servers | Yes | Kafka bootstrap servers (e.g. `broker1:9092,broker2:9092`) |
| topic | No | Default topic name, used when `kafka#topic` is referenced without a topic name |
| schema_registry_url | No | Schema Registry URL(s) for Avro decoding. Supports comma-separated list for failover (e.g. `http://sr1:8081,http://sr2:8081`) |
| security_protocol | No | Security protocol (`PLAINTEXT`, `SASL_SSL`, etc.) |
| sasl_mechanism | No | SASL mechanism (`PLAIN`, `SCRAM-SHA-256`, etc.) |
| sasl_jaas_config | No | SASL JAAS configuration string |

### Table Options (WITH clause)

| Name | Default | Description |
|------|---------|-------------|
| start | `earliest` | Start position: `earliest`, `latest`, numeric offset, ISO-8601 timestamp |
| end | `latest` | End position: `latest`, numeric offset, ISO-8601 timestamp |
| mode | `batch` | Execution mode: `batch` (bounded, terminates) or `stream` (continuous, never terminates) |
| format | `json` | Value deserialization format: `json`, `avro`, `raw` |
| on_error | `fail` | Deserialization error handling: `fail`, `skip`, `null` |
| poll_timeout | `1000` | Kafka poll timeout in milliseconds |
| batch_size | `500` | Number of rows per batch |
| sort_order | `oldest` | Read order: `oldest` (default) or `newest` (batch mode only) |
| tail_count | `batch_size` | For `sort_order='newest'`: number of latest records to scan per partition |

`sort_order='newest'` is intentionally not supported together with `mode='stream'`.

### Sort Pushdown

Kafka does not provide broker-side descending scans, so the catalog uses KafkaUI-style newest semantics: tail read per partition + client-side reorder.

#### WITH-based newest

```sql
select *
from kafka#topic.orders
with (sort_order = 'newest', tail_count = 5000)
```

Behavior:

- Computes per-partition start offset as `max(beginningOffset, latestOffset - tail_count)`
- Reads forward within those bounded splits
- Reorders rows in memory by `timestamp DESC`, then `offset DESC` (partition as tie-break)

#### ORDER BY pushdown

The catalog can consume `ORDER BY` from `ISortItem` only for specific patterns on Kafka-native columns:

- pushdown supported: `ORDER BY timestamp DESC`
- pushdown supported: `ORDER BY offset DESC`
- pushdown supported: combinations of `timestamp`/`offset` where all terms are `DESC`
- not pushed down: any `ASC`, mixed `ASC`/`DESC`, or non-kafka columns

When pushdown is supported, sort items are consumed and executed in the catalog. When not supported, sort items are left for engine-side sorting.

### Topic Columns

Messages read from a topic produce the following columns:

| Column | Type | Description |
|--------|------|-------------|
| key | Any | Record key (deserialized as UTF-8 string) |
| value | Any | Record value (deserialized per `format` option). **Lazily materialized** &mdash; not deserialized until accessed |
| offset | Long | Kafka offset |
| partition | Int | Partition number |
| timestamp | DateTimeOffset | Record timestamp |
| timestampType | String | `CreateTime` or `LogAppendTime` |
| headers | Any | Record headers as map (null if empty) |
| topic | String | Topic name |

The `value` column is lazily deserialized. This means queries that only access metadata columns (e.g. `SELECT key, offset, partition FROM ...`) skip payload deserialization entirely.

### Value Formats

#### JSON (default)

Values are parsed with Jackson into `Map<String, Object>`. Nested fields are accessible via dot notation:

```sql
select value.orderId
,      value.customer.name
from kafka#topic.orders
with (start = 'earliest')
```

#### Avro

Values are decoded using the Confluent wire format (`[0x00][schema_id:4bytes][avro_payload]`). The schema is fetched from the Schema Registry via HTTP and cached by schema ID. Avro records are converted to `Map<String, Object>`, making nested field access identical to JSON:

```sql
use kafka.schema_registry_url = 'http://schema-registry:8081'

select value.orderId
,      value.amount
from kafka#topic.orders
with (start = 'earliest', format = 'avro')
```

Requires the `schema_registry_url` catalog property. Supports comma-separated URLs for failover.

#### Raw

Values are returned as raw UTF-8 strings without parsing:

```sql
select value
from kafka#topic.orders
with (start = 'earliest', format = 'raw')
```

### Predicate Pushdown

The catalog pushes predicates on `partition`, `offset`, and `timestamp` columns down to split resolution, avoiding unnecessary reads:

| Predicate | Effect |
|-----------|--------|
| `partition = N` | Only reads from partition N |
| `partition IN (0, 1)` | Only reads from partitions 0 and 1 |
| `offset >= N` | Adjusts split start offset |
| `offset > N` | Adjusts split start offset (N + 1) |
| `offset < N` | Adjusts split end offset |
| `offset <= N` | Adjusts split end offset (N + 1) |
| `offset = N` | Reads exactly one offset per partition |
| `timestamp >= T` | Uses `offsetsForTimes()` to find start offset |
| `timestamp > T` | Uses `offsetsForTimes()` to find start offset |
| `timestamp < T` | Uses `offsetsForTimes()` to find end offset |
| `timestamp <= T` | Uses `offsetsForTimes()` to find end offset |

```sql
select *
from kafka#topic.orders
where partition = 0
and   offset >= 1000
and   offset < 2000
```

### Execution Modes

#### Batch (default)

End offsets are snapshotted at query start. The query reads a bounded range and terminates:

```sql
select *
from kafka#topic.orders
with (start = 'earliest')
```

#### Stream

The query continuously polls for new data and never terminates. Results are returned as partial batches as data arrives:

```sql
select *
from kafka#topic.orders
with (mode = 'stream', start = 'latest')
```

Abort query to stop a streaming.

### Metadata Queries

#### Topics

```sql
select *
from kafka#metadata.topics
```

| Column | Type | Description |
|--------|------|-------------|
| name | String | Topic name |
| partition_count | Int | Number of partitions |
| replication_factor | Int | Replication factor |
| is_internal | Boolean | Whether the topic is internal |

#### Partitions

```sql
select *
from kafka#metadata.partitions
```

| Column | Type | Description |
|--------|------|-------------|
| topic | String | Topic name |
| partition | Int | Partition number |
| leader | Int | Leader broker ID |
| replicas | String | Replica broker IDs |
| isr | String | In-sync replica broker IDs |
| begin_offset | Long | Earliest offset |
| end_offset | Long | Latest offset |

#### Consumer Groups

```sql
select *
from kafka#metadata.consumers
```

| Column | Type | Description |
|--------|------|-------------|
| groupid | String | Consumer group ID |
| simple_group | Boolean | Whether group is a simple consumer group |
| state | String | Consumer group state |

### Consumer Group Offsets

```sql
select *
from kafka#consumer_group.my_group
```

| Column | Type | Description |
|--------|------|-------------|
| topic | String | Topic name |
| partition | Int | Partition number |
| current_offset | Long | Committed offset |
| end_offset | Long | Latest offset |
| lag | Long | Consumer lag (end_offset - current_offset) |

### Examples

**Setup**
```sql
use kafka.bootstrap_servers = 'broker1:9092,broker2:9092'
use kafka.schema_registry_url = 'http://schema-registry:8081'
```

**Read all messages from a topic (JSON)**
```sql
select *
from kafka#topic.orders
with (start = 'earliest')
```

**Read Avro-encoded messages with field projection**
```sql
select value.orderId
,      value.customer
,      value.amount
,      timestamp
from kafka#topic.orders
with (start = 'earliest', format = 'avro')
```

**Read messages from a specific time window**
```sql
select *
from kafka#topic.orders
with (start = '2024-01-01T00:00:00Z', end = '2024-01-02T00:00:00Z')
```

**Read a specific offset range from one partition**
```sql
select *
from kafka#topic.orders
where partition = 0
and   offset >= 1000
and   offset < 2000
```

**Stream new messages as they arrive**
```sql
select value.orderId
,      value.amount
from kafka#topic.orders
with (mode = 'stream', start = 'latest', format = 'avro')
```

**Check consumer group lag**
```sql
select *
from kafka#consumer_group.my_group
where lag > 0
```

**List topics and their partition count**
```sql
select name
,      partition_count
from kafka#metadata.topics
where is_internal = false
```

**Get partition offsets for a topic**
```sql
select *
from kafka#metadata.partitions
where topic = 'orders'
```

### Consumer Safety

The catalog operates in strict **viewer mode**:

- `enable.auto.commit = false`
- `auto.offset.reset = none`
- `group.id = __payloadbuilder_<random UUID>`
- Only uses `assign()` + `seek()` + `poll()`
- Never calls `subscribe()`, `commitSync()`, or `commitAsync()`

This ensures the query engine never interferes with production consumer groups.
