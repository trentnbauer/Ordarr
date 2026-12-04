# Development validation

## Foundation milestone (historical)

Validated in the managed Linux amd64 development environment on 13 November 2026.
Native compiler: Go 1.27.4, GCC 14.2.0. Docker builder: Go 1.25 on Debian Bookworm.
Docker daemon: 29.9.2; Compose: 2.40.3.

### Foundation checks

- `make check test build`: formatting, `go vet`, race-enabled tests and native build
  passed. Ten top-level Go tests ran across the application and SQLite packages;
  the CSRF test additionally runs five invalid-request subtests.
- SQLite checks exercise first migration, repeat startup, durable administrator and
  sessions, singleton enforcement under concurrency, expiry/revocation, bounded
  retention, rollback after a failed migration and rejection of newer schemas.
- HTTP checks exercise setup/login/logout, bad credentials, input validation,
  request-size limits, CSRF, wrong-origin rejection, HTML escaping, secure cookie
  flags, rate-limit expiry and an unavailable database health response.
- `python3 scripts/smoke.py`: passed against the compiled binary. It restarts the
  process with the same SQLite directory and browser cookies, confirms persisted
  authentication, checks revocation and signs in again. Both shutdowns exited zero
  and logged successful graceful shutdown.
- `CHROMIUM_PATH=/usr/bin/chromium node scripts/browser-smoke.cjs`: passed real
  browser form submission, navigation, failed/successful login and a 390-pixel
  mobile layout without horizontal overflow; desktop and mobile screenshots were
  inspected. Browser testing caught and fixed a referrer-policy issue that made
  same-origin form POSTs send a null Origin in Chromium.

- Docker image build passed with CGO and a non-root Debian runtime. The final image
  `sha256:c001255a3c9bb7cd7210cc7b4c83c0142ee8ca0d238180000d7eb6bbe8ff123e`
  passed `python3 scripts/smoke.py --compose`: container replacement retained both
  administrator and session data; logout invalidated the old token; both container
  shutdowns exited zero and logged graceful shutdown. The isolated test volume was
  removed afterwards.
- The normal Compose project is running healthy, bound to loopback port 8080 with
  its own named volume and no administrator pre-created. Functional health and
  first-run setup responses returned HTTP 200. Environment configuration was not
  modified or published.

### Foundation resource sample

With the foundation idle on its first-run screen, no administrator/media configured,
5 available CPU cores and 32 GiB reported memory, run:

```sh
python3 scripts/measure.py
```

The final local image occupied **86,913,914 bytes (82.89 MiB)** according to
`docker image inspect` (local image size, not a compressed registry download).
The application PID 1 reported **12,216 KiB RSS (11.93 MiB)** in `/proc/1/status`.
Three consecutive five-second process CPU samples were **0.000%, 0.000%, 0.000%**
of one CPU core at the kernel tick resolution; this does not establish zero CPU
usage over longer workloads.

Nested Docker reported about 3.22 GiB in `docker stats`, while the process cgroup
path was `0::/` and its visible `memory.current` included the outer environment.
These cgroup counters are not isolated application measurements in this runtime,
so the figures above use process RSS and process CPU ticks instead. Re-measure
container-level usage on a host with dedicated container cgroups before setting
production resource limits. Samples exclude compilation and startup hashing.

## Collection editor milestone

Validated on 13 November 2026 in the same managed Linux amd64 environment:

- `make check test build` passed: formatting, `go vet`, **18 top-level tests** with
  race detection, and the native build. New cases cover deterministic episode/season
  expansion, specials, repeated identifiers with separate entry IDs, editing, bulk
  movement/removal, full-sequence validation, copy independence, filtering/pagination
  and the 1,000-entry bound. Existing authentication tests remain passing.
- A forced SQLite trigger failure during reorder verified rollback of all positions
  and the revision. Two simultaneous edits with the same revision produced exactly
  one success and one conflict. A retained entry referenced from another table
  survived reorder without being deleted/recreated.
- A schema-1 database containing an administrator and session upgraded to schema 2
  without losing either. Collections and their stable IDs survived closing/reopening
  the database.
