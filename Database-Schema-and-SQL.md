# Database Schema and SQL Guide

This page describes the PostgreSQL schema used by HA MQTT Store and gives practical read-only SQL examples. The schema is created and updated by Alembic migrations; do not edit tables manually when a migration is required.

## Connection

From the Linux host:

```bash
psql "postgresql://hamqtt:<password>@localhost:5432/hamqtt_store"
```

From another trusted internal-network host, replace `localhost` with the Linux host's LAN IP. From an application container, use `hamqtt-postgres` as the hostname instead.

Useful `psql` commands:

```sql
\dt
\d+ mqtt_messages
\x auto
```

The examples below use PostgreSQL syntax. Timestamps are stored with timezone information and should normally be compared using UTC-aware values.

## Data flow

```text
MQTT connection
  └── ingestion subscription
  └── MQTT topic ── MQTT message
                    └── payload field ── MQTT observation
                                      └── MQTT current value

HA connection
  └── HA entity ── HA current state
                 └── HA state history

MQTT topics, fields, HA entities, links, and embeddings can reference
shared rows in objects.
```

Raw source data is retained in `mqtt_messages`, `ha_entities.raw_entity`, `ha_state_current.raw_state`, `ha_state_history.raw_state`, and JSON payload columns. Normalized scalar columns are provided for efficient filtering and sorting without having to unpack JSON for every query.

## Tables

### Configuration and diagnostics

#### `system_settings`

Stores application-level settings as JSON.

| Column | Meaning |
|---|---|
| `id` | Primary key |
| `setting_key` | Unique setting name, such as `mcp` |
| `setting_value` | JSON configuration value |
| `is_secret` | Indicates whether the setting is sensitive |
| `created_at`, `updated_at` | UTC timestamps |

#### `ha_connections`

Stores Home Assistant connection details and runtime status. `access_token` is sensitive. `enabled` controls whether the HA worker attempts to connect.

#### `mqtt_connections`

Stores MQTT broker details, credentials, client ID, and runtime status. `enabled` controls whether the MQTT worker loads the connection.

#### `ingestion_subscriptions`

Stores topic filters associated with `mqtt_connections`. `mqtt_connection_id` has `ON DELETE CASCADE`, so deleting a broker connection deletes its subscriptions.

#### `application_logs`

Stores structured diagnostic events. The indexed columns are `created_at`, `level`, `source`, `event`, and `connection_id`. The `context` column contains additional JSON details.

### Shared object catalog

#### `objects`

Provides a common identity for data sources and future linking/search features.

The pair `(source_type, source_identifier)` is unique. The same logical source can therefore be referenced by multiple domain-specific rows without duplicating its identity.

#### `object_links`

Stores directed or typed relationships between objects. The combination `(from_object_id, to_object_id, link_type)` is unique. Both object foreign keys cascade on object deletion.

#### `embeddings`

Stores one optional `vector(1536)` embedding per object. `object_id` is unique. `source_text`, `embedding_model`, and `content_hash` identify what was embedded and help detect stale embeddings.

### Home Assistant data

#### `ha_entities`

Maps a Home Assistant `entity_id` to a shared `objects` row and an `ha_connections` row. It also stores domain, device/area identifiers, display name, and the original raw entity JSON.

#### `ha_state_current`

Contains one current state row per HA entity because `ha_entity_id` is unique. The value is duplicated into text, numeric, and boolean columns when conversion is possible; `attributes` and `raw_state` retain structured data.

#### `ha_state_history`

Stores historical state observations. `(ha_entity_id, observed_at)` is unique, preventing duplicate history rows when the same Home Assistant event is received more than once.

`last_changed_at` and `last_updated_at` are values supplied by Home Assistant. `observed_at` is the timestamp used for the history row.

### MQTT data

#### `mqtt_topics`

Represents a topic for a specific MQTT connection. `(mqtt_connection_id, topic)` is unique. `object_id` is intentionally not globally unique: the same shared object may be referenced by topic rows belonging to different broker connections.

#### `mqtt_messages`

