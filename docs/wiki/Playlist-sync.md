# Matching and managed Plex playlists

Connect Plex through account authorisation to publish under that verified Plex user.
Manual token connections support browsing and matching; publishing requires the
separately verified account owner. Publishing into other Plex users' accounts and
adopting existing unrelated playlists are intentionally unavailable.

Run a complete scan from Plex settings or a collection's matching view. Scans stage
up to 50,000 media records, publish only a complete generation, verify provider GUIDs
and check metadata with `checkFiles=1&skipRefresh=1&includeGuids=1`. A file must have
an explicit positive existence result and a playable Plex part key. Missing checks
remain unavailable; file paths are never persisted. Failed scans retain the previous
generation. Matching uses exact provider IDs; episodes also require series IDs and
season/episode numbers. Ambiguity needs an explicit rating-key mapping. Titles are
never silently accepted as matches. Complete scans cannot provide a transactional
snapshot of a changing Plex library; publishing checks each selected item again.

Create a managed destination on the collection page. Policies are authoritative,
approval, and paused; interval zero means manual, otherwise 5–10,080 minutes. Each
sync scans afresh, retains canonical missing/unmatched entries, and publishes only
verified playable items in canonical order, including deliberate repeats.

Ordarr creates a video playlist with a unique `[Ordarr:…]` management marker, persists
its stable remote ID, owner ID, and last successful sequence, and reconciles actual
remote state. It never uses the clear-all playlist endpoint. Missing items are added
before ordering; extra tail items are removed only after verifying the complete
desired prefix. Writes check the management marker, collection revision and destination
configuration. Failed/uncertain writes stop and may be retried against actual state.
Creation with an uncertain response recovers via the unique title marker. Deleted or
renamed managed playlists require explicit destination recreation confirmation.

Empty desired sequences retain the previous playlist and report failure. If Plex
deduplicates intentional repeats, Ordarr fails without clearing the old playlist.
Approval compares the approved proposal with a freshly resolved exact sequence;
changed availability requires a new approval. Activity and collection sync history
show durable jobs, proposals and outcomes. Interrupted jobs are recovered on startup.
There are no webhook/event triggers yet; scheduled reconciliation is the fallback.

API evidence: [official Plex PMS API](https://developer.plex.tv/pms/) v1.2.3,
GET/POST `/playlists`, GET `/playlists/{id}`, GET/PUT `/playlists/{id}/items`,
PUT `/playlists/{id}/items/{playlistItemID}/move?after=…`, and individual DELETE
`/playlists/{id}/items/{playlistItemID}`. Metadata identifiers use the documented
`server://machine/com.plexapp.plugins.library/library/metadata/ids` source URI.

**No live Plex server was configured.** Fixtures exercise these production adapters,
not live compatibility. Real-server checks still needed: mixed movie/episode ordering,
repeat handling, `Part.exists`/GUID response details, playlist create parameter support,
item ID deletion/moves, account ownership, pagination, and concurrent external edits.
External Plex writes are not transactional; Ordarr stops on detected conflict but
cannot lock out another Plex client between a check and a write.
