# Collections

After signing in, choose **Create watch order**. Give it a title and description,
then add media using its known TMDB, TVDB or IMDb ID and a display title. For episodes,
use the **series** provider ID plus season/episode numbers. Season 0 represents
specials. These are explicit user-supplied identities, not verified metadata matches.

- Add a movie, single episode, inclusive episode range, or whole season with an
  explicit episode count. Whole seasons expand episodes 1 through that count; the
  application never guesses a season length. Each addition expands at most 200
  episodes; a collection holds at most 1,000 entries.
- Adding existing media again creates a separate entry. Every occurrence has a stable
  ID. Editing/reordering retains that ID; duplication creates new IDs in an independent
  local copy, with the source collection ID retained as provenance.
- Use **Up/Down** by keyboard, drag a handle, or select entries for a bulk move. A bulk
  move preserves selected entries' original relative order and inserts them at the
  requested final position after removing them from their previous positions.
- Entry removal requires confirmation. Collection deletion requires typing its title;
  it never deletes source media or independent copies.
- Search collection titles/descriptions and filter by movie, episode, or local copy.
  Lists paginate in groups of 20. SQLite's built-in case-insensitive search folds
  ASCII case; non-ASCII search is literal.

The canonical sequence includes all entries, including repeats and items not yet
matched to any media server. **Unmatched does not mean unavailable:** no library or
release-status check has happened yet. Nothing is published to Plex at this stage.

Every mutation checks the collection revision inside a transaction. Stale tabs receive
HTTP 409 rather than overwriting newer changes. Review the current collection before
trying again. Ordering writes are atomic, retain existing entry rows, and roll back on
failure. Standard forms work without JavaScript; drag ordering is an enhancement.