Stores every received MQTT message associated with a connection and topic. It retains delivery metadata (`qos`, `retain`, `duplicate`), decoded text/JSON when available, binary payloads when needed, payload size, and a content hash.

`received_at` is when this application received the message. It is not necessarily the time represented by a timestamp inside the payload.

#### `mqtt_payload_fields`

Describes a parsed field within a topic payload. `(mqtt_topic_id, field_path)` is unique. `field_path` identifies nested values, while `field_name`, `data_type`, and `unit` describe the field. `observation_count` is a maintained summary.

#### `mqtt_observations`

Stores historical values extracted from MQTT messages. Each observation links to a topic, parsed field, shared object, and originating raw message through `source_message_id`.

The value is represented in typed columns (`value_text`, `value_numeric`, `value_boolean`, `value_json`) according to `value_type`; `raw_field_value` retains the original parsed value. `observed_at` is the source/event time when available, while `received_at` is the application receipt time.

#### `mqtt_current_values`

Stores the newest known value for each payload field. `mqtt_payload_field_id` is unique, so this table is an efficient current-state lookup rather than a history table.

#### `mqtt_parse_events`

Stores parsing outcomes for raw MQTT messages, including status, error details, and JSON diagnostics. A parse event is deleted when its source MQTT message is deleted.

## Relationship summary

| Parent | Child | Relationship and delete behavior |
|---|---|---|
| `mqtt_connections` | `ingestion_subscriptions` | One-to-many; child rows cascade on delete |
| `mqtt_connections` | `mqtt_topics` | One-to-many; child rows cascade on delete |
| `mqtt_connections` | `mqtt_messages` | One-to-many; child rows cascade on delete |
| `mqtt_topics` | `mqtt_messages` | One-to-many; child rows cascade on delete |
| `mqtt_topics` | `mqtt_payload_fields` | One-to-many; child rows cascade on delete |
| `mqtt_topics` | `mqtt_observations` | One-to-many; child rows cascade on delete |
| `mqtt_payload_fields` | `mqtt_current_values` | One-to-one; current row cascades on delete |
| `mqtt_payload_fields` | `mqtt_observations` | One-to-many; observations cascade on delete |
| `mqtt_messages` | `mqtt_observations` | One-to-many through `source_message_id`; observations cascade on delete |
| `ha_connections` | `ha_entities` | One-to-many; entities cascade on delete |
| `ha_entities` | `ha_state_current` | One-to-one; current row cascades on delete |
| `ha_entities` | `ha_state_history` | One-to-many; history rows cascade on delete |
| `objects` | MQTT/HA/link/embedding rows | Shared identity; dependent rows cascade on object deletion |

## Practical SQL examples

The examples are intentionally read-only unless explicitly marked otherwise. Run them against a backup or reporting connection for large exports.

### 1. List enabled connections and subscriptions

```sql
SELECT
    c.id,
    c.name,
    c.host,
    c.port,
    c.enabled,
    s.topic_filter,
    s.qos,
    s.enabled AS subscription_enabled
FROM mqtt_connections AS c
LEFT JOIN ingestion_subscriptions AS s
    ON s.mqtt_connection_id = c.id
ORDER BY c.id, s.id;
```

### 2. Show MQTT topics and message freshness

```sql
SELECT
    c.name AS broker,
    t.id AS topic_id,
    t.topic,
    t.message_count,
    t.first_seen_at,
    t.last_seen_at,
    EXTRACT(EPOCH FROM (CURRENT_TIMESTAMP - t.last_seen_at)) / 60 AS minutes_since_last_message
FROM mqtt_topics AS t
JOIN mqtt_connections AS c ON c.id = t.mqtt_connection_id
ORDER BY t.last_seen_at DESC NULLS LAST;
```

### 3. Read the newest raw MQTT messages

```sql
SELECT
    m.received_at,
    c.name AS broker,
    t.topic,
    m.payload_type,
    COALESCE(m.payload_text, m.payload_json::text, '<binary payload>') AS payload,
    m.payload_size,
    m.retain,
    m.duplicate
FROM mqtt_messages AS m
JOIN mqtt_connections AS c ON c.id = m.mqtt_connection_id
JOIN mqtt_topics AS t ON t.id = m.mqtt_topic_id
ORDER BY m.received_at DESC
LIMIT 100;
```

