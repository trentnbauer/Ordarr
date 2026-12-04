# Foundation decisions

Current implementation extends through Phase 7: complete Plex catalogues and exact
matching, managed playlist reconciliation, durable jobs, portable files/subscriptions,
and guarded Sonarr/Radarr requests. See [Playlist sync](Playlist-sync),
[Portable format](Portable-format) and [Acquisition](Acquisition). The milestone notes
below record decisions as they were made; earlier future-work statements are historical.


- Use Go, server-rendered `html/template` forms, embedded CSS, and SQLite. HTMX is
  unnecessary for setup and authentication and can be introduced when collection
  editing needs progressive enhancement. There is no frontend build dependency.
- Use `mattn/go-sqlite3` with CGO and bundled SQLite. This adds a C build requirement
  but uses the established SQLite driver. A Debian builder/runtime pair supplies
  compatible libc without a separate database service. Reconsider pure-Go SQLite
  only with measured deployment benefits.
- Keep migrations embedded and transactional, enable foreign keys, WAL journaling,
  full synchronous writes, a five-second busy timeout and one database connection.
  Database files are mode 0600 and newly created data directories are 0700.
- The administrator table has a database-enforced singleton key. Concurrent setup
  requests cannot create a second administrator. First-run setup must happen on a
  trusted connection before allowing others to reach the instance.
- Passwords use bcrypt's default cost and enforce its 72-byte input limit. Sessions
  use 256-bit random opaque tokens, store only SHA-256 hashes, expire absolutely
  after 24 hours and are explicitly revoked. Cookie sessions are HttpOnly and
  SameSite=Strict, with Secure enabled by explicit HTTPS deployment configuration.
- Require same-origin POSTs when an Origin header is present, and a random double
  submit CSRF cookie/form token on every POST, including login and setup. Requests
  have bounded form bodies and HTTP timeouts. No credential values enter logs.
- Settings currently displays actual instance/account state. There are no fake
  media connections or inactive collection controls. Plex authorisation will remain
  separate from the local administrator login.
- Keep automatic acquisition and all post-MVP integrations out of this milestone.
- Licensing remains reserved to the repository owner: no open-source licence is
  added or implied. An owner-selected licence is an open release decision.

## Still open

Password change/recovery, bootstrap provisioning beyond trusted local setup, public
release licensing, Plex sign-in/live-server verification, external key management/rotation,
provider metadata lookup, and live Plex test access belong to subsequent work. No
Plex credentials are required for the foundation. Follow TODO.md in phase order.

## Canonical collection editor

- Migration 002 adds collections and stable ordered entries without touching existing
  administrator/session rows. Entries have individual random IDs; provider IDs are
  deliberately non-unique so repeated media remains separate. Positions are unique
  within each collection and are updated transactionally without deleting retained rows.
- Manual media identity is provider + movie ID or provider + series ID + season/episode.
  Labels are editable and never used to guess matches. Availability remains unmatched
  until a real destination adapter verifies it. Season counts are explicit, and ranges
  expand deterministically. Alternate numbering requires explicit user input.
- Every collection mutation requires its current revision. SQLite serialises the
  transaction and rejects stale edits with HTTP 409. Forking also checks the revision.
  A fork is an independent local copy with new entry IDs, not a subscription; source
  deletion retains its provenance string. Import/subscription policy follows in Phase 5.
- Bulk moves preserve canonical relative order among selected entries. The target
  position is interpreted after removing those entries. Deletion is explicit.
- Ordinary forms and Up/Down ordering work without JavaScript. Native drag-and-drop
  uses a visible drop marker and submits the complete sequence; the server rejects
  missing, duplicate or foreign entry IDs. Cancelled drags never mutate the sequence.
  Keyboard moves restore focus to the moved entry. A reserved live-status area avoids
  shifting drop targets when dragging begins.
- Bound collections to 1,000 entries and one expansion to 200 episodes. Collection
  forms have a bounded 128 KiB body (authentication remains 8 KiB). Search uses literal
  SQLite matching and a 20-item page; provider lookup is deferred to real adapters.
- When destination matching is added, editing media identity must invalidate its old
  match; changing labels or positions must retain the same canonical entry identity.

## Manual Plex connectivity

- Migration 003 stores independent named server connections and the last complete
  library snapshot. Connection/token updates and library replacement commit together;
  failed rechecks keep old data with a recorded failure. Revisions reject stale writes.
