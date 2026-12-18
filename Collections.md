<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Collections

- **`collections:`**: one collection per rule, built from a `filter` and a `sort`, with optional `limit`, `description` and `minimum_items`.
- **`dynamic_collections:`**: one collection per author, series, narrator, decade, genre and so on, for groups with at least `min_items` books.
- **`sync_mode: sync`** (default) makes the collection exactly match its filter; **`append`** only adds books, and a book it added that you remove in Audiobookshelf stays out (1.26.0).
- **Ownership**: shelfkeeper remembers the collections it created. A collection that already existed with the same name is *adopted*: its books are synced but it's never deleted. Created collections removed from the config are deleted (`delete_removed_collections`).

Filters, sort keys and template variables are listed at the end of `config/config.yml`. New in 1.26.0: `finished` (true/false, listening progress of the API token's Audiobookshelf user), `series_number`, `series_number_min`, `series_number_max` and `added_after` (a date).

## Universe collections and the collections in Audiobookshelf (1.20.0)

The Collections page lists **every collection in Audiobookshelf** for the libraries in your config, with its books, who made it (shelfkeeper, adopted by shelfkeeper, you and kept on the Your collections card ([Your collections, made in the web UI (1.24.0)](Collections#your-collections-made-in-the-web-ui-1240)), or you alone) and the rule behind it, with a filter. Since 1.24.0 your own collections are imported to edit ([Your collections, made in the web UI (1.24.0)](Collections#your-collections-made-in-the-web-ui-1240)); one you **Forget** there is never changed again.

**Suggested collections** are series universes: an Audible series (or a series in your books' own metadata) that takes in two or more of your series, like *The Cosmere* for *Mistborn* and *The Stormlight Archive*. **Create collection** (you can rename it) keeps a collection of every book of those series, oldest first. Books that arrive later join it, and so do other series of the universe found later. It's made by the next collections step (not in dry run); **Remove** under **Universe collections you made** stops keeping it (with `delete_removed_collections`, the step then deletes it from ABS; the books stay). A `collections:` rule of the same name wins. Universes are found when suggestions are built (15): each of your series is looked up on Audible once (up to 150 a day, kept in `state.json`), so a big library's list fills in over a few days. Kept in `state.json` under `universes`.


## Your collections, made in the web UI (1.24.0)

The **Your collections** card on the **Collections** page keeps collections without editing the config:

- **Hand-picked collections** hold the books you put in them. **New collection** makes one: a name, a description, and books found by searching your library (title, author, series or ASIN). In the editor you add, remove and reorder books, and rename it.
- **Your Audiobookshelf collections are imported** as hand-picked collections by the collections step (or straight away with **Import from Audiobookshelf**): every ABS collection that no rule (config, dynamic, universe or web-UI rule) makes. Changes made in Audiobookshelf still count: each sync compares both sides with the last sync, takes over books added or removed in ABS, then sends your edits.
- **+ Collection** on the **Wanted** list and on **Suggestions** adds that book to a hand-picked collection (or a new one). A book that isn't in the library yet **waits** and joins once a book with its ASIN, or its title by the same author, is in the library (checked by every collections step).
- **Rule collections** (**New rule collection**) fill themselves from conditions, like a `collections:` rule in config.yml: author, narrator, series, genre, tag, title, publisher, language, decade (is, is not, contains, doesn't contain, regex; several values with `|`), year, length, added or published within, in a series, abridged, explicit, has a cover; all or any of them; sort, at most, at least, and whether books that stop matching leave. **Preview** shows what matches. They're made by the collections step, exactly like config rules; a config rule of the same name wins.
- **Rule groups (1.26.0)**, like qui's: each group matches books that meet **all**, **any** or **none** of its conditions, and **+ Group** puts a group inside a group. New conditions: **Book number in series** (is, is at least, is at most), **Finished listening** (yes/no: the Audiobookshelf user whose API token shelfkeeper uses; collections are shared, so they follow that one account) and **Added on or after (date)**. Example, first books and standalones from now on: *all* of (added on or after 2026-12-17, *any* of (book number in series is 1, is in a series: no)).
- **Turn into a rule collection… (1.26.0)** in a hand-picked collection's editor: set the rules, **Preview**, save. The same Audiobookshelf collection carries on, filled by the rules; with *Books that stop matching: stay in it* the books already in it stay. One you made in Audiobookshelf stays adopted, so deleting the rule later leaves it in Audiobookshelf. In *stay in it* mode a book the rule added that you remove in Audiobookshelf stays out.
- **Delete** deletes the collection from Audiobookshelf (the books stay). **Forget** stops keeping a hand-picked collection here and leaves it in Audiobookshelf as it is; it isn't imported again unless you click **keep again**.
- Changes go to Audiobookshelf straight away, as a short job. With **dry run** on, your edits are kept but Audiobookshelf isn't changed: the collection shows **changes not sent** until a collections step runs without dry run.

Kept in `state/state.json` (`lists`, `ui_rules`, `lists_forgotten`), so they're in the backups.