- Native and Compose smoke tests passed with a mixed movie/specials sequence and a
  deliberate repeat. The same five IDs in the same order survived process/container
  replacement. Logout revocation, sign-in and graceful shutdown also passed.
- The Chromium browser test passed creation, movie editing, inclusive ranges, repeats,
  keyboard movement with focus restoration, real native drag ordering and reload,
  cancelled-drag recovery, bulk move/removal, independent fork/deletion, search/filter
  and mobile overflow checks. Whole-season addition and movie editing also passed
  in a context with JavaScript disabled. Mobile and desktop screenshots were inspected.
- Browser validation exposed a changing live-status height that shifted drag targets.
  The status area now reserves space, and dragover marks a destination without
  changing the DOM order until drop. The final saved order is checked after reload.
- Docker image `ordarr:0.2.0-dev`, ID
  `sha256:4d81cd7231bd5915566a72e8ea6109d1c212d47c88e082206621a9bb67d98d58`,
  built successfully and passed the complete isolated Compose smoke test. Its test
  project and volume were removed afterwards.
- Before upgrading the normal running instance, a consistent stopped-service backup
  was saved outside the checkout at `/workspace/ordarr-backups/pre-collections-MotxUE/data`.
  The upgraded database passed SQLite integrity checks at schema 2. Administrator
  and session rows exactly matched the pre-upgrade snapshot. Its checked post-migration
  copy is under the same backup directory at `after-migration`. The existing named
  volume was preserved. The updated instance is running healthy.
- The idle schema-2 instance measured **87,000,026 bytes (82.97 MiB)** for the local
  image and **11,676 KiB (11.40 MiB)** process RSS. Three five-second process CPU
  samples were 0.000% of one core at kernel tick resolution. These measurements
  used `python3 scripts/measure.py` on the otherwise idle normal instance; the
  disposable fixture collections had been removed with their test projects.
  The nested cgroup limitation noted above still applies. These are not load results.
- No environment settings were modified or published. GitHub Actions is configured
  for Go checks, Docker build and Compose smoke, but has not run on GitHub.

## Manual Plex connectivity milestone

Validated on 13 November 2026 in the managed Linux amd64 environment:

- `make check test build` passed: formatting, `go vet`, **31 top-level tests** with
  race detection and a native build. All prior authentication/collection tests remain
  passing. Plex adapter tests use the real read-only adapter against disposable HTTP
  fixtures; none exercises a live Plex Media Server.
- Adapter cases cover documented `/library/sections/all` and 404-only legacy fallback,
  header/body pagination, partial/inconsistent responses, duplicate keys, credential
  headers, 401/403/498, rate limits, bounded retry/timeout behavior, refused redirects,
  untrusted TLS certificates, response-size limits and reflected tokens. Direct URL
  tests cover private/loopback support, plaintext consent and blocked metadata URLs.
- Vault tests verify AES-GCM round trips after reopen, fresh nonces, ciphertext
  tampering, wrong connection binding, concurrent atomic key creation, private file
  permissions, and failure for missing/corrupt/exposed keys. The application test
  confirms a missing key is not regenerated when stored credentials exist.
- Store/HTTP cases verify atomic snapshot rollback on an injected duplicate library
  key, retained last-good libraries after failed recheck, machine-ID pinning, token
  retention only at the same URL, optimistic conflicts, connection count bounds,
  authentication/CSRF and local-only deletion with cascading snapshot cleanup.
- `CHROMIUM_PATH=/usr/bin/chromium node scripts/plex-browser-smoke.cjs` passed
  manual connection, library discovery, encrypted token/key survival across an
  application restart, failed recheck with cached data, recovery, token rotation,
  response/log redaction, mobile overflow checks and local deletion. The fixture
  asserts all Plex requests are GETs. Mobile screenshots were inspected.
