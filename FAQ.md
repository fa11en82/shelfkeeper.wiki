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
No, not since 1.7.0. shelfkeeper was written with AI help, and some private trackers (MyAnonamouse's rule 1.7, for one) forbid AI-written tools from touching their sites, even through Prowlarr, on pain of a permanent ban. So Prowlarr search and grabbing were removed, and shelfkeeper never contacts indexers or trackers or adds downloads to your client. It keeps a wanted list and watches series and authors for you; get the books however you like, and intake files whatever lands in its category. See [Why Prowlarr search was removed](Wanted-List#why-prowlarr-search-was-removed-170).

**Something went wrong. Where do I look?**
The **Log** on the Dashboard (filter it to errors), or `config/logs/shelfkeeper.log`. Most messages are explained in [Troubleshooting](Troubleshooting). If that doesn't help, [open an issue](https://github.com/fa11en82/shelfkeeper/issues) with the log lines (remove any tokens or addresses first).

**Does intake convert mp3 books to m4b?**
Yes, since 1.9.0: anything that isn't already one `.m4b` becomes one m4b with chapters (the release's own, or Audible's through ABS when the runtime matches). The download itself isn't touched, so it keeps seeding. `intake.convert: false` turns it off. Bulk import has a **Convert to one m4b** box for the same (1.9.1). See [Intake](Intake#one-m4b-with-chapters).

**How do I get downloads into the intake category automatically?**
Create an `audiobooks` category (and a `seeding` one for after the import) in your download client and have whatever adds the downloads set it. Step by step for every client, and what to do with downloads you already have: [Intake](Intake#setting-up-the-categories-in-your-download-client).

**Does intake rename or change my downloads?**
No. Intake only reads the download and writes into the library: the new folder is named after the book's title, and the download keeps its name, files and tags, so seeding goes on. With hardlinks the library files are new links to the same data, and shelfkeeper never writes tags into a file that's still linked to a download. With qBittorrent it can move the torrent to another category afterwards (`after_import.category`); tags already on it are kept. See [Intake](Intake).

**I have two copies of the same book. Which one stays?**
When folder correction finds a book's folder already taken, the second copy waits in `_unorganized`. **Needs review → Compare…** shows both (length, bitrate, codec, files, size) and suggests one; you choose. `--conflicts` and `--resolve-conflict PATH --keep new|old` do the same from the command line. See [Folder correction](Folder-Correction).

**Which notification services does it support, and where do I set them up?**
Discord, email (SMTP), Gotify, LunaSea, ntfy, Pushbullet, Pushover, Slack, Telegram, any webhook (with your own JSON payload) and Apprise (100+ more). Set them up, test them and pick what each one gets in **Settings → Notifications**; they're saved under `settings.notifications` in config.yml. See [Notifications](Notifications).

**Can I change settings without editing YAML?**
The general settings (dry run, run times, run on start, timeout) and the notification agents, yes: **Settings** in the web UI. They're written into config.yml without touching the rest of the file. Libraries, intake, authors and collections are edited under **Settings → Config file**.
