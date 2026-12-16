# FAQ

**Will it mess up my library?**
Not without you seeing it first. The example config starts in dry-run mode: every run only logs what it would do. Covers are backed up before they change, folder moves are logged and undoable, and nothing is ever overwritten: a book that's already there waits for your decision. See [Undo and recovery](Undo-and-Recovery).

**Do I have to use every feature?**
No. Each feature runs only when its section is in the config. Many people start with [Metadata](Metadata) and [Collections](Collections), which need nothing but an ABS API key.

**Does it work with more than one library?**
Yes. Add a block per library under `libraries:`, named exactly as in ABS. Each has its own sections.

**Does it change my files?**
Only the features that are about files: [Intake](Intake) and [Bulk import](Bulk-Import) copy (or hardlink/move) books into the library, [Folder correction](Folder-Correction) renames folders, and [Audio files](Audio-Files) asks ABS to merge or embed. Metadata, collections and covers are changed in ABS only, through its API.

**Will ABS's own scan undo the changes?**
No. Changes go through ABS's API, so ABS writes them to its own records and `metadata.json`. A renamed folder keeps its inode, so ABS recognises the same book and keeps progress, bookmarks and collections.

**Is it like Kometa?**
Same idea, for audiobooks: rules in a YAML file, collections and overlays, run on a schedule. The config is its own, not Kometa's.

**What does it need from Audiobookshelf?**
An API key for a user that can update, upload and delete (ABS: **Settings → API Keys**). The audio file tools need an admin's key. It works with the ABS versions that have API keys, and with the older per-user API token.

**Can I use it with a seedbox?**
Yes. Intake waits until a sync tool such as Syncthing has copied a download completely before importing it, and `path_map` translates the seedbox's paths. See [Intake](Intake#how-the-files-reach-shelfkeeper) and [Setup](Setup).

**My series shows "Audible doesn't list this series".**
Audible names it too differently for shelfkeeper to be sure, or no book of it has an ASIN. Rename the series in ABS to Audible's name, match the books ([Metadata](Metadata)), or watch the series by its Audible link. See [Missing books](Missing-Books).

**Can it download books automatically?**
No. It keeps a wanted list (with a release calendar) of books to get however you like, and imports what your download client finishes. Prowlarr search and grabs were removed in 1.7.0. See [The wanted list](Wanted-List).

**Does it work with ebooks?**
Yes, with a Calibre library run by Calibre-Web Automated: library checks, ebook downloads handed to CWA's ingest folder, and covers from your artwork folders. CWA stays the only program that writes the library. See [Ebooks](Ebooks).

**Can I pick covers from my own folder of artwork?**
Yes: add the folder as an artwork source on the **Covers & artwork** page, **Scan sources**, then set the matches you like or match images by hand. See [Covers, artwork and overlays](Covers-and-Overlays).

**Can I make collections without editing the config?**
Yes, on the **Collections** page: your Audiobookshelf collections are imported there to edit (changes made in ABS still count), and you can make hand-picked collections or rule collections with a form and a preview. **+ Collection** on the Wanted list and Suggestions adds a book; one you don't have yet joins when it arrives. See [Collections](Collections#your-collections-made-in-the-web-ui-1240).

**Something went wrong. Where do I look?**
The **Log** page (filter it to errors), the **Overview** page (a red function has recent errors), or `config/logs/shelfkeeper.log`. Most messages are explained in [Troubleshooting](Troubleshooting). If that doesn't help, [open an issue](https://github.com/fa11en82/shelfkeeper/issues) with the log lines (remove any tokens or addresses first).