- The existing collection browser suite and native persistence smoke also passed.
  The native and Compose smoke now verify the private 32-byte credential key and
  its unchanged contents after process/container replacement. They continue to
  check mixed sequence/repeat persistence, logout revocation and graceful shutdown.
  Docker credential-bearing restart is not separately live-verified: token restart
  uses the native browser fixture; the container smoke verifies key persistence.
- `ordarr:0.3.0-dev`, image ID
  `sha256:ca4053acd5482b2fe6ed4b2952acd6a81481fb505c28eff278235b06d9a91681`,
  built successfully and passed the isolated Compose smoke. Its test volume/project
  was removed. No production fixture or simulated Plex adapter is installed.
- Before upgrading the normal instance, its stopped schema-2 data was backed up at
  `/workspace/ordarr-backups/pre-plex-1yzRRB/data`. The checked schema-3 copy is in
  `after-migration` under that directory. SQLite integrity passed and all administrator,
  session, collection and entry rows exactly matched the pre-upgrade snapshot.
  Private key creation was verified. The existing named volume was retained and
  the upgraded instance is running healthy. No live Plex credentials were configured.
- Idle schema-3 measurements were **87,127,386 bytes (83.09 MiB)** for the local
  image and **12,336 KiB (12.05 MiB)** process RSS. Three five-second process CPU
  samples were 0.000% of one core at kernel tick resolution. Measurements used
  `python3 scripts/measure.py`, without a configured live Plex connection or media
  scans. The previously documented nested-cgroup limitation still applies.
- Environment configuration and publication were unchanged. GitHub Actions configuration
  includes the new Go suites via `go test ./...`; no new GitHub run was inspected.

## Plex account authorisation milestone

Validated on 14 November 2026 in the managed Linux amd64 environment:

- The completed manual-connection milestone was committed and pushed to `main` as
  `bfe9767` before account work began.
- `make check test build` and the final `make check test` passed. The final standard
  suite contains **42 passing top-level tests and one optional browser case skipped**.
  The optional case was then explicitly enabled and passed separately, for all 43
  top-level cases exercised across those runs. Race detection was enabled throughout.
- Account adapter tests inspect the public Ed25519 JWK and verify real device JWT
  signatures, `kid`, audience, issuer, expiry, nonce, stable client identity and token
  scoping. They exercise pending/complete PIN flows, verified user/resource reads,
  nonce refresh, expired/malformed/anonymous identities, fixed API origins, rejected
  redirects, error redaction and no automatic retry of account operations.
- HTTP/store tests cover session-bound attempts, two-second polling throttles,
  expiry, pending limits, consumed-attempt replay, cross-session cancellation,
  logout cleanup, authentication/CSRF, failed refresh preservation and account
  revision conflicts. A failed account/resource verification marks linked-server
  library snapshots stale without sending a PMS request or changing the saved token. A different Plex user cannot silently replace the connected
  user. Reauthorisation rotates the device identifier and marks linked servers for
  recheck atomically. Explicit disconnect retains manual servers and collections.
- Account credentials were saved, the SQLite database was closed and reopened, and
  a new application loaded the same encrypted device private key, account token and
  server resource cache. The restored device completed fixture-backed refresh.
  An account without manual server connections still prevented missing-key replacement.
- `ORDARR_ACCOUNT_BROWSER=1 CHROMIUM_PATH=/usr/bin/chromium go test -race -count=1
  -run '^TestBrowserPlexAccountFlow$' -v ./internal/app` passed against a real app
  instance with test-only account/PMS transports. It covers sign-in start/cancel,
  the fixed external auth URL (not opened), account verification, explicit server
  selection, server-scoped connection, refresh, same-user reauthorisation, recheck,
  redaction, mobile layout and explicit local disconnect. The fixture checks that
  a PMS never receives the account token and that PMS requests are read-only.
- The existing collection browser suite, manual Plex browser suite, native smoke,
  Docker build and isolated Compose replacement smoke all passed. The credential
  key and canonical mixed order/repeats survived replacement. No real Plex account
  was authorised and no live Plex server was contacted by these checks.
