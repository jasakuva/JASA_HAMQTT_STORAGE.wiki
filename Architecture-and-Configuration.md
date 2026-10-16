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
| Backup | `hamqtt-backup` | pgBackRest backups and portable PostgreSQL dumps |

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

## Backups

Configure backups under **Settings → Backups**. Schedule and retention use independent profiles:

- **Low schedule:** full every 7 days and differential every 24 hours.
- **Medium schedule:** full every day and differential every 6 hours.
- **High schedule:** full every day and differential every hour.
- **Low retention:** 2 pgBackRest full sets and 2 portable dumps.
- **Medium retention:** 5 pgBackRest full sets and 5 portable dumps.
- **High retention:** 14 pgBackRest full sets and 14 portable dumps.

Portable dumps use PostgreSQL's compressed custom format without owner metadata. They can be queued manually or once per day when **Create portable dump daily** is enabled. Preserve the configured backup repository during routine updates.

## Web authentication

On the first visit, open `/setup` and create the local application account with a username and password of at least six characters. The password is stored as a Werkzeug password hash, not plaintext. After setup, normal application pages require `/login`; use **Sign out** in the top bar to clear the session.

State-changing forms use CSRF tokens. Changing credentials increments the session version and invalidates existing sessions. The `/health` endpoint remains unauthenticated for container health checks. HTTPS, login throttling, audit logging, and other production hardening are tracked in the repository's `docs/SECURITY_TODO.md`.