# HA MQTT Store 0.3.3

Release date: 2026-10-18

## Highlights

- Secure browser-driven validation, recovery, and rollback for portable
  PostgreSQL dumps.
- Unified `hamqtt.sh` launcher for Podman and Docker source checkouts.
- Published `linux/amd64` application, PostgreSQL/pgBackRest, and backup images.
- Self-contained Linux Docker installer downloaded directly from `master`.
- `latest` is the installer's default image tag; fixed versions remain optional.
- Improved backup scheduling stability and diagnostics.

## Install on a new Linux Docker host

```bash
wget -O install-hamqtt.sh \
  https://raw.githubusercontent.com/jasakuva/JASA_HAMQTT_STORAGE/master/deploy/install.sh
chmod +x install-hamqtt.sh
./install-hamqtt.sh
```

To install this exact image version:

```bash
./install-hamqtt.sh --version 0.3.3
```

The installer creates `./jasa_hamqtt_storage`, generates secrets and deployment
files, pulls images, initializes pgBackRest, runs migrations, and starts the
stack. It does not overwrite an existing installation or delete named volumes.

## Upgrade an existing source checkout

```bash
git fetch origin
git checkout v0.3.3
./hamqtt.sh update
```

Never use `down -v` for a routine update. Preserve `hamqtt-postgres-data`,
`hamqtt-app-data`, and the backup repository.

## Recovery safety

Uploaded dumps are recorded under opaque IDs, checked with SHA-256, and
validated with PostgreSQL 17 before selection. Recovery requires the current
administrator password and the exact confirmation phrase. The coordinator
creates a verified rollback dump before replacing the database, enters
maintenance mode, restores the selected dump, runs migrations, and attempts an
automatic rollback if restore or migration fails.

## Validation

- 53 automated Python tests passed.
- Python compilation and documentation validation passed.
- Root and standalone deployment Compose rendering passed.
- Installer regression coverage was added; whitespace checks passed. The Bash
  test requires a Linux or functional Bash environment.

## Known limitations

Published images currently target `linux/amd64`. The single-file installer
requires Linux, Docker Engine, Docker Compose v2, and `sudo` for a non-root user
when assigning backup-directory ownership. It is intended for a new installation;
use the update workflow for an existing deployment.