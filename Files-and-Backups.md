# Files and backups

Everything shelfkeeper knows is in the `config/` folder you mount at `/config`. Nothing is kept inside the container, so you can delete and recreate it any time.

```
config/
  config.yml              your rules
  config.yml.bak          the previous version, saved by the web UI's Save
  assets/                 custom covers: assets/<Library name>/<ASIN, ISBN, item id, "Author - Title" or "Title">.jpg
  overlays/               your own PNG badges (optional)
  state/
    state.json            what shelfkeeper manages: collections it owns, your collections made or imported in
                          the web UI (hand-picked books, waiting books, web-UI rules), covers it changed, matches, imported
                          downloads (audiobooks and ebooks), merges, embed fingerprints, missing books, the
                          wanted list, the last ebook library check
    moves.jsonl           every folder move, for "Undo last folder moves"
    originals/            the original of every cover it changed (originals/ebooks/: ebook covers set from the artwork page)
    artwork.json          covers set from the artwork sources, and dismissed matches
    artwork-scan.json     the last artwork scan (rebuilt by Scan sources)
    artwork-replaced/     asset images set aside when an artwork cover replaced one of the same name
    jobs.json             paused scheduled jobs
    tokens.json           API tokens (only a hash of each)
  logs/
    shelfkeeper.log       the log, rotated at 5 MB, 3 old copies kept
.env                      next to docker-compose.yml: your API keys and passwords
```

## What to back up

Back up the whole shelfkeeper folder: `docker-compose.yml`, `.env` and `config/`.

- `config/config.yml` is your work: the rules.
- `config/state/` is what makes undo possible and stops work being done twice. Without it, shelfkeeper still works, but it can't restore covers or reverse folder moves it made before, it treats existing collections with your names as adopted (never deleted), and it looks at downloads it already handled again (they'd go to **Needs review**, because the books are already in the library).
- `.env` holds secrets: keep the backup private.

Stop the container, or make sure no run is going, for a consistent copy of `state/`.

## What isn't here

- Your books, metadata and collections live in Audiobookshelf. Back ABS up as well (its `config` and `metadata` folders).
- Ebooks live in the Calibre library that CWA runs; shelfkeeper only reads it.
- The originals of merged books and of files with embedded metadata are in **ABS's** `metadata/cache/items/<item id>` folder until you purge ABS's cache.

## Moving to another machine

Copy the shelfkeeper folder, adjust the volume paths and `ABS_URL` in `docker-compose.yml` if they changed, and `docker compose up -d`. If the library's path changed, set `folders.path_map` or `intake.library_path` (see [Configuration reference](Configuration-Reference)).
