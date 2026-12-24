<p align="center"><img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/shelfkeeper/web/logo.svg" alt="shelfkeeper logo" width="240"></p>

# shelfkeeper

**shelfkeeper keeps an Audiobookshelf library tidy, complete and growing on its own, and looks after your ebook library (Calibre-Web Automated) too.**

Audiobookshelf is great at playing audiobooks, but the housekeeping is left to you: matching books that came in without metadata, fixing messy genres and author spellings, keeping folders in one layout, building collections, filing new downloads in the right place, and noticing when the next book in a series is out. On a big library that's hours of clicking, and it starts over with every new book.

shelfkeeper does that work for you. You describe how the library should look in one config file, the way [Kometa](https://kometa.wiki) does for Plex, and it runs on a schedule as a small Docker container, making the library match and keeping it that way as books come and go.

## Screenshots

<p align="center"><img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docs/screenshots/overview.png" alt="The Overview page: Audiobookshelf, config and schedule status, one card per function with its state, and counts of collections managed and covers changed" width="100%"></p>

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docs/screenshots/collections.png" alt="Collections page: your hand-picked and rule collections, with their kind, book count and sync state" width="100%"> | <img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docs/screenshots/covers.png" alt="Covers and artwork page: each book's current cover beside the matched image from an artwork folder, with Set cover and Dismiss" width="100%"> |
| **Collections**: hand-picked and rule collections, kept in sync with Audiobookshelf | **Covers & artwork**: covers matched from your own artwork folders |
| <img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docs/screenshots/import.png" alt="Bulk import page: books found in a folder, the author folder each goes to and why, ready to import" width="100%"> | <img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docs/screenshots/runs.png" alt="Runs and jobs page: current state, run now with chosen steps, and the scheduled jobs" width="100%"> |
| **Bulk import**: where each book would go, and why, before anything moves | **Runs & jobs**: run all or chosen steps now, see and pause the schedule |
| <img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docs/screenshots/overview-light.png" alt="The Overview page in the light theme" width="100%"> | <img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docs/screenshots/login.png" alt="The login page" width="100%"> |
| **Light theme**, or match your system | **Login page**, set up in Settings › General › Security |
| <img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docs/screenshots/statistics.png" alt="Statistics page: an audiobook library's books, authors, narrators, series, length and size, how many books are one file, matched and with a cover, books added per month and top authors" width="100%"> | <img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docs/screenshots/statistics-listening.png" alt="Statistics page: listening per day for the last 30 days, the most listened books, a row per listener, and the ebook library's totals" width="100%"> |
| **Statistics**: your audiobook libraries, at a glance | **Listening** across your users, and the ebook library |

<sub>Screenshots from a demo library of public-domain classics.</sub>

> **shelfkeeper is best run locally**, on your home network. If you give it web access, it is strongly recommended that you make sure it's protected: see [Security and remote access](Security).

## Where to start

| You want to... | Go to |
|---|---|
| Install it and get a first run going, step by step | **[Setup](Setup)** |
| See what you need before you begin | [Requirements](Requirements) |
| Know what each part of the web UI does | [The web UI](Web-UI) |
| Look up an option | [Configuration reference](Configuration-Reference) |
| Fix something | [Troubleshooting](Troubleshooting) and [Undo and recovery](Undo-and-Recovery) |
| Reach it from outside your home safely | [Security and remote access](Security) |

## What it does

Each feature runs only when its section is in the config, so you can start with one and add the rest later.

| Feature | What it does | Needs |
|---|---|---|
| [Metadata](Metadata) | Matches books that are missing data with ABS's own providers (Audible, Google and others), then tidies genres, author and narrator spellings, initials, series names, language codes and title junk | ABS only |
| [Collections](Collections) | Rule-based collections (`Recently Added`, `Quick Listens`, genre + decade...) and automatic ones (one per series, author, narrator, decade...), kept in sync; or keep them in the web UI: your ABS collections imported to edit, hand-picked and rule collections, books added from the Wanted list and Suggestions | ABS only |
| [Covers, artwork and overlays](Covers-and-Overlays) | Pick covers from your own artwork folders (local or a mounted NAS share), matched to your audiobooks and ebooks, or by hand; custom covers by ASIN; badges drawn on covers: series number, NEW, runtime, ABRIDGED, or your own PNGs | ABS only; CWA login for ebook covers |
| [Intake](Intake) | Watches a download client category or a watch folder and files each finished download into the right author (and series) folder | Download client, folders mounted |
| [Bulk import](Bulk-Import) | Scans a folder of audiobooks already on disk, shows where each would go, imports the ones you tick | Folders mounted |
| [Folder correction](Folder-Correction) | Renames book folders into one layout, `Author/Series/01 - Title` by default; every move can be undone | Library mounted |
| [Audio files](Audio-Files) | Merges multi-file books into one m4b with chapters, and writes the library's metadata into the files' tags | Admin API key |
| [Suggestions and missing books](Missing-Books) | The next books of your series, books listeners pair with yours, more from your authors, and the books of your series you don't have yet, from Audible's catalog | ABS only |
| [The wanted list](Wanted-List) | Books you want, from a catalog search, suggestions and series you follow, with a release calendar; nothing is downloaded for you | ABS only |
| [Watching series and authors](Watching-Series-and-Authors) | New books of the series and authors you follow go on the wanted list automatically | Missing books / wanted list |
| [Ebooks](Ebooks) | Library checks for a Calibre library run by Calibre-Web Automated (dead entries, files Calibre doesn't list, duplicates...), and ebook downloads handed to CWA's ingest folder; CWA stays the only writer | CWA, library mounted read-only |
| [Notifications](Notifications) | Discord, ntfy, Pushover, Apprise or your own webhook, for imports, reviews, errors, finished runs and new books | A target |
| [API for scripts](API) | Everything the web UI does, over a small JSON API with tokens | |

## How it stays safe

- **Dry run first.** The example config starts with `dry_run: true`: every run only logs what it would change, as `[dry-run] ...` lines, until you switch it off.
- **Through Audiobookshelf and CWA.** Metadata, collections, covers and audio files are changed through ABS's own API and tools, so ABS keeps its own records and a rescan doesn't undo anything. The ebook library is only read; ebooks and ebook covers go in through CWA.
- **Undoable.** Every cover is backed up before it's changed, and every folder move is logged: **Restore original covers** and **Undo last folder moves** put them back. Merges and embeds keep the originals in ABS's cache.
- **Never overwrites.** A download or import whose book is already in the library waits for your decision instead.

## How a run works

A run goes through the steps in this order, each only if its section is in the config:

**intake → ebooks → metadata → folders → files → collections → covers → missing → search**

Runs happen on a schedule (`settings.schedule`, default 03:00), when the container starts (`run_on_start`), or when you click **Run** in the web UI. Intake also checks the download client on its own every few minutes, and any step can be given its own times. See [First run and going live](First-Run-and-Going-Live).

## Links

- [Repository and README](https://github.com/fa11en82/shelfkeeper)
- Images: [Docker Hub](https://hub.docker.com/r/fa11en82/shelfkeeper) and `ghcr.io/fa11en82/shelfkeeper` (see [Docker image](Docker-Image))
- [Report a problem](https://github.com/fa11en82/shelfkeeper/issues)
- Questions, or just to say hi: [#repo-chat](https://discord.gg/bEDxMuupYX) on Discord
- Questions, or just to say hi: find me on Discord, [fa11en82](https://discord.com/users/495083764758872064)
- [Licenses](Licenses): MIT, plus the libraries' own licenses
