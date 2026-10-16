# Dashboard live data, graphs, and CSV

## Live dashboard

The dashboard has two data paths:

- PostgreSQL stores durable current data, raw messages, observations, and historical state.
- Redis stores a bounded, best-effort cache used only for fast live dashboard tiles.

The MQTT worker updates PostgreSQL first and then caches the newest six display-safe MQTT messages in `dashboard:mqtt:latest`. The Home Assistant worker updates PostgreSQL and caches the latest value for each entity in `dashboard:ha:states`.

The browser polls MQTT data every 2 seconds and samples Home Assistant data every 10 seconds. A Redis or polling failure marks the relevant tile offline but does not replace or delete PostgreSQL history.

Source configuration is available from **Settings**. The dashboard itself is intended for monitoring rather than source configuration.

## Graphs

The **Graphs** page reads historical data from PostgreSQL, not Redis. It supports one to four Home Assistant entities or MQTT fields, UTC-compatible time ranges, Plotly zooming and panning, a range slider, stable HTML buttons for `1h`, `6h`, `1d`, and `all`, and numeric downsampling for large result sets.

The shared Graph/Export catalog omits `zigbee2mqtt/bridge` and all descendant system topics. Normal Zigbee2MQTT device topics remain selectable. This is presentation-layer filtering only: existing raw messages and observations remain stored in PostgreSQL.

If an older bookmarked graph URL references an object ID that is now filtered, reopen `/graph` without the stale query parameter and select the desired series again.

## CSV export

The **Export CSV** page reads the same PostgreSQL history and supports up to ten selected series. The generated file contains:

```text
timestamp,series,source,identifier,value,value_type,unit,state
```

Exports are not limited to the live dashboard sample sizes.

The Export selector uses the same Zigbee2MQTT bridge-topic filtering as the Graph selector.

## Troubleshooting

```powershell
podman-compose ps -a
podman-compose logs --tail 100 web
podman-compose logs --tail 100 mqtt-ingestor
podman-compose logs --tail 100 ha-ingestor
curl.exe -f http://localhost:8000/health
```

Redis cache contents are disposable; the dashboard repopulates as workers receive new data.