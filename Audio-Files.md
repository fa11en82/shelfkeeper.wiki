<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Audio files: merge and embed metadata

The `files` step does two things, both with Audiobookshelf's own tools (an item's **Manage** menu), so ABS's bundled ffmpeg does the work. Both need an admin API key. Merging runs first.

## Merge into one m4b

Turns a book made of many audio files (MP3 parts, CD rips) into a single `.m4b` with chapters, cover and metadata: ABS's **Merge into M4B**.

```yaml
    files:
      merge_m4b:
        min_files: 2          # books with at least this many audio files
        codec: aac            # passed to ABS; aac 128k stereo is ABS's default
        bitrate: 128k
        channels: 2
        max_per_run: 1        # each merge re-encodes the whole book and can take a long time
        timeout_minutes: 180
        rescan_wait_minutes: 10   # how long to wait for ABS's rescan of the merged book before checking it
        retry_failed_days: 7
        # filter: { genre: Fantasy }
```

`merge_m4b: true` uses those defaults.

How it works:
- **One at a time.** shelfkeeper starts the merge and waits for it to finish, then asks ABS to rescan the book. The run (and the 10-minute intake check) waits meanwhile, so keep `max_per_run` low; the rest follow on later runs.
- **Checked.** After the merge, ABS must see exactly one audio file, and its length must match the originals (within 0.5%, at least 5 seconds). Otherwise the book is logged as an error (and sent as an `error` notification) and not tried again for `retry_failed_days`.
- **Originals kept by ABS.** ABS moves the original files into its `metadata/cache/items/<item id>` folder. They stay there until you purge ABS's cache (**Settings → Purge cache**), so check a few merged books before you do.
- **Disk and CPU.** Encoding is CPU-heavy, and the cache holds a second copy of every merged book.
- **Dry run** lists the books it would merge.

## Embed metadata

Writes the library's metadata (title, authors, narrators, series, genres, description, cover and so on) into the tags of the audio files themselves, so other players and a rebuilt library see the same details: ABS's **Embed metadata**.

```yaml
    files:
      embed_metadata:
        backup: true          # ABS keeps a copy of each original file in its metadata/cache/items folder
        chapters: false       # true = also write ABS's chapters into the files
        embed_existing: false # true = also do every book on the first run, max_per_run at a time
        max_per_run: 50
        skip_hardlinked: true # leave books whose files are hardlinked to a download alone (see below)
        # filter: { genre: Fantasy }
```

`embed_metadata: true` uses those defaults.

**Hardlinked books are skipped.** ABS writes the new tags into the existing audio file. For a book that intake or bulk import hardlinked (the default since 1.8.0, [Copy, hardlink or move](Intake#copy-hardlink-or-move)), that file is also the download your client is seeding, so embedding would change it and the torrent would fail its check. So a book is skipped while any of its files has another link, and embedded on a later run once the download is gone. shelfkeeper checks the files through the library mount (with `folders.path_map` when the paths differ). When it can't see the library, it goes by what intake and bulk import recorded at import time; then those books are skipped until you mount the library. `skip_hardlinked: false` turns this off; only do that if you don't seed the downloads.

How it works:
- **Only changed books.** shelfkeeper remembers a fingerprint of each book's metadata. The first run only notes how every book is now. After that, a book is embedded again whenever its metadata changes, for example after a match or a cleanup rule in the same run. To do the whole library once, set `embed_existing: true` before the first run.
- **In the background.** ABS queues the books and writes the files after the run; watch its **Tasks** panel. A book ABS is already busy with is tried again next run.
- **Backups take space.** With `backup: true`, ABS keeps the original files in its cache until you purge it (**Settings → Purge cache**). Turn it off once you trust it.
- **Dry run** lists the books it would embed.
