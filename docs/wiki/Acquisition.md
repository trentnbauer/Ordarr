# Sonarr and Radarr

Phase 7 adds optional real Sonarr/Radarr v3 API adapters. Configure them in Settings
→ Sonarr / Radarr. API keys are encrypted with the same local vault as Plex tokens;
back up `credentials.key` with SQLite. Only trusted administrator-configured server
origins are accepted. HTTP requires explicit consent; redirects are refused and
metadata/link-local endpoints are blocked. Reverse-proxy subpaths are not supported.

Connecting validates the service name/version, discovers quality profiles/root
folders, reads existing media and paginates the queue. Choose the profile and root
explicitly before requesting anything. Status is cached; Refresh updates it through
a durable background job. The UI distinguishes monitored, queued, downloading,
missing and files-present states. Sonarr file counts are series totals, not exact
episode availability; only Plex indexing/file verification enables playlist items.

Open **Sonarr / Radarr requests** on a collection. Radarr accepts exact TMDB movie
identities; Sonarr accepts exact TVDB series identities from episode entries. Other
provider IDs require the administrator to edit/fork the canonical identity rather
than guessing a cross-reference. Lookup must return one exact provider match. Review
the confirmed title in request history and approve the effect before a request runs.

**Sonarr requests monitor/search the whole series, including episodes outside the
collection and future seasons.** They are not isolated episode downloads. Radarr
requests monitor/search a whole movie. Existing service media/settings are never
modified: an existing exact match completes the request without another search,
monitor change, or download. Ordarr never deletes service media or files.

Automatic requests are disabled by default and have two opt-ins: enable them on the
service, then opt in each collection and choose its Plex server. An eligible entry
must be explicitly missing in a complete Plex catalogue less than 24 hours old,
resolve to an exact supported provider identity, be absent from the service, pass
exclusions, and stay within the configured rolling 24-hour attempt limit (default 5,
range 1–100). Run Plex scans/syncs to keep the catalogue current. Automatic checks run
hourly. Approval is enabled by default for automatic proposals; disabling that control
explicitly authorizes eligible requests. Unchecking a collection opt-in removes it.

Requests deduplicate by connection and provider ID (intentional episode/movie repeats
do not generate extra requests). Exclusions list numeric TMDB movie or TVDB series
IDs. Manual requests obey the same exclusions and budget. Each attempt reserves a
durable audit row before sending the external POST. Policies/revisions are rechecked
immediately before the POST. Changing configuration invalidates pending approval until
it is explicitly reviewed again. An uncertain response is never automatically resent.
An interrupted job first reads the service; an existing exact match completes it,
otherwise it requires explicit review/retry. Explicit retries inspect again before
writing and consume another budget attempt. The request list shows the latest 100
intents; the database retains request and attempt history. Removing a connection is
local-only and also removes its local policies/history; preserve a backup if needed.

## API evidence and validation limits

Adapters follow the official repository OpenAPI specifications retrieved 2026-11-14:
- [Sonarr v3 spec](https://github.com/Sonarr/Sonarr/blob/develop/src/Sonarr.Api.V3/openapi.json)
- [Radarr v3 spec](https://github.com/Radarr/Radarr/blob/develop/src/Radarr.Api.V3/openapi.json)

GET `/api/v3/system/status`, `/qualityprofile`, `/rootfolder`, `/movie` or `/series`,
`/queue?page=…&pageSize=100`, and exact `/movie/lookup?term=tmdb:…` or
`/series/lookup?term=tvdb:…`; POST `/movie` or `/series` with explicit quality/root,
monitoring and search options. No arbitrary command, delete, or existing-media update
API is called. Fixture tests cover both production adapters, scope, defaults, choices,
approvals, limits, exclusions, deduplication and uncertain-response recovery. Browser
coverage exercises Radarr connection/discovery, confirmation/approval, and a background
request. No live Sonarr/Radarr instance was available; version-specific compatibility,
real download/search effects and permissions still require disposable live checks.
