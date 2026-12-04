# Security and backups

## Credential storage


Sonarr/Radarr API keys, Plex tokens, Ed25519 private keys, pending PIN codes and server resource credentials are AES-256-GCM encrypted in SQLite with fresh nonces and connection-bound
associated data. The 32-byte `credentials.key` is generated atomically in the persistent
data directory, mode 0600. It must be backed up **with the matching database** and
kept private. Startup refuses to replace a missing key when saved credentials exist,
or to use a corrupt, symlinked or group/world-accessible key file. There is no automatic
key rotation/recovery yet. Restore the original key and database rather than inventing
a replacement key.

This protects a database-only disclosure; it does not protect against someone who can
read both the key and database or control the host. The key is in the same named volume
for reliable self-hosted persistence. Back up the whole stopped volume, including key,
database and any SQLite sidecars. Restoring a backup can also restore then-valid
Ordarr sessions and Plex tokens; protect backups and revoke credentials when needed.
The application never returns account/server tokens or private keys in rendered forms and uses fixed external-error
messages instead of logging request headers, response bodies or credential values.

## Backups and migrations

Stop Ordarr before making a filesystem backup of the named volume (including database,
WAL, shared-memory files, and `credentials.key`). Back up to a separate protected location, restart, and
verify health. Restore into an empty volume owned by UID 10001 with the service stopped.
A consistent SQLite backup API can be added later for online backups; copying a live
SQLite database file alone is unsafe.

Migrations run transactionally on startup and record `PRAGMA user_version`. Newer,
unsupported schema versions fail startup rather than attempting a downgrade. Back up
before upgrading. Do not run different application versions against the same volume.


See [Validation](Validation) for executed checks and measured resource usage.
