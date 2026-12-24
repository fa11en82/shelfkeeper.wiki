<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Audio files: merge and embed metadata

The `files` step does two things: merging (Audiobookshelf's tool, or shelfkeeper's own ffmpeg with `method: local`) and embedding metadata (Audiobookshelf's tool, an item's **Manage** menu). Both need an admin API key. Merging runs first.

## Merge into one m4b

Turns a book made of many audio files (MP3 parts, CD rips) into a single `.m4b` with chapters, cover and metadata.
There are two ways to do it (`method`):

- **`local`** (1.29.0, recommended for big libraries): shelfkeeper's own ffmpeg does the work in its container, the
  same converter intake uses. Books that are already AAC (m4a/m4b parts) are joined **without re-encoding**, in a
  minute or two however long the book; anything else (MP3...) is encoded to AAC at the source's bitrate, capped at
  `bitrate`. Audiobookshelf only rescans the result, so it isn't busy and its cache doesn't grow. Needs the library
  mounted in shelfkeeper's container at the same path as in ABS (or `folders.path_map`).
- **`abs`** (the default): Audiobookshelf's own **Merge into M4B** tool, with ABS's bundled ffmpeg. It always
  re-encodes, and ABS keeps every original in its cache (see below).

```yaml
    files:
      merge_m4b:
        method: local         # local (shelfkeeper's ffmpeg) | abs (Audiobookshelf's tool, the default)
        originals: delete     # local only: delete (default) | a folder to move them to, e.g. /originals
        min_files: 2          # books with at least this many audio files
        bitrate: 128k         # local: the most it encodes at (never above the source); abs: passed to ABS
        codec: aac            # abs only; aac 128k stereo is ABS's default
        channels: 2           # abs only
        max_per_run: 1        # books per run
        parallel: 1           # local only: books merged at once (1-8); 2 on a 4-core machine is about twice as fast
        timeout_minutes: 180
        rescan_wait_minutes: 10   # how long to wait for ABS's rescan of the merged book before checking it
        retry_failed_days: 7
        # filter: { genre: Fantasy }
```

`merge_m4b: true` uses those defaults. To work through a big library without holding up the rest, give the files
step its own times (`settings.step_schedules: { files: ["02:40", "06:00"] }`) and raise `max_per_run`.

How it works:
- **One at a time, or a few at once.** With `method: abs` each book is merged and checked before the next. With
  `method: local`, `parallel` books are merged at once (1.30.0): ffmpeg's AAC encoder uses about one CPU core, so on
  a 4-core machine `parallel: 2` is about twice as fast and leaves room for everything else. Each book is checked on
  its own. The run (and the 10-minute intake check) waits meanwhile, so with many books give the files step its own
  schedule, at night.
- **local: nothing changes until the new file is checked.** The m4b is built under a hidden name in the book's folder
  (Audiobookshelf skips hidden files), its length is compared with the originals, and only then is it put in place
  and the original audio files removed (`originals: delete`) or moved to the `originals` folder, keeping the
  author/book folders. Other files in the book's folder (cover, ebook, notes) stay; emptied disc folders (CD1, CD2)
  go. Tracks keep the order Audiobookshelf plays them in. Chapters are Audiobookshelf's own when they cover the book
  (Audible's included, if you matched them), otherwise the files' chapters, otherwise one per file. If anything fails,
  the book is left as it was.
- **Checked by ABS too.** After the merge, ABS must see exactly one audio file, and its length must match the
  originals (within 0.5%, at least 5 seconds). Otherwise the book is logged as an error (and sent as an `error`
  notification) and not tried again for `retry_failed_days`.
- **Merge watch list** (1.34.0). A book whose merge failed goes on the merge watch list (Statistics → shelfkeeper:
  book, when, how many tries, why). Every run looks at the list first: a book that ABS now shows as one audio file was
  merged after all (usually ABS's rescan was still running when the merge was checked) and is cleared from the list;
  the others are tried again before any new book once `retry_failed_days` has passed.
- **Originals with `abs`:** ABS moves them into its `metadata/cache/items/<item id>` folder and keeps them there
  until you purge ABS's cache (**Settings → Purge cache**). With many books that's a second copy of all of them on
  the disk ABS's metadata is on: check a few merged books, then purge.
- **Originals with `local` and `delete`:** they're gone once the new file is checked. If your library is on a share
  with a recycle bin (Samba's `vfs_recycle`, a NAS recycle bin), the deleted files land there; otherwise use
  `originals: /some/folder` until you trust it.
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
