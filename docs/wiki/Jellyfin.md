# Jellyfin — discovery and matching

The first Phase 8 milestone is read-only: connect a verified Jellyfin user, discover
accessible video libraries, scan a complete catalogue, and resolve canonical entries
by exact provider IDs or an explicit manual mapping. **Jellyfin playlist publishing
and playback verification are not implemented yet.** No live Jellyfin server has been
configured or tested; fixture success does not establish real-server compatibility.

## Setup and use

Open Settings → Jellyfin. Enter the server origin, a connection name and an existing
**user access token** for the intended Jellyfin user. Do not enter a Jellyfin password.
A server API key without a user is unsuitable: the adapter verifies `/Users/Me`,
requires an enabled user with media playback permission and binds the connection to
that user and server identity. Local Ordarr authentication remains separate. HTTP
requires explicit consent; HTTPS certificates are checked and redirects are refused.
Only an origin is supported, not reverse-proxy URL subpaths.

Tokens are AES-GCM encrypted in SQLite with connection-specific associated data.
They are never put in URLs, returned in forms, or included in error details. A saved
Jellyfin credential alone prevents startup from generating a replacement for a lost
`credentials.key`. Back up the key and consistent database together. Removing a
connection deletes its local credentials/catalogue/mappings, without contacting or
modifying Jellyfin. Token replacement/user switching currently means creating a new
connection; rechecking refuses a different server/user rather than silently rebinding.

Run **Scan Jellyfin catalogue**. The durable background job fetches all accessible
movie/episode pages, verifies the server/user and library topology again, and publishes
a complete generation atomically. Failure retains the last complete generation. A
connection recheck increments its revision and requires a new scan before matching;
old-permission catalogues are not treated as current. Topology changes require an
explicit recheck. Limits: 100 records/page, 50,000 items total, 1,000 views, 4 MiB per
response, 10 seconds per request and 10 minutes per background job. Item IDs must be
UUIDs; inconsistent totals, offsets, duplicates and unexpected item types fail the
scan. As with Plex, an in-progress library mutation is not a transactional snapshot;
stable-count substitutions cannot all be detected. No availability is inferred from
a partial scan.

On a collection, choose **Match with Jellyfin**. Movies match exact TMDB/TVDB/IMDb IDs;
episodes match a **series** provider ID plus season and episode, including season-zero
specials. The scanner fetches series metadata once per series per scan; it never
mistakes an episode's own provider ID for its series ID. Conflicting provider values,
absent numbering and multiple candidates require manual resolution. Titles never
silently decide a match. Retained entries and deliberate repeats stay in canonical order.

- **matched:** exact identity or explicit mapping exists, but playback is unverified.
- **missing:** no exact record exists, or Jellyfin reports offline/virtual/placeholder
  media or denies playback.
- **unmatched:** possible records lack identity/numbering, or more than one exact
  candidate exists.

Enter an exact indexed Jellyfin item UUID to resolve an entry (alternate numbering
is allowed); blank restores provider matching. The selected item must have the same
media kind and exist in the current complete catalogue. Mappings are bound to the
canonical identity and stop applying after provider/numbering edits. The page lists
up to 200 indexed IDs for reference; use Jellyfin to locate further item IDs. Server
file paths and media-source payloads are discarded rather than persisted.

## API evidence and next work

Reviewed [official stable OpenAPI](https://api.jellyfin.org/openapi/jellyfin-openapi-stable.json)
(version 12.4.0 as retrieved 2026-11-14 Sydney). Implemented reads:

- `/System/Info/Public`, `/Users/Me`, `/UserViews?userId=…`.
- `/Items?userId=…&parentId=…&recursive=true&includeItemTypes=Movie,Episode`
  with provider fields, `startIndex`, `limit`, `sortBy=SortName` and ascending order.
- `/Items/{seriesId}?userId=…&fields=ProviderIds` for series identities.

The `Authorization: MediaBrowser … Token="…"` header carries the user token. Views
other than supported video/mixed folder categories are displayed but not scanned.
No external Jellyfin write endpoint is called in this milestone.

The documented future playlist API differs from Plex: POST `/Playlists`, GET/POST/
DELETE `/Playlists/{playlistId}/Items`, and POST
`/Playlists/{playlistId}/Items/{itemId}/Move/{newIndex}`. Removal uses **playlist entry
IDs**, not media IDs. Owner/permission verification must use the playlist/user API,
not assume that a token with library access can edit an arbitrary playlist. The API
exposes `mediaType=Video`, but mixed movie/episode order, intentional repeats, item
insertion/movement/deletion and interrupted-write recovery still need adapter tests
and optional disposable live checks. Playback info alone must be evaluated before
claiming readable playable files; indexed metadata/path presence is insufficient.

Pending: safe managed-playlist creation/reconciliation, persisted remote ownership
and sequences, playback checks, missing-then-available insertion and live compatibility.