### 4. Find the latest numeric temperature-like values

```sql
SELECT
    t.topic,
    f.field_path,
    f.unit,
    cv.last_observed_at,
    cv.received_at,
    cv.value_numeric
FROM mqtt_current_values AS cv
JOIN mqtt_payload_fields AS f ON f.id = cv.mqtt_payload_field_id
JOIN mqtt_topics AS t ON t.id = f.mqtt_topic_id
WHERE cv.value_numeric IS NOT NULL
  AND (
      f.field_name ILIKE '%temp%'
      OR f.field_path ILIKE '%temp%'
      OR f.unit IN ('°C', 'C', 'F')
  )
ORDER BY cv.last_observed_at DESC NULLS LAST;
```

### 5. Plot the history of one MQTT field

Replace `42` with the desired `mqtt_payload_field_id`:

```sql
SELECT
    observed_at,
    received_at,
    value_numeric,
    value_text,
    value_boolean,
    value_json,
    quality
FROM mqtt_observations
WHERE mqtt_payload_field_id = 42
ORDER BY observed_at ASC;
```

### 6. Trace an observation back to its raw MQTT message

```sql
SELECT
    o.observed_at,
    f.field_path,
    o.value_type,
    o.value_numeric,
    o.raw_field_value,
    m.received_at AS message_received_at,
    t.topic,
    m.payload_text,
    m.payload_json
FROM mqtt_observations AS o
JOIN mqtt_payload_fields AS f ON f.id = o.mqtt_payload_field_id
JOIN mqtt_topics AS t ON t.id = o.mqtt_topic_id
JOIN mqtt_messages AS m ON m.id = o.source_message_id
WHERE o.id = 123;
```

### 7. List Home Assistant entities and current states

```sql
SELECT
    c.name AS home_assistant,
    e.entity_id,
    e.domain,
    COALESCE(e.original_name, o.display_name, e.entity_id) AS display_name,
    s.state_text,
    s.state_numeric,
    s.state_boolean,
    s.last_changed_at,
    s.last_updated_at
FROM ha_entities AS e
JOIN ha_connections AS c ON c.id = e.ha_connection_id
LEFT JOIN objects AS o ON o.id = e.object_id
LEFT JOIN ha_state_current AS s ON s.ha_entity_id = e.id
ORDER BY e.entity_id;
```

### 8. Read Home Assistant state history for one entity

```sql
SELECT
    h.observed_at,
    h.state_text,
    h.state_numeric,
    h.state_boolean,
    h.attributes
FROM ha_state_history AS h
JOIN ha_entities AS e ON e.id = h.ha_entity_id
WHERE e.entity_id = 'sensor.living_room_temperature'
ORDER BY h.observed_at DESC
LIMIT 500;
```

### 9. Inspect recent worker errors

```sql
SELECT
    created_at,
    level,
    source,
    event,
    message,
    context,
    connection_id
FROM application_logs
WHERE level IN ('ERROR', 'WARNING')
ORDER BY created_at DESC
LIMIT 100;
```

### 10. Count stored data by MQTT topic

```sql
SELECT
    t.topic,
    COUNT(m.id) AS stored_messages,
    COUNT(DISTINCT f.id) AS parsed_fields,
    COUNT(DISTINCT o.id) AS observations
FROM mqtt_topics AS t
LEFT JOIN mqtt_messages AS m ON m.mqtt_topic_id = t.id
LEFT JOIN mqtt_payload_fields AS f ON f.mqtt_topic_id = t.id
LEFT JOIN mqtt_observations AS o ON o.mqtt_topic_id = t.id
GROUP BY t.id, t.topic
ORDER BY stored_messages DESC;
```

For very large datasets, aggregate each child table separately before joining; the direct query above can multiply counts because several one-to-many relationships are joined together.

## Safe maintenance queries

Check database size:

```sql
SELECT
    pg_size_pretty(pg_database_size(current_database())) AS database_size;
```

