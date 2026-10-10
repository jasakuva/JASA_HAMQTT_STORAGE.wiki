# Troubleshooting

## Check service state

```bash
docker compose ps
docker compose logs --tail=100 postgres
docker compose logs --tail=100 web
docker compose logs --tail=100 mqtt-ingestor
docker compose logs --tail=100 ha-ingestor
```

## Web health check

```bash
curl http://localhost:8000/health
```

If the web service is not healthy, inspect the migration and web logs first:

```bash
docker compose logs migrate web
```

## PostgreSQL connectivity

Check the database health from the container:

```bash
docker compose exec postgres pg_isready -U hamqtt -d hamqtt_store
```

From a LAN client, verify that the configured port is reachable and that the firewall allows the client subnet. Confirm that `.env` contains the expected `POSTGRES_BIND_IP`, `POSTGRES_PORT`, user, database, and password.

## No MQTT data

1. Open **Settings** and verify that the MQTT connection is enabled.
2. Confirm the broker host and port.
3. Check the configured topic filter; `#` receives all topics.
4. Review `mqtt-ingestor` logs for connection or subscription errors.
5. Confirm that the broker allows the configured credentials and client ID.

## No Home Assistant data

1. Verify the Home Assistant base URL and long-lived access token.
2. Confirm that the connection is enabled.
3. Review `ha-ingestor` logs for WebSocket or authentication errors.
4. Confirm that the container can reach the Home Assistant URL.

## Container-name conflict during update

`scripts/update.sh` refuses to remove an existing container that does not look like a HAMQTT container. Stop or rename the unrelated container, then rerun the update. This protects unrelated workloads from accidental removal.