- Image `ordarr:0.4.0-dev`, ID
  `sha256:e8f8023e3e8ea23ebaaf4e9d6fd495cb409a68bbaba3026fc788edba840da328`,
  built successfully and passed Compose smoke. Its disposable project/volume was
  removed. The normal instance was upgraded after a stopped schema-3 backup at
  `/workspace/ordarr-backups/pre-account-qAfONT/data`. The checked schema-4 copy is
  in `after-migration` alongside it. SQLite integrity, all pre-existing table columns
  and rows, server library snapshots and the encryption key were unchanged.
  The original named volume was retained and the account-capable instance is healthy.
- Idle schema-4 measurements: **87,230,010 bytes (83.19 MiB)**
  for the local image and **12,796 KiB (12.50 MiB)** process RSS.
  Three five-second process CPU samples were 0.000%, 0.000%, 0.000%
  of one core at kernel tick resolution. The instance had no active account/network
  scan. The nested-cgroup limitations described earlier still apply; this is not a
  production load result.
- Environment settings/publication were not changed. No new GitHub Actions result
  was inspected; local commands corresponding to its checks passed.

## Movie/episode page browser (14 November 2026)

- The ordinary race-enabled Go suite passed **48 top-level tests**, with one optional
  account browser case skipped; that case was enabled separately and passed. All 49
  top-level cases were exercised across those runs. Formatting, vet and native build
  passed. Focused adapter/store checks were rerun after final hardening.
- New cases cover movies and flattened individual episodes, specials, absent numbering,
  numeric/quoted container counts, body/header pagination, actual-size next offsets,
  wrong library/type/offset, duplicates, changing totals, stale requests, malformed and
  reflected metadata, source-file path omission, persistent cache/history and deletion
  cleanup. Failed fetches preserve the last good page; stale writes cannot replace it.
- Linked-account media reads obtain the current server-scoped token. A failed account
  verification never contacts PMS and leaves cached results intact and marked stale.
- The manual Plex browser suite passed movie/episode paging, Previous/Next, failed
  refresh retention, mobile layout, and cached reads after application restart without
  contacting Plex. The account and collection browser suites, native smoke and
  Compose replacement smoke passed. All Plex integration tests used disposable
  fixtures; no live Plex media library was read.
- The image `ordarr:0.5.0-dev`, ID
  `sha256:e089959b8304aaf3807f712dcacc4e1900912735c63418cdd9d5e122feffd8ef`,
  built and passed Compose smoke. The isolated smoke project and volume were removed.
  Before upgrading the normal instance, its stopped schema-4 data was backed up at
  `/workspace/ordarr-backups/pre-media-ntf7NT/data`. The checked schema-5 snapshot is
  in `after-migration` alongside it. SQLite integrity, all existing rows, account/server
  credentials, canonical entries and the encryption key were preserved. The normal
  instance is healthy and its existing named volume remains in use.
- Idle measurements: **87,283,322 bytes (83.24 MiB)** local image,
  **12,740 KiB (12.44 MiB)** process RSS and three five-second CPU
  samples of 0.000%, 0.000%, 0.000% of one core. These are not load results;
  the previously documented nested-cgroup limitation still applies.
- Technical documentation was moved into this wiki. The repository README is 22 lines;
  repository technical-guide paths retain short links here. Agent instructions, product
  requirements and the implementation checklist remain with the source.

## Limits

Movie/episode paging is implemented as an explicit, bounded page browser. It is not
a complete or consistent matching scan and does not establish playability, media
availability or provider identity. Provider-ID matching, manual ambiguity resolution,
per-destination availability, playlist sync, import/export and subscriptions remain
open. Other-user enumeration and permission checks also remain open. No live Plex,
Jellyfin or *arr instance has been verified. See [Plex API evidence](Plex-API) for
protocol assumptions and required live checks. No MVP release or registry image is
published. Password change/recovery, external key management/rotation, licensing and
full production security/load validation remain outstanding.

## MVP integration milestone — 2026-11-14

