# HA MQTT Store

HA MQTT Store collects Home Assistant and MQTT data in PostgreSQL with pgvector support. It preserves raw MQTT messages while producing normalized values and history that can be inspected through the web UI.

## Latest release: 0.3.2

**Released October 16, 2026.** See [[Release-0.3.2]] for the complete release notes and upgrade instructions.

Version 0.3.2 adds stable `1h`, `6h`, `1d`, and `all` graph controls, hides `zigbee2mqtt/bridge` system topics from Graph and Export selectors without deleting stored data, and adds backup schedule/retention profiles with portable PostgreSQL dumps.

## Wiki pages

- [[Installation]] — first deployment with Podman and `podman-compose`.
- [[Architecture-and-Configuration]] — services, environment variables, Settings, and pgBackRest backups.
- [[Authentication-and-Security]] — first-run setup, login sessions, CSRF, and deployment hardening.
- [[PostgreSQL-Host-and-LAN-Access]] — connect from the Linux host or trusted internal network.
- [[Updates-and-Data-Safety]] — update workflow, migrations, containers, and persistent data.
- [[Dashboard-Live-Data-Graphs-and-CSV]] — live dashboard cache behavior, graphs, and CSV exports.
- [[Release-0.3.2]] — backup profiles and portable dumps, stable graph ranges, and Zigbee2MQTT bridge filtering.
- [[Release-0.3.1]] — focused Settings pages and PostgreSQL 17-compatible pgBackRest backups.
- [[Release-0.3.0]] — release highlights and upgrade notes for version 0.3.0.
- [[Troubleshooting]] — health checks, logs, and common connection problems.
- [[Database-Schema-and-SQL]] — tables, relationships, data flow, and practical SQL queries.

## Current scope

The 0.3.2 release provides MQTT ingestion and history views, Home Assistant state synchronization, a Flask web UI with local authentication, focused Settings pages, Redis-backed live dashboard tiles, interactive historical graphs with stable range controls, CSV export, Graph/Export filtering for Zigbee2MQTT bridge topics, PostgreSQL 17-compatible pgBackRest backups, portable PostgreSQL dumps, basic APIs, and an optional read-only MCP service. Production hardening, advanced decoders, fine-grained authorization, and retention jobs remain under development.

Repository: https://github.com/jasakuva/JASA_HAMQTT_STORAGE