Find the largest tables:

```sql
SELECT
    schemaname,
    relname AS table_name,
    pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC;
```

Do not delete raw messages, observations, or history directly unless you understand the foreign-key cascade and have a backup. Prefer a planned retention migration or a transaction with a narrowly scoped timestamp predicate.

## Complete field reference

The following tables document every model field currently created by the application. `PK` means primary key, `FK` means foreign key, `NN` means non-null, and `NULL` means nullable. Application defaults are shown where they are defined in SQLAlchemy; they are applied when the application inserts a row and are not necessarily PostgreSQL `DEFAULT` constraints.

### `system_settings`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Surrogate setting identifier. |
| `setting_key` | `varchar(150)` | Unique, NN | Stable application setting name, for example `mcp`. |
| `setting_value` | `json` | NN; default `{}` | Setting payload. Shape depends on `setting_key`. |
| `is_secret` | `boolean` | NN; default `false` | Marks settings that contain sensitive values. |
| `created_at` | `timestamp with time zone` | NN | Creation timestamp from the shared timestamp mixin. |
| `updated_at` | `timestamp with time zone` | NN | Updated automatically by SQLAlchemy on updates. |

### `application_logs`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Diagnostic event identifier. |
| `created_at` | `timestamp with time zone` | NN, indexed | Time the event was persisted. |
| `level` | `varchar(20)` | NN, indexed | Normalized severity such as `INFO`, `WARNING`, or `ERROR`. |
| `source` | `varchar(150)` | NN, indexed | Component that emitted the event, such as `mqtt_worker`. |
| `event` | `varchar(100)` | NN, indexed | Machine-readable event name. |
| `message` | `text` | NN | Human-readable diagnostic message. |
| `context` | `json` | NN; default `{}` | Structured event details. |
| `connection_id` | `integer` | NULL, indexed | Related HA or MQTT connection identifier when applicable. This field is not a foreign key because it can refer to either connection table. |

### `ha_connections`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Home Assistant connection identifier. |
| `name` | `varchar(150)` | NN | Friendly connection name. |
| `base_url` | `varchar(500)` | NN | Home Assistant HTTP(S) base URL without the WebSocket path. |
| `access_token` | `text` | NULL, sensitive | Long-lived Home Assistant token. Never expose it in reports or logs. |
| `enabled` | `boolean` | NN; default `true` | Allows the HA worker to use this connection. |
| `verify_tls` | `boolean` | NN; default `true` | Whether TLS certificates should be verified by the HA client. |
| `last_connected_at` | `timestamp with time zone` | NULL | Last successful authentication/connection time. |
| `last_error` | `text` | NULL | Most recent connection or processing error. |
| `created_at` | `timestamp with time zone` | NN | Row creation time. |
| `updated_at` | `timestamp with time zone` | NN | Last application update time. |

### `mqtt_connections`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | MQTT broker connection identifier. |
| `name` | `varchar(150)` | NN | Friendly broker name. |
| `host` | `varchar(255)` | NN | Broker hostname or IP address. |
| `port` | `integer` | NN; default `1883` | Broker TCP port. |
| `username` | `varchar(255)` | NULL | Optional broker username. |
| `password` | `text` | NULL, sensitive | Optional broker password. Never include it in exports. |
| `tls_enabled` | `boolean` | NN; default `false` | TLS configuration flag. |
| `client_id` | `varchar(255)` | NULL | Explicit MQTT client ID; blank values cause a generated ID. |
| `enabled` | `boolean` | NN; default `true` | Allows the MQTT worker to load this connection. |
| `last_connected_at` | `timestamp with time zone` | NULL | Last successful broker connection time. |
| `last_error` | `text` | NULL | Most recent connection or message-processing error. |
| `created_at` | `timestamp with time zone` | NN | Row creation time. |
| `updated_at` | `timestamp with time zone` | NN | Last application update time. |

