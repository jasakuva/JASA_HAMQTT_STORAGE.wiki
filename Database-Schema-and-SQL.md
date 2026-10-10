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