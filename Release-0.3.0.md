# HA MQTT Store 0.3.0

Release date: 2026-10-12

## Highlights

- Redis-backed live MQTT feed and sampled Home Assistant dashboard snapshot.
- Interactive Plotly historical graphs for Home Assistant entities and MQTT fields.
- CSV export for historical series.
- Compact dashboard layout and custom browser-tab favicon.
- Windows `start-hamqtt.cmd` and `update-hamqtt.cmd` operational commands.
- Linux-style `scripts/update.sh` workflow and documented Docker Compose equivalent.
- Safe updates that preserve PostgreSQL and application data volumes.

## Authentication

- First-run account setup at `/setup`.
- Password hashing and session-based login/logout.
- CSRF protection for state-changing forms.
- Session invalidation when credentials change.
- Unauthenticated `/health` endpoint retained for container checks.
- Production hardening limitations documented in `docs/SECURITY_TODO.md`.

## Upgrade

```bash
git fetch origin
git switch graph-and-export
git pull --ff-only origin graph-and-export
bash scripts/update.sh
```

For Docker Compose, follow the non-destructive workflow in [[Updates-and-Data-Safety]]. Never use `docker compose down -v` during a normal update.