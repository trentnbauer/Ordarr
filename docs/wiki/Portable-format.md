# Portable collections and subscriptions

Version 1 YAML and JSON share a strict schema. Unknown fields, duplicate YAML keys,
multiple documents, unknown versions and invalid provider identifiers are rejected.
Files are at most 1 MiB; expanded collections contain at most 1,000 entries.

```yaml
version: 1
id: optional-source-identifier
title: Example order
description: An illustrative sequence
entries:
  - id: first-film
    kind: movie
    title: A film
    provider: tmdb
    external_id: "42"
  - id: show-run
    kind: episode_range
    title: A show
    provider: tvdb
    external_id: "123"
    season: 1
    episode: 1
    end: 3
  - id: deliberate-repeat
    kind: movie
    title: A film
    provider: tmdb
    external_id: "42"
```

Each entry ID must be unique, 1–80 ASCII letters/digits/underscore/hyphen.
Movies and individual episodes are exported explicitly. Ranges expand in ascending
order; `season` uses `end` as an explicit episode count. Specials use season zero.
Provider IDs are strings: tmdb/tvdb numeric IDs or imdb `tt…`. Episode provider IDs
identify the series. Titles are display text, never automatic matching evidence.

Use **Import / subscribe** to upload a file or paste its contents. An import always
creates an independent collection and local entry IDs. Export YAML/JSON from its
collection page. Credentials, availability and destination configuration are excluded.

Subscriptions accept public HTTPS raw files, including raw.githubusercontent.com.
They check hourly by default; set a 5–10,080 minute interval per subscription.
They use ETag/Last-Modified and exponential failure backoff up to 32 intervals,
capped at seven days.
Private, loopback, link-local, reserved and embedded IPv4 translation addresses are
blocked. Every resolved address and redirect is checked; connections pin the checked
IP without trusting environment HTTP proxies. At most three redirects and 20 seconds
per fetch are allowed. GitHub HTML pages are not raw collection files.

Choose approval (default), automatic, or paused. Approval shows counts of additions, removals, changed entries and reordering, plus
the current and proposed source documents in full, including exact order, and is bound to the reviewed content
hash. Fetch/validation failures retain the applied source. Source-stable entry IDs
preserve local entry identities and manual matches across reorders. Changed media
identity invalidates previous manual matches. Fork a subscription for local edits;
the subscribed original refuses edits rather than silently erasing them.
