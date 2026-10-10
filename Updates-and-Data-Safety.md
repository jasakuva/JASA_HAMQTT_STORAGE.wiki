# Updates and Data Safety

## Recommended update

```bash
git pull origin master
bash scripts/update.sh
```

The script:

1. Detects Docker Compose or Podman Compose.
2. Creates the external network and database volume if missing.
3. Refuses to remove containers with unrecognized names or images.
4. Builds the application image.
5. Starts or reuses PostgreSQL and waits for its health check.
6. Applies migrations before replacing application containers.
7. Replaces only the application containers.
8. Waits for `/health` on the web service.

If migrations fail, the script stops before replacing application containers. The PostgreSQL data volume is not removed by the update.

## Persistent data

The database is stored in the external volume configured by `POSTGRES_VOLUME`, normally `hamqtt-postgres-data`. Removing containers does not remove this volume.

Do not run the following unless a complete database reset is intended:

```bash
docker volume rm hamqtt-postgres-data
```

Back up the database before major maintenance or destructive testing.