# Getting started

```sh
cp .env.example .env
docker compose up -d --build --wait
```

Open your host's port 8080 and create the first administrator. The default publication
is loopback only (`127.0.0.1`). For a remote host, use an SSH tunnel during first-run
setup. The first successful setup creates the sole administrator; setup then closes.
Use a unique password of 12–72 **bytes** (bcrypt's input limit).

Data lives in the `ordarr-data` named volume at `/data/ordarr.db`. Container replacement
preserves it. `docker compose down` preserves it; **`docker compose down -v` deletes it**.
The runtime runs as UID/GID 10001, drops capabilities, and has a read-only root filesystem.
Bind-mounted data directories must be writable by that user.

```sh
docker compose logs --tail=100 ordarr
docker compose exec ordarr /usr/local/bin/ordarr healthcheck
docker compose down
```

The locally built image tag is `ordarr:0.8.0-dev`; development registry candidates are published by the version-tag workflow.

See [Configuration](Configuration) for network/HTTPS settings and [Security and backups](Security-and-backups) before upgrading.


The current published release is `v0.1.0` (including Compose environment export and read-only Jellyfin discovery/matching):

```sh
ORDARR_IMAGE=ghcr.io/trentnbauer/ordarr:0.1.0 docker compose up -d --no-build --wait
```

This uses the native amd64/arm64 images tested by GitHub Actions. Wait for the
[container workflow](https://github.com/trentnbauer/Ordarr/actions/workflows/release.yml)
to complete before pulling a newly created tag. See release notes for compatibility
limits. Registry access may require GitHub package authentication depending on the
package's visibility. The local quick-start build above remains available.
