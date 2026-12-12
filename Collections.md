<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Collections

- **`collections:`**: one collection per rule, built from a `filter` and a `sort`, with optional `limit`, `description` and `minimum_items`.
- **`dynamic_collections:`**: one collection per author, series, narrator, decade, genre and so on, for groups with at least `min_items` books.
- **`sync_mode: sync`** (default) makes the collection exactly match its filter; **`append`** only adds books.
- **Ownership**: shelfkeeper remembers the collections it created. A collection that already existed with the same name is *adopted*: its books are synced but it's never deleted. Created collections removed from the config are deleted (`delete_removed_collections`).

Filters, sort keys and template variables are listed at the end of `config/config.yml`.
