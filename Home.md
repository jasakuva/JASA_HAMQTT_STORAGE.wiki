# HA MQTT Store

HA MQTT Store collects Home Assistant and MQTT data in PostgreSQL with pgvector support. It preserves raw MQTT messages while producing normalized values and history that can be inspected through the web UI.

## Wiki pages

- [[Installation]] — first deployment with Docker Compose or Podman Compose.
- [[Architecture-and-Configuration]] — services, environment variables, and Settings.
- [[PostgreSQL-Host-and-LAN-Access]] — connect from the Linux host or trusted internal network.
- [[Updates-and-Data-Safety]] — update workflow, migrations, containers, and persistent data.
- [[Troubleshooting]] — health checks, logs, and common connection problems.
- [[Database-Schema-and-SQL]] — tables, relationships, data flow, and practical SQL queries.

## Current scope

The application currently provides MQTT ingestion and history views, Home Assistant state synchronization, a Flask web UI, basic APIs, and an optional read-only MCP service. Authentication, production hardening, advanced decoders, charts, and retention jobs remain under development.

Repository: https://github.com/jasakuva/JASA_HAMQTT_STORAGE
