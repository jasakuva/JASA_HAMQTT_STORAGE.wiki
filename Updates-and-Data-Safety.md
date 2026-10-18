# Updates and Data Safety

## Recommended update

```bash
git fetch origin
git checkout v0.3.3
./hamqtt.sh update
```

The script:

1. Uses one selected Podman or Docker workflow; Podman with `podman-compose`
   remains canonical for source checkouts.
2. Creates the external network and database volume if missing.
3. Refuses to remove containers with unrecognized names or images.
4. Builds the application image for a source checkout, or pulls published images
   when using `update-from-github.sh`.
5. Starts or reuses PostgreSQL and waits for its health check.
6. Applies migrations before replacing application containers.
7. Replaces only the application containers.
8. Waits for `/health` on the web service.

If migrations fail, the script stops before replacing application containers. The PostgreSQL data volume is not removed by the update.

The canonical container engine is Podman and the canonical Compose command is `podman-compose`. Do not mix Podman and Docker commands within the same installation or recovery workflow.

## Persistent data

The database is stored in the external volume configured by `POSTGRES_VOLUME`, normally `hamqtt-postgres-data`. Removing containers does not remove this volume.

Do not run volume-removal commands unless a complete database reset is intended. In particular, never use `down -v` during a routine update and preserve `hamqtt-postgres-data`, `hamqtt-app-data`, and the configured backup repository.

Back up the database before major maintenance or destructive testing.