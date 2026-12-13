<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Bulk import

For a folder of audiobooks that's already on disk (an old collection, a friend's drive) rather than in a download client.

1. Mount the folder into the container, next to the library (folder correction's mount), for example `- /mnt/old-audiobooks:/import` in `docker-compose.yml`.
2. On the **Import** tab, pick the library, type the folder (`/import`) and click **Scan**.
3. Each book gets a row: where it would go and why (the same author matching and folder naming as intake, using the library's `intake:` settings, or intake's defaults when the library has none, and its `authors` rules). The book folder keeps its name, except that a leading author name is dropped because the book already goes into that author's folder: `Martha Wells - All Systems Red` becomes `Martha Wells/All Systems Red`. Books already in the library, under either name, can't be ticked.
4. Tick the books you want, pick **Hardlink** (the default, see [Copy, hardlink or move](Intake#copy-hardlink-or-move)), **Copy** or **Move**, and click **Import ticked books**. **Dry run** (ticked at first) only writes to the log. When it's done, ABS scans the library.
   **Convert to one m4b** (ticked at first) does what intake does (7.5, **One m4b with chapters**): each ticked book that isn't one `.m4b` becomes one m4b with chapters, using the library's `intake.convert` settings (chapters, regions, bitrate) or their defaults. The folder you imported from keeps its files. The rows say `→ one m4b` for the books it applies to; a dry run logs what each conversion would do. An mp3 book takes a few minutes, so a big import runs for a while (watch the log). If a conversion fails, that book is imported as it is and the reason is logged.

What counts as a book: a folder with audio files in it, or a folder whose audio is only in disc folders (`CD1`, `Disc 2`, `Part 3`). Loose audio files right in the scanned folder are a book each. Up to 1000 books per scan.

Imports show on the **History** tab with the intake ones, and are sent as `import` notifications. The scan and import run like a run, so they wait for any run in progress, and runs wait for them.
