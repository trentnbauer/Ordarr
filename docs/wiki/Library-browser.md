# Plex library browser

Open **Settings → Manage Plex connections**, then choose **Browse** for a movie or TV
library. The page initially shows only locally cached data. Choose **Load first page**
to request indexed metadata from Plex. TV libraries return individual episodes,
including specials; missing season/episode numbers remain explicitly unknown.

Use **Next page**, **Previous page** or **Refresh this page** to fetch explicitly.
A fetch requests at most 50 metadata items. Plex may return fewer, so Next advances
by the actual returned count. Previous follows visited offsets, retaining the last
1,000 navigation steps; **Load first page** always resets browsing from zero.
Refreshing the browser or opening a cached page does not contact Plex.

If authentication fails, Plex is unavailable, metadata is invalid, or pagination is
inconsistent, the last successful page stays in SQLite and is marked potentially
stale. If the reported library size changes while paging, load the first page again.
Connection changes also require restarting from the first page. Concurrent/stale
submissions return HTTP 409 instead of overwriting a newer page.

## What the browser does and does not establish

This is a bounded, per-library page cache, not a complete or consistent media scan.
A metadata record does not prove a file is playable or present. Page browsing never
changes canonical collections, identifies missing entries or creates provider matches.
Plex rating keys are server-local metadata identities, not TMDB/TVDB/IMDb IDs.
Library contents can change without their total count changing; overlapping adjacent
pages are rejected, but arbitrary same-size edits cannot be fully detected here.

A saved connection is revalidated before fetching, including its pinned machine ID
and current library access/type. Account-linked connections verify account/resources
and refresh credentials when needed, and use only the returned server-scoped token.
Failed account verification does not contact the media server.

## Limits and persistence

- Standard positive numeric PMS section IDs and movie/show libraries are supported.
- Pages accept up to 50 items, four MiB of response data and totals up to 1,000,000.
- Responses must agree on offset, size, total and library identity when reported.
  Movie pages may contain only movies; TV pages may contain only individual episodes.
- A single last-good page plus bounded navigation history is cached per current
  library. Successful library-list refresh removes caches for sections no longer
  accessible. Removing a connection removes its cached pages. Failed refreshes
  retain their prior data.
- Metadata is cached across process restart. Raw response bodies, media file paths,
  credentials and arbitrary remote URLs are not stored in the page payload.

The implementation is tested with disposable HTTP fixtures and browser checks.
Live Plex compatibility remains unverified. Provider matching and availability are
separate pending checklist items.