- The real adapter is read-only. It verifies root metadata and accessible libraries,
  pins the machine identifier, preserves platform proxies/TLS and never follows
  redirects or arbitrary response URLs. Private/loopback destinations are required
  for self-hosted Plex; link-local/metadata destinations are rejected. Proxy-side DNS
  and destination access remain subject to the proxy's controls.
- A token is sent only in its configured server's header. Blank token retention is
  allowed only at the same URL; changing that address requires explicit credentials.
  HTTPS remains verified, and plaintext HTTP requires explicit operator consent.
- AES-256-GCM ciphertext uses a fresh nonce and AAD bound to the connection ID. The
  atomically generated 0600 key lives at `<data directory>/credentials.key`, separately
  from SQLite in the same persistent volume. Database-only exposure does not reveal
  tokens; host/whole-volume compromise remains outside this protection. Backups must
  retain both. Missing keys with existing credentials fail startup rather than replacing
  them. Key rotation is not implemented. Standard Linux hard links and directory fsync
  are required for atomic first-run key publication.
- Successful server reads do not establish Plex account identity, ownership or write
  permissions. No user/owner identity is inferred from server-owner metadata. Account
  sign-in, user discovery, media matching and publishing remain separate milestones.
- API assumptions and remaining live checks are recorded in [Plex API evidence](Plex-API). Production
  never substitutes a fixture service; only tests run disposable HTTP fixtures.

## Plex account authorisation

- Migration 004 adds one verified Plex account, encrypted pending device/PIN attempts
  and explicit account/resource bindings on server connections. Local Ordarr sessions
  and Plex identity remain separate. No username/password are sent from Ordarr to Plex.
- Use the documented strong PIN + public Ed25519 JWK flow. Poll with a short-lived
  signed device assertion; verify the returned JWT with the user API, then fetch
  server resources. Never trust JWT identity claims locally. Decoded expiry is only
  a scheduling hint and is bounded; malformed/legacy responses fail closed.
- Attempts are encrypted, session-bound, max ten minutes, throttled to one poll per
  two seconds and limited to five pending sessions. They are consumed atomically
  after authorisation and removed on logout/cancellation/expiry cleanup. A GET can
  render an attempt but cannot complete authorisation or poll a vendor API.
- Account JWTs and device keys go only to fixed Plex account endpoints; the user
  explicitly selects a validated resource origin, which receives only its server
  access token. A selected PMS machine ID must equal the authorised resource ID.
- Credentials/resources replace atomically with revision checks. Refresh uses the
  documented nonce + signed device JWT exchange, verifies identity again and preserves
  old state on failure. Linked server operations refresh within 15 minutes of expiry
  and reverify resources on demand. There are no idle refresh jobs.
- Reauthorisation can rotate the device key only for the same Plex user. It preserves
  local linked IDs and snapshots, updates their device identifier transactionally,
  and marks them for recheck. Switching users requires explicit account disconnect;
  that local action removes only account-linked servers and pending attempts, never
  manual connections, canonical entries or Plex media/playlists/devices.
- Device keys, account/resource tokens and PIN codes use the existing encrypted vault,
  with bindings per account/attempt. Missing keys fail closed for accounts or active
  attempts as well as manual connections. Already-expired attempts do not require
  regeneration of their obsolete key. Account resources are bounded at 50 servers
  and 20 addresses per server. No untrusted response address is followed implicitly.
- API origins are fixed in production. HTTP fixtures replace only the transport in
  tests; production exposes no environment setting for simulated account endpoints.

## Paged Plex metadata browsing

Migration 005 adds a per-connection/library last-good page and bounded offset history.
Only a CSRF-protected POST fetches data; GET renders local cache. Source connection
revisions and cache revisions are checked before network work and again at commit.
Account-linked requests use verified resource tokens. Failure updates status only;
metadata is replaced atomically after a valid response. A successful library-list
refresh removes caches for sections no longer accessible; connection removal cascades
all its page caches. Canonical collection rows are never read as availability inputs
or modified by this browser.

The adapter uses the documented section `/all` endpoint with movie type 1 or episode
type 4, pagination headers/parameters and no assumed unsupported sort field. It rejects
malformed, duplicate, oversized or wrong-type metadata. Container counts support both
JSON numbers and quoted decimal integers used in Plex's examples. Unknown optional
fields are ignored, so local media file paths are not retained. No complete catalogue
or consistent cross-page snapshot is claimed; matching needs its own validation.
