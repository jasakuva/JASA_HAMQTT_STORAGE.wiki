# Installation

## Prerequisites

- Git
- Docker Engine with Docker Compose v2, or Podman with a Compose-compatible provider
- Python 3.12+ for local development commands

## First deployment

```bash
git clone https://github.com/jasakuva/JASA_HAMQTT_STORAGE.git
cd JASA_HAMQTT_STORAGE
git switch --track origin/graph-and-export
cp .env.example .env
```

Edit `.env` and set a strong `POSTGRES_PASSWORD`. For a Linux host serving trusted LAN clients, keep the default `POSTGRES_BIND_IP=0.0.0.0` and restrict TCP port `5432` in the host firewall.

Start the stack:

```bash
docker compose up -d
```

The supplied update script is also suitable for first installation:

```bash
bash scripts/update.sh
```

Open the web UI at `http://localhost:8000`. The default MCP endpoint, when enabled, is `http://localhost:8001/mcp`.

## Verify the deployment

```bash
docker compose ps
curl http://localhost:8000/health
docker compose logs --tail=100 web
```

With Podman, replace `docker compose` with the available `podman compose` command.

For Windows Podman installations, use the supplied command files from the project directory:

```text
start-hamqtt.cmd   Start PostgreSQL, Redis, migrations, and application services
update-hamqtt.cmd  Build and update the stack without deleting named volumes
```

Both commands use `podman-compose`, wait for dependency health, and preserve persistent data.