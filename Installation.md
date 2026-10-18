# Installation

## Recommended Linux Docker installation

For a new Linux host with Docker Engine and Docker Compose v2, download the
self-contained installer from `master` with `wget`:

```bash
wget -O install-hamqtt.sh \
  https://raw.githubusercontent.com/jasakuva/JASA_HAMQTT_STORAGE/master/deploy/install.sh
chmod +x install-hamqtt.sh
./install-hamqtt.sh
```

Or use `curl`:

```bash
curl -fsSLo install-hamqtt.sh \
  https://raw.githubusercontent.com/jasakuva/JASA_HAMQTT_STORAGE/master/deploy/install.sh
chmod +x install-hamqtt.sh
./install-hamqtt.sh
```

The default image version is `latest`. To install version 0.3.3 explicitly:

```bash
./install-hamqtt.sh --version 0.3.3
```

The installer creates `./jasa_hamqtt_storage`, generates protected secrets and
all required deployment files, creates persistent Docker resources, pulls the
published images, initializes pgBackRest, runs migrations, starts the services,
and verifies health. It refuses to overwrite an existing installation.

Open `http://localhost:8000` after installation. Run management commands from
the generated directory:

```bash
cd jasa_hamqtt_storage
docker compose --project-name hamqtt-store ps -a
docker compose --project-name hamqtt-store logs --tail 100 web
```

Do not use `docker compose down -v`; the named PostgreSQL and application-data
volumes contain persistent data.

## Source-checkout deployment

## Prerequisites

- Git
- Podman with `podman-compose`
- Python 3.12+ for local development commands

## First deployment

```bash
git clone https://github.com/jasakuva/JASA_HAMQTT_STORAGE.git
cd JASA_HAMQTT_STORAGE
git checkout v0.3.3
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

On Linux, use `./hamqtt.sh update` from the checked-out release.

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