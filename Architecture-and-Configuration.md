# Architecture and Configuration

## Services

| Service | Container | Role |
|---|---|---|
| PostgreSQL | `hamqtt-postgres` | Persistent database and pgvector |
| Migration | `hamqtt-migrate` | Runs Alembic migrations |
| Web | `hamqtt-web` | Flask/Gunicorn UI on port 8000 |
| MQTT worker | `hamqtt-mqtt-ingestor` | Receives and stores MQTT messages |
| Home Assistant worker | `hamqtt-ha-ingestor` | Synchronizes HA state over WebSocket |
| MCP | `hamqtt-mcp` | Optional read-only AI access |

All application services use the internal database address `hamqtt-postgres:5432`. Host and LAN clients use the published PostgreSQL port instead.

## Important environment variables

| Variable | Default | Purpose |
|---|---|---|
| `POSTGRES_DB` | `hamqtt_store` | Database name |
| `POSTGRES_USER` | `hamqtt` | Database user |
| `POSTGRES_PASSWORD` | required | Database password |
| `POSTGRES_BIND_IP` | `0.0.0.0` | Host interface for PostgreSQL publishing |
| `POSTGRES_PORT` | `5432` | Host-side PostgreSQL port |
| `POSTGRES_VOLUME` | `hamqtt-postgres-data` | Persistent database volume |
| `POSTGRES_NETWORK` | `hamqtt-store-network` | External Compose network |
| `APP_PORT` | `8000` | Host-side web port |
| `MCP_PORT` | `8001` | Host-side MCP port |

## Application Settings

Configure one Home Assistant connection and one MQTT broker from the web UI's **Settings** page. Credentials are stored in the database but are not rendered back into password fields; leaving a secret field blank preserves the current value.

The MQTT worker uses `#` when no topic filter is supplied. Configure a narrower filter when the broker carries unrelated traffic.

MCP is disabled by default and currently exposes read-only data only. Restart the MCP service after changing its setting.