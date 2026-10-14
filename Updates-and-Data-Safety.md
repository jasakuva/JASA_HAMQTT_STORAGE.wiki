# Updates and Data Safety

## Recommended update

```bash
git fetch origin
git switch graph-and-export
git pull --ff-only origin graph-and-export
bash scripts/update.sh
```

The script:

1. Uses the project Podman Compose workflow.
2. Creates the external network and database volume if missing.
3. Refuses to remove containers with unrecognized names or images.
4. Builds the application image.
5. Starts or reuses PostgreSQL and waits for its health check.
6. Applies migrations before replacing application containers.
7. Replaces only the application containers.
8. Waits for `/health` on the web service.

If migrations fail, the script stops before replacing application containers. The PostgreSQL data volume is not removed by the update.

### Docker Compose workflow

For an installation using Docker Engine and Docker Compose instead of Podman:

```bash
docker compose build
docker compose down
docker compose up -d --no-deps postgres redis
docker compose run --rm --no-deps migrate
docker compose up -d --no-deps web mqtt-ingestor ha-ingestor cleanup mcp
docker compose ps -a
curl -f http://localhost:8000/health
```

The `down` command above intentionally does not use `-v`. Never remove `hamqtt-postgres-data` or `hamqtt-app-data` during a normal update.

## Persistent data

The database is stored in the external volume configured by `POSTGRES_VOLUME`, normally `hamqtt-postgres-data`. Removing containers does not remove this volume.

Do not run the following unless a complete database reset is intended:

```bash
docker volume rm hamqtt-postgres-data
```

Back up the database before major maintenance or destructive testing.