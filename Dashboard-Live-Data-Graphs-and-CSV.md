# Dashboard live data, graphs, and CSV

## Live dashboard

The dashboard has two data paths:

- PostgreSQL stores durable current data, raw messages, observations, and historical state.
- Redis stores a bounded, best-effort cache used only for fast live dashboard tiles.

The MQTT worker updates PostgreSQL first and then caches the newest six display-safe MQTT messages in `dashboard:mqtt:latest`. The Home Assistant worker updates PostgreSQL and caches the latest value for each entity in `dashboard:ha:states`.

The browser polls MQTT data every 2 seconds and samples Home Assistant data every 10 seconds. A Redis or polling failure marks the relevant tile offline but does not replace or delete PostgreSQL history.

Source configuration is available from **Settings**. The dashboard itself is intended for monitoring rather than source configuration.

## Graphs

The **Graphs** page reads historical data from PostgreSQL, not Redis. It supports one to four Home Assistant entities or MQTT fields, UTC-compatible time ranges, Plotly zooming and panning, range controls, a range slider, and numeric downsampling for large result sets.

## CSV export

The **Export CSV** page reads the same PostgreSQL history and supports up to ten selected series. The generated file contains:

```text
timestamp,series,source,identifier,value,value_type,unit,state
```

Exports are not limited to the live dashboard sample sizes.

## Troubleshooting

```bash
docker compose ps -a
docker compose logs --tail 100 web
docker compose logs --tail 100 mqtt-ingestor
docker compose logs --tail 100 ha-ingestor
curl -f http://localhost:8000/health
```

With Podman, use `podman-compose` in place of `docker compose`. Redis cache contents are disposable; the dashboard repopulates as workers receive new data.