Added exact provider matching, complete staged scans, manual resolution, account-owned
managed playlists, durable background jobs/scheduling, approval policies, YAML/JSON
import/export and safe HTTPS subscriptions. Unit/race tests cover ambiguity, missing
files, last-good catalogue retention, interrupted playlist writes/retry, repeats,
unrelated-playlist protection, missing-then-indexed insertion, unchanged sync without
writes, stable source identities, approval/fork rules and durable job recovery.
Production API behaviour is exercised using disposable HTTP fixtures. No live Plex
account/server has been exercised; see Playlist-sync for explicit remaining checks.

The repository remains unlicensed pending the owner's distribution licence choice;
no licence grant is inferred. Development release candidates do not grant a distribution licence.

MVP build `ordarr:0.6.0-dev`: full race suite, vet, native build, browser editor/file
upload/export, Plex browser and optional account browser fixtures passed. Isolated
Compose setup/login/key+collection persistence across container replacement passed.
Existing instance upgraded schema 5→8; stopped-volume snapshot integrity `ok`.
Non-root/read-only runtime measured 87,878,266 image bytes, 13,632 KiB process RSS,
and three five-second CPU samples 0.0%, 0.198%, 0.0% of one core (empty instance,
background worker enabled; nested Docker cgroup statistics are shared and unused).
Backup snapshot: `/workspace/ordarr-backups/mvp-complete-data` in the build workspace.
Keep the SQLite database and `credentials.key` together when backing up/restoring.

## Phase 7 development candidate — 2026-11-14

Sonarr/Radarr production v3 adapters and management UI now cover exact provider
lookups, root/profile discovery, monitored/queue/download status, manually approved
whole-media requests, service+collection automation opt-ins, default approval,
rolling request limits, exclusions, durable attempt audit and deduplication. Unknown
POST outcomes reconcile by exact ID without blindly repeating writes. Fixtures test
both adapters; the browser exercises Radarr discovery, disabled defaults, explicit
profile/root choices, proposal, approval and background execution. The same browser
run also uploads/exports portable files and preserves repeated entries. Source updates
now include actual addition/removal/change/reorder counts and configurable intervals.

All 66 top-level Go tests are exercised across the full race suite and separately
enabled account-browser fixture (the latter skips in the default suite). Vet, native
build, browser editor/import/acquisition, Plex browser, account browser, workflow
script tests and actionlint pass. Production image/isolated Compose recreation and
persistence checks pass. Existing database upgraded schema 8→10; stopped snapshot
integrity is `ok`. No live Plex/Sonarr/Radarr connection exists in this environment.

`ordarr:0.7.0-dev`, image `sha256:5f998a8359d1bad9c7c32712e416e25f06172c07177b8a9ccefa8858b416129b`:
88,001,242 bytes; process RSS 13,828 KiB; three five-second idle samples each 0.0%
of one CPU core. Empty instance, background worker enabled, no scheduled services.
Nested Docker reports a shared cgroup, so these are direct process measurements.
Snapshot `/workspace/ordarr-backups/phase7-complete-data` includes schema 10 and key.

The Frames-derived GitHub workflow passed native amd64 and arm64 image/persistence
checks and the Go foundation job on `954da2f`. Release labels are configured. Registry
promotion is tested by helpers but only considered published after a tag workflow
successfully pushes and verifies the multi-architecture manifest.

