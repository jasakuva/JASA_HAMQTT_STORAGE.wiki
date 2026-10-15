# HA MQTT Store 0.3.1

Release date: 2026-10-15

## Highlights

- Settings split into **Authentication**, **Data sources**, **Logs**, and
  **Backups** subpages.
- Direct bookmarkable settings URLs and active tab navigation.
- Existing `/settings` and `/logs` routes preserved.
- MCP configuration moved to **Settings → Data sources**.
- PostgreSQL 17-compatible pgBackRest backup service.
- WAL archiving and pgBackRest stanza/check operations validated.
- Backup worker corrected to avoid unsupported `--output=json` usage.
- Detailed backup error reporting and regression coverage added.

## Backup operations

Configure full and differential schedules under **Settings → Backups**. The
page shows recent backup status, completion times, repository size, and error
details. Manual full and differential runs can be queued from the same page.

See the repository's [backup guide](https://github.com/jasakuva/JASA_HAMQTT_STORAGE/blob/0.3.1/docs/BACKUPS.md)
for repository configuration, validation commands, and restore safety.

## Upgrade

```bash
git fetch origin
git checkout v0.3.1
bash scripts/update.sh
```

The update workflow runs migrations before application services and preserves
the PostgreSQL data volume, application data volume, and backup repository.
Never use `down -v` during a routine upgrade.

## Validation

- 28 automated tests passing.
- Python compilation passing.
- Documentation validation passing.
- Compose configuration passing.
- `git diff --check` passing.

## Known limitations

This release remains intended for controlled local/LAN deployments. Fine-grained
authorization, HTTPS/TLS deployment, login throttling, audit logging, external
secret management, and authenticated MCP transport remain security work items.