### `ingestion_subscriptions`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Subscription identifier. |
| `mqtt_connection_id` | `integer` | FK → `mqtt_connections.id`, NN, cascade delete | Broker whose client subscribes to the filter. |
| `topic_filter` | `varchar(500)` | NN | MQTT subscription filter, such as `#` or `home/+/temperature`. |
| `qos` | `integer` | NN; default `0` | Requested MQTT subscription QoS. |
| `enabled` | `boolean` | NN; default `true` | Whether the worker should activate this subscription. |

### `objects`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Shared object identifier. |
| `object_type` | `varchar(50)` | NN | Domain type, such as `mqtt_topic`, `mqtt_field`, or `ha_entity`. |
| `source_type` | `varchar(50)` | NN | Source namespace used for identity. |
| `source_identifier` | `varchar(1000)` | NN | Source-specific stable identifier. |
| `display_name` | `varchar(500)` | NULL | User-facing name. |
| `nickname` | `varchar(500)` | NULL | Optional shorter custom name. |
| `description` | `text` | NULL | Free-form object description. |
| `is_active` | `boolean` | NN; default `true` | Soft-active flag for catalog consumers. |
| `first_seen_at` | `timestamp with time zone` | NULL | First observed source time. |
| `last_seen_at` | `timestamp with time zone` | NULL | Most recent observed source time. |
| `created_at` | `timestamp with time zone` | NN | Row creation time. |
| `updated_at` | `timestamp with time zone` | NN | Last application update time. |

Unique constraint: (`source_type`, `source_identifier`).

### `ha_entities`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Internal HA entity row identifier. |
| `object_id` | `integer` | FK → `objects.id`, NN, cascade delete | Shared object representing this entity. |
| `ha_connection_id` | `integer` | FK → `ha_connections.id`, NN, cascade delete | HA connection that reported the entity. |
| `entity_id` | `varchar(255)` | NN, indexed | Home Assistant entity ID, for example `sensor.kitchen_temperature`. |
| `domain` | `varchar(100)` | NN | Entity domain extracted from `entity_id`. |
| `platform` | `varchar(255)` | NULL | HA platform metadata when available. |
| `device_id` | `varchar(255)` | NULL | Home Assistant device identifier. |
| `area_id` | `varchar(255)` | NULL | Home Assistant area identifier. |
| `unique_id` | `varchar(500)` | NULL | Integration-provided unique ID. |
| `original_name` | `varchar(500)` | NULL | Friendly name from HA attributes. |
| `raw_entity` | `json` | NN; default `{}` | Original entity/state payload used to create or update the entity. |

### `ha_state_current`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Current-state row identifier. |
| `ha_entity_id` | `integer` | FK → `ha_entities.id`, unique, NN, cascade delete | One current row per HA entity. |
| `state_text` | `text` | NULL | String form of the current state. |
| `state_numeric` | `double precision` | NULL | Numeric conversion when the state is numeric. |
| `state_boolean` | `boolean` | NULL | Boolean conversion for recognized string values such as `on` or `true`. |
| `attributes` | `json` | NN; default `{}` | Current HA attributes. |
| `last_changed_at` | `timestamp with time zone` | NULL | HA timestamp for the last state value change. |
| `last_updated_at` | `timestamp with time zone` | NULL | HA timestamp for the last state/attribute update. |
| `raw_state` | `json` | NN; default `{}` | Complete latest HA state object. |

### `ha_state_history`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | History row identifier. |
| `ha_entity_id` | `integer` | FK → `ha_entities.id`, NN, indexed, cascade delete | Entity whose state was observed. |
| `observed_at` | `timestamp with time zone` | NN, indexed | HA `last_updated` timestamp used for deduplication and ordering. |
| `state_text` | `text` | NULL | Historical state as text. |
| `state_numeric` | `double precision` | NULL | Historical numeric conversion. |
| `state_boolean` | `boolean` | NULL | Historical boolean conversion. |
| `attributes` | `json` | NN; default `{}` | Historical HA attributes. |
| `raw_state` | `json` | NN; default `{}` | Complete historical HA state object. |

Unique constraint: (`ha_entity_id`, `observed_at`).