The final portable-range identifier bound regression also passes. Final local
candidate image `sha256:b7ba8223af13e9cb107c0c205879cb234564b321036e054238b17912c5ff7c29`
is 88,005,338 bytes, process RSS 14,132 KiB, and idle five-second CPU samples
0.0%, 0.194%, 0.0% under the same conditions. Existing Compose instance is healthy
on this image. Development candidate [v0.7.0-rc.1](https://github.com/trentnbauer/Ordarr/releases/tag/v0.7.0-rc.1)
points to `47fe624`; its release workflow reruns the full foundation and both native
image persistence checks before registry promotion. Licensing is the only open
Phase 0 item; Phase 8 and later features remain out of scope.

**Registry publication verified:** [Create Docker Container run 43516251112](https://github.com/trentnbauer/Ordarr/actions/runs/43516251112)
passed: foundation 55s, native amd64 image/persistence 1m36s, native arm64
image/persistence 1m55s, tested-digest manifest publication 13s. Published
`ghcr.io/trentnbauer/ordarr:0.7.0-rc.1`; the promotion job verified both Linux
architectures. No stable `latest` tag was advanced by this prerelease.

## Jellyfin discovery/matching and Compose export — 2026-11-14

Added read-only Jellyfin user-scoped connections, encrypted tokens, library discovery,
complete staged/paginated catalogue scans, movie and series/episode provider matching,
manual resolution, and explicit matched/missing/unmatched states. Fixtures cover
ambiguous IDs, series-vs-episode identity, failed scans, user identity changes, stale
connection revisions, mapping invalidation, redaction, key-loss protection and local
removal without remote writes. Browser coverage includes connection, background scan,
manual mapping, failed-scan retention and mobile layout. Playlist publishing/playback
verification remain unfinished. A disposable official Jellyfin 10.11.0 check was
attempted but could not complete startup validation within workspace disk constraints;
its temporary container/image were removed. **No live Jellyfin adapter compatibility
is claimed.** See [Jellyfin](Jellyfin) for official API evidence and pending checks.

Settings now downloads `ordarr.env` containing an explicit deployment-variable
allowlist. Tests verify authentication, exclusion of secrets/host data paths, literal
quoting, line-injection rejection, and successful `docker compose --env-file … config`
round trips with non-default host bind/port, secure cookies, image and timezone.
The browser verifies the actual download and filename. Runtime Compose metadata is
forwarded explicitly, so exported host publication values match the launcher.

The merged dependency update `b9c29e0`, `golang.org/x/crypto` v0.45.0→v0.52.0, was
checked in a separate exact-source snapshot: vet, all race tests, native build, browser
login/editor/acquisition checks, production Docker build and isolated Compose
persistence/recreation checks passed. Both versions require Go 1.25; bcrypt.go is
unchanged. The snapshot's native build used `-buildvcs=false` because archives lack
git metadata. The merged GitHub workflow also passed foundation, native amd64/arm64
image tests and registry promotion: [run 43549552441](https://github.com/trentnbauer/Ordarr/actions/runs/43549552441).

Updated runtime `ordarr:0.8.0-dev`, image
`sha256:db0d2ccab0b519b2980c7ec0750f98e267c3620108e1824a4ef1519d79e8e5ba`:
88,116,154 bytes, process RSS 14,316 KiB and three five-second idle samples
0.0%, 0.0%, 0.189% of one CPU core (empty instance; background worker enabled;
direct process stats because nested Docker cgroup statistics are shared).
Production Compose export/persistence/recreation checks pass. The existing runtime
migrated schema 10→11; stopped snapshot integrity is `ok`, the credential key is
unchanged, and collection/entry/Plex/account/arr row counts are preserved. Pre-upgrade
and verified snapshots are stored under `/workspace/ordarr-backups/`.

The combined updated source passes the full race suite, vet and native build with
x/crypto v0.52.0. Browser export/download and real Compose config import are verified.
No arbitrary process environment or encrypted service credentials are included.

Implementation merged via [PR #4](https://github.com/trentnbauer/Ordarr/pull/4),
merge `95d70cc`, respecting the newly enabled pull-request/status-check rules.
PR checks passed: foundation 51s, native amd64 image checks 1m44s, native arm64
1m41s, release label, GitGuardian and all four CodeQL language analyses.
The running container is healthy on schema 11. Release promotion follows the merged
PR's `release: minor` label and re-tests the exact native images before publication.

Release **v0.1.0** published successfully from merge `95d70cc` via
[run 43550760445](https://github.com/trentnbauer/Ordarr/actions/runs/43550760445):
foundation 1m10s, native arm64 1m50s, native amd64 1m46s, and tested-digest manifest
promotion 22s. `ghcr.io/trentnbauer/ordarr:0.1.0` contains the Compose export button
and read-only Jellyfin matching. The download was tested against Compose parsing,
and the exact production images passed authenticated export/persistence/recreation
checks on both architectures before publication.
