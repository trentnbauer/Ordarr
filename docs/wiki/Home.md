# Ordarr wiki

Welcome to the Ordarr wiki! Ordarr is a self-hosted watch-order manager for movies and individual TV episodes.

## Using Ordarr

- [Getting started](Getting-started): Docker installation and first administrator setup.
- [Collections](Collections): editing, repeated entries, ranges and ordering.
- [Plex setup](Plex-setup): manual connections, account sign-in and server selection.
- [Matching and playlist sync](Playlist-sync): availability, ownership and recovery.
- [Portable format](Portable-format): import/export and subscription policies.
- [Jellyfin](Jellyfin): user-scoped discovery, scans and matching (publishing pending).
- [Sonarr / Radarr](Acquisition): optional requests, approvals and automation.
- [Library browser](Library-browser): fetch and page movies or individual episodes.
- [Configuration](Configuration): environment variables, HTTPS and deployment settings.
- [Security and backups](Security-and-backups): credentials, persistent data and recovery.

## Development

- [Development](Development): toolchain, checks, browser tests and contribution guidance.
- [Architecture](Architecture): implementation decisions and open questions.
- [Plex API evidence](Plex-API): API contracts, authentication and verification limits.
- [Validation](Validation): executed tests, migrations and resource measurements.
- [Implementation checklist](https://github.com/trentnbauer/Ordarr/blob/main/TODO.md).

This is an early development build. See the checklist and validation pages for completed features and remaining live Plex verification.

## Current status and expectations

**Development / not yet a verified working release.** The repository README explicitly labels Ordarr **NOT IN A WORKING STATE**. Features described throughout this wiki may be implemented or partially tested without having passed an end-to-end test against live Plex and other integrations. The [Validation](Validation) page records individual tests; check the [implementation checklist](https://github.com/trentnbauer/Ordarr/blob/main/TODO.md) before relying on any integration.

Before connecting a real library, use a disposable test setup and back up your media-server playlists and Ordarr data. The [Security and backups](Security-and-backups) guide describes the persisted data.

## Screenshots

No verified UI screenshots are currently stored with this repository's wiki documentation. Add screenshots only after confirming the screen matches the running development build.
