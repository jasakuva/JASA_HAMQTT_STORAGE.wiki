# Installation

## Prerequisites

- Git
- Podman with `podman-compose`
- Python 3.12+ for local development commands

## First deployment

```bash
git clone https://github.com/jasakuva/JASA_HAMQTT_STORAGE.git
cd JASA_HAMQTT_STORAGE
git checkout v0.3.2
cp .env.example .env
```

Edit `.env` and set a strong `POSTGRES_PASSWORD`. For a Linux host serving trusted LAN clients, keep the default `POSTGRES_BIND_IP=0.0.0.0` and restrict TCP port `5432` in the host firewall.

Start the stack:

```powershell
podman machine start
podman-compose up -d --build
```

On Windows, the supplied update command is also suitable for first installation:

```powershell
update-hamqtt.cmd
```

On Linux, use `bash scripts/update.sh` from the checked-out release.

Open the web UI at `http://localhost:8000`. The default MCP endpoint, when enabled, is `http://localhost:8001/mcp`.

## Verify the deployment

```powershell
podman-compose ps -a
curl.exe http://localhost:8000/health
podman-compose logs --tail 100 web
```

For Windows Podman installations, use the supplied command files from the project directory:

```text
start-hamqtt.cmd   Start PostgreSQL, Redis, migrations, and application services
update-hamqtt.cmd  Build and update the stack without deleting named volumes
```

Both commands use `podman-compose`, wait for dependency health, and preserve persistent data.