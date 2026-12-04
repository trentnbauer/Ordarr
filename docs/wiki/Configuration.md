# Configuration

Native defaults are `127.0.0.1:8080` and persistent storage in `./data`. Docker Compose uses `/data` inside its named volume.

| Variable | Native default | Purpose |
| --- | --- | --- |
| `ORDARR_ADDR` | `127.0.0.1:8080` | HTTP listen address; Compose uses `0.0.0.0:8080` inside container |
| `ORDARR_DATA_DIR` | `./data` | Persistent SQLite directory; Compose uses `/data` |
| `ORDARR_SECURE_COOKIES` | `false` | Set `true` for access through HTTPS |
| `ORDARR_BIND_IP` | `127.0.0.1` | Compose host publication address |
| `ORDARR_PORT` | `8080` | Compose host port |
| `TZ` | `Etc/UTC` in Compose | Runtime time zone |

Before exposing beyond a trusted local connection, put Ordarr behind an HTTPS reverse
proxy and enable secure cookies. Preserve the original `Host` header. Ordarr does not
trust `X-Forwarded-*` headers; secure-cookie configuration explicitly indicates HTTPS
for form-origin checks. There is no public registration, password recovery, or password
change UI yet. Keep credentials in a password manager. Losing the password currently
requires restoring a known usable backup or a separate recovery implementation; do not
remove the database to reset authentication on an instance with data you need.

Sessions expire after 24 hours, are hashed in SQLite and revoked on logout. At most 20
sessions are retained. Authentication POSTs are limited to five per source IP per minute;
behind a reverse proxy clients share the proxy's limit. Limits reset on restart. Logs
contain fixed lifecycle/error events, never request bodies, credentials, or cookies.

## Export the running deployment to Compose

In Settings → Instance, choose **Export Compose .env**. The authenticated download
contains only `ORDARR_BIND_IP`, `ORDARR_PORT`, `ORDARR_IMAGE`,
`ORDARR_SECURE_COOKIES` and `TZ`. The Compose example passes the selected publication
settings/image into Ordarr so the export reflects its launcher configuration rather
than guessing from the container's internal listen address.

Use the downloaded file with the repository's Compose file:

```sh
docker compose --env-file ordarr.env up -d
```

Shell environment variables still take precedence over env-file values. When built
locally, keep the corresponding local image or allow Compose to build it from this
checkout; a local development tag is not necessarily published to a registry.

This file configures deployment, not the application database. Preserve/restore the
persistent volume (SQLite plus `credentials.key`) for collections, service connections,
credentials, approvals and policies. The export intentionally does not dump arbitrary
process variables, service tokens, encryption keys, or host data-directory paths.
Container listen/data paths remain defined by Compose. Launchers other than the
supplied Compose example can pass the same metadata variables; without them, host
bind/port default to loopback/8080 and must be reviewed before importing.