### `mqtt_topics`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Internal topic row identifier. |
| `object_id` | `integer` | FK → `objects.id`, NN, cascade delete | Shared object representing the topic. Not globally unique. |
| `mqtt_connection_id` | `integer` | FK → `mqtt_connections.id`, NN, cascade delete | Broker connection where the topic was observed. |
| `topic` | `varchar(1000)` | NN, indexed | MQTT topic name. |
| `first_seen_at` | `timestamp with time zone` | NN; default current UTC time | First message receipt time for the topic. |
| `last_seen_at` | `timestamp with time zone` | NN; default current UTC time | Most recent message receipt time. |
| `message_count` | `integer` | NN; default `0` | Maintained number of messages associated with the topic. |

Unique constraint: (`mqtt_connection_id`, `topic`).

### `mqtt_messages`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Raw MQTT message identifier. |
| `mqtt_connection_id` | `integer` | FK → `mqtt_connections.id`, NN, cascade delete | Broker connection that delivered the message. |
| `mqtt_topic_id` | `integer` | FK → `mqtt_topics.id`, NN, indexed, cascade delete | Topic row for the message. |
| `received_at` | `timestamp with time zone` | NN, indexed; default current UTC time | Application receipt time. |
| `qos` | `integer` | NN; default `0` | MQTT delivery QoS. |
| `retain` | `boolean` | NN; default `false` | Whether the broker marked the message retained. |
| `duplicate` | `boolean` | NN; default `false` | Whether MQTT marked the delivery as a duplicate. |
| `payload_type` | `varchar(30)` | NN | Application classification of the payload. |
| `payload_text` | `text` | NULL | UTF-8/text representation when available. |
| `payload_json` | `json` | NULL | Parsed JSON object or array when the payload is valid JSON. |
| `payload_binary` | `bytea` | NULL | Original binary payload when it cannot be represented as text/JSON. |
| `payload_size` | `integer` | NN; default `0` | Payload size in bytes. |
| `payload_hash` | `varchar(64)` | NN, indexed | Content hash for identifying identical payloads. |

### `mqtt_payload_fields`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Parsed-field identifier. |
| `mqtt_topic_id` | `integer` | FK → `mqtt_topics.id`, NN, cascade delete | Topic whose payload contains the field. |
| `object_id` | `integer` | FK → `objects.id`, NN, cascade delete | Shared object representing the field. |
| `field_path` | `varchar(1000)` | NN | Path to the value in a JSON payload. |
| `field_name` | `varchar(500)` | NN | Display/leaf name of the field. |
| `data_type` | `varchar(30)` | NN | Detected value type. |
| `unit` | `varchar(50)` | NULL | Optional engineering unit. |
| `first_seen_at` | `timestamp with time zone` | NN; default current UTC time | First field observation time. |
| `last_seen_at` | `timestamp with time zone` | NN; default current UTC time | Most recent field observation time. |
| `observation_count` | `integer` | NN; default `0` | Maintained number of observations. |

Unique constraint: (`mqtt_topic_id`, `field_path`).

### `mqtt_observations`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Historical parsed-value identifier. |
| `mqtt_topic_id` | `integer` | FK → `mqtt_topics.id`, NN, indexed, cascade delete | Topic associated with the observation. |
| `mqtt_payload_field_id` | `integer` | FK → `mqtt_payload_fields.id`, NN, indexed, cascade delete | Parsed field that produced the value. |
| `object_id` | `integer` | FK → `objects.id`, NN, cascade delete | Shared object for the observed field/value. |
| `source_message_id` | `integer` | FK → `mqtt_messages.id`, NN, cascade delete | Raw MQTT message containing the source payload. |
| `observed_at` | `timestamp with time zone` | NN, indexed | Source/event timestamp when available. |
| `received_at` | `timestamp with time zone` | NN | Application receipt timestamp. |
| `value_type` | `varchar(30)` | NN | Active typed-value representation. |
| `value_text` | `text` | NULL | Text value when applicable. |
| `value_numeric` | `double precision` | NULL | Numeric value when applicable. |
| `value_boolean` | `boolean` | NULL | Boolean value when applicable. |
| `value_json` | `json` | NULL | Array/object value when applicable. |
| `unit` | `varchar(50)` | NULL | Unit copied from field metadata when available. |
| `quality` | `varchar(30)` | NN; default `good` | Application quality classification. |
| `raw_field_value` | `json` | NULL | Original parsed field value before typed-column projection. |

