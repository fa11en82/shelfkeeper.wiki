<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Ebooks (Calibre-Web Automated)

shelfkeeper can look after an ebook library too: a **Calibre library run by [Calibre-Web Automated](https://github.com/crocodilestick/Calibre-Web-Automated) (CWA)**. Audiobookshelf isn't involved, so this is its own section of the config, `ebooks:`, beside `libraries:`.

**CWA stays the only program that writes the library.** shelfkeeper reads `metadata.db` (once per run, read-only, into memory) and never writes to the library folder; mount it read-only. Downloads go to CWA through its **ingest folder**, the way you would add a book by hand, and CWA imports, converts and fixes them with its own settings.

```yaml
ebooks:
  library: /ebooks                  # the Calibre library folder (the one with metadata.db), mounted read-only
  ingest_folder: /cwa-ingest        # CWA's ingest folder (only needed for intake)
  cwa_url: https://books.example.com   # optional: links the books on the Ebooks page to CWA
  checks: true                      # the library checks (default true); or { ignore_folders: [Comics] }
  intake:
    client: { type: qbittorrent, url: "${CLIENT_URL}", api_key: "${CLIENT_API_KEY}" }
    category: ebooks                # the download client's category for ebooks (default ebooks)
    path_map: { /data/torrents: /downloads }
    mode: hardlink                  # hardlink (default; copies across file systems) or copy
    formats: [epub, kepub, azw3, mobi, azw, pdf, fb2, cbz, cbr, docx, rtf, txt]  # preferred first
    add_formats: true               # a book you have gets a format it lacks (an EPUB for a PDF-only book)
    settle_minutes: 5
    interval_minutes: 10
    max_per_run: 20
    after_import: { category: seeding, tags: [shelfkeeper] }
```

In `docker-compose.yml`, mount the library read-only, and the ingest folder (the host folder CWA has as `/cwa-book-ingest`):

```yaml
    volumes:
      - /srv/books:/ebooks:ro                # CWA's /calibre-library
      - /srv/data:/data                      # holds both downloads/ and cwa-ingest/
```

with `ingest_folder: /data/cwa-ingest` and `path_map: { /data/torrents: /data/downloads }` (your client's path on the left). Hardlinks only work inside a single mount, so mount one parent folder that holds both the downloads and the ingest folder; with two separate mounts every book is copied instead (that works too, it just uses the space twice until CWA deletes its copy, which is a moment later).

## The Ebooks page and the library checks

The **ebooks** step runs in the scheduled run (or on its own times with `settings.step_schedules: { ebooks: "05:00" }`), and **Check library now** on the Ebooks page runs it on its own. It only reads. The page shows the books, authors and formats, and these lists:

- **Dead entries**: Calibre lists the book, but none of its files are on disk.
- **Missing formats**: one of a book's formats is gone; the others are there.
- **Files not in Calibre**: book files in the library folder that Calibre doesn't list (left behind by a delete, or copied in by hand). Put them in CWA's ingest folder to add them, or delete them. Folders starting with a dot and `ignore_folders` are skipped.
- **Duplicates**: books with the same title and first author (initials and order don't matter: *Tolkien, J.R.R.* = *J. R. R. Tolkien*). Merge them in CWA if they're the same book.
- **No author**: no author, or *Unknown*.
- **File-name titles**: titles that look like a file name (underscores, `.pdf`, `%20`, *Microsoft Word - …*).

Fix what they find in CWA; the lists update on the next check. With `cwa_url`, each book links to its page in CWA.

## Ebook downloads (intake)

Ebook downloads go in their own category (`ebooks` by default), checked with the audiobook downloads (the shorter `interval_minutes` wins). A download is taken once the client says it's finished, the files are complete and nothing changed for `settle_minutes`, as in [Intake: importing downloads](Intake). Then, for each book in it (one file per book: the first of `formats` it has):

1. **Who and what**: the title and author come from the EPUB's own metadata, otherwise from the file name: *Author - Title*, *Author - Series 02 - Title* or *Title - Author* (the side that is an author in your library, or looks like a name, is the author).
2. **Already in the library?** Same title, and an author in common.
   - Not there: the file goes to CWA as a new book.
   - There, and the download has a format the book lacks (with `add_formats`): it is added to that book, through CWA's own *add format* instruction (a `.cwa.json` file beside it).
   - There, with nothing new: nothing is handed over, and the download **waits for review** on the Ebooks page: **Keep library copy** (finish the download with `after_import`), **Check again**, or **Ignore**.
3. **Into the ingest folder**: hardlinked (or copied) as `<name>.part`, checked, then renamed, so CWA never picks up half a file. CWA imports it and deletes its own copy; your download, still seeding, is never touched (CWA converts and fixes books in its own temporary folder).
4. **Finish the download**: `after_import` tags and category, as in [Intake: importing downloads](Intake).

The Ebooks page lists **Pending ebook downloads** and every **Ebook download** with what became of each book. Imports and reviews are notified like audiobook ones. In dry run nothing is handed over; the log says what would be.

Notes:
- CWA decides the final title, author and format (its own conversion and metadata settings, and its Hardcover lookups). What shelfkeeper read is only used to spot books you already have.
- The ingest folder must be the one CWA watches. Hardlinking needs it in the same mount as the downloads (see above); otherwise each book is copied.
- shelfkeeper never searches for or downloads books, never logs in to a store and never removes DRM.
- Ebook covers can be chosen from your artwork folders on the Covers & artwork page ([Artwork sources (1.23.0)](Covers-and-Overlays#artwork-sources-1230)); they are changed through CWA.
