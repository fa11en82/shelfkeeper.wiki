<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Collections

- **`collections:`**: one collection per rule, built from a `filter` and a `sort`, with optional `limit`, `description` and `minimum_items`.
- **`dynamic_collections:`**: one collection per author, series, narrator, decade, genre and so on, for groups with at least `min_items` books.
- **`sync_mode: sync`** (default) makes the collection exactly match its filter; **`append`** only adds books.
- **Ownership**: shelfkeeper remembers the collections it created. A collection that already existed with the same name is *adopted*: its books are synced but it's never deleted. Created collections removed from the config are deleted (`delete_removed_collections`).

Filters, sort keys and template variables are listed at the end of `config/config.yml`.

## Universe collections and the collections in Audiobookshelf (1.20.0)

The Collections page lists **every collection in Audiobookshelf** for the libraries in your config, with its books, who made it (shelfkeeper, adopted by shelfkeeper, or you: shelfkeeper never changes yours) and the rule behind it, with a filter.

**Suggested collections** are series universes: an Audible series (or a series in your books' own metadata) that takes in two or more of your series, like *The Cosmere* for *Mistborn* and *The Stormlight Archive*. **Create collection** (you can rename it) keeps a collection of every book of those series, oldest first. Books that arrive later join it, and so do other series of the universe found later. It's made by the next collections step (not in dry run); **Remove** under **Universe collections you made** stops keeping it (with `delete_removed_collections`, the step then deletes it from ABS; the books stay). A `collections:` rule of the same name wins. Universes are found when suggestions are built (15): each of your series is looked up on Audible once (up to 150 a day, kept in `state.json`), so a big library's list fills in over a few days. Kept in `state.json` under `universes`.