### `mqtt_current_values`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Current-value row identifier. |
| `mqtt_payload_field_id` | `integer` | FK → `mqtt_payload_fields.id`, unique, NN, cascade delete | One current value per parsed field. |
| `object_id` | `integer` | FK → `objects.id`, NN, cascade delete | Shared object for the field. |
| `last_observed_at` | `timestamp with time zone` | NN | Source/event time of the current value. |
| `received_at` | `timestamp with time zone` | NN | Time the application received the source message. |
| `value_type` | `varchar(30)` | NN | Active typed-value representation. |
| `value_text` | `text` | NULL | Current text value when applicable. |
| `value_numeric` | `double precision` | NULL | Current numeric value when applicable. |
| `value_boolean` | `boolean` | NULL | Current boolean value when applicable. |
| `value_json` | `json` | NULL | Current object/array value when applicable. |
| `unit` | `varchar(50)` | NULL | Current engineering unit. |

### `mqtt_parse_events`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Parse-event identifier. |
| `mqtt_message_id` | `integer` | FK → `mqtt_messages.id`, NN, cascade delete | Raw message whose parsing produced the event. |
| `status` | `varchar(40)` | NN | Parse result status. |
| `error_message` | `text` | NULL | Error explanation when parsing failed or was partial. |
| `details` | `json` | NN; default `{}` | Structured parser diagnostics. |
| `created_at` | `timestamp with time zone` | NN; default current UTC time | Time the parse event was recorded. |

### `object_links`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Link identifier. |
| `from_object_id` | `integer` | FK → `objects.id`, NN, cascade delete | Source object in the relationship. |
| `to_object_id` | `integer` | FK → `objects.id`, NN, cascade delete | Target object in the relationship. |
| `link_type` | `varchar(50)` | NN | Relationship type. |
| `direction` | `varchar(30)` | NN; default `one_way` | Whether consumers should treat the link as directional. |
| `confidence` | `double precision` | NULL | Optional confidence score. |
| `source` | `varchar(30)` | NN; default `manual` | Origin of the relationship. |
| `is_active` | `boolean` | NN; default `true` | Allows a link to be disabled without deleting it. |
| `notes` | `text` | NULL | Human-readable relationship notes. |
| `created_at` | `timestamp with time zone` | NN | Link creation time. |
| `updated_at` | `timestamp with time zone` | NN | Link update time. |

Unique constraint: (`from_object_id`, `to_object_id`, `link_type`).

### `embeddings`

| Field | PostgreSQL type | Nullability / constraints | Description |
|---|---|---|---|
| `id` | `integer` | PK, NN | Embedding row identifier. |
| `object_id` | `integer` | FK → `objects.id`, unique, NN, cascade delete | One embedding row per object. |
| `source_text` | `text` | NN | Text that was embedded. |
| `embedding` | `vector(1536)` | NULL | pgvector embedding; may be absent until generated. |
| `embedding_model` | `varchar(150)` | NULL | Model used to create the vector. |
| `content_hash` | `varchar(64)` | NULL | Hash of source content for change detection. |
| `created_at` | `timestamp with time zone` | NN; default current UTC time | Embedding creation time. |
| `updated_at` | `timestamp with time zone` | NN; default current UTC time | Last embedding update time. |

## Field-selection guidance

- Use `mqtt_messages` when you need the original broker delivery and payload.
- Use `mqtt_current_values` when you need the newest value without scanning history.
- Use `mqtt_observations` for time-series charts, exports, and historical analysis.
- Use `ha_state_current` for dashboards showing the latest HA state.
- Use `ha_state_history` for HA time-series queries.
- Prefer typed columns such as `value_numeric` and `state_numeric` for filtering and aggregation; use JSON columns when you need attributes or an unmodified source document.
- Never include `access_token` or MQTT `password` in diagnostic exports, SQL examples, backups shared with others, or application logs.