<p align="center"><img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/shelfkeeper/web/logo.svg" alt="shelfkeeper logo" width="240"></p>

# shelfkeeper

**shelfkeeper keeps an Audiobookshelf library tidy, complete and growing on its own.**

Audiobookshelf is great at playing audiobooks, but the housekeeping is left to you: matching books that came in without metadata, fixing messy genres and author spellings, keeping folders in one layout, building collections, filing new downloads in the right place, and noticing when the next book in a series is out. On a big library that's hours of clicking, and it starts over with every new book.

shelfkeeper does that work for you. You describe how the library should look in one config file, the way [Kometa](https://kometa.wiki) does for Plex, and it runs on a schedule as a small Docker container, making the library match and keeping it that way as books come and go.

## Where to start

| You want to... | Go to |
|---|---|
| Install it and get a first run going, step by step | **[Setup](Setup)** |
| See what you need before you begin | [Requirements](Requirements) |
| Know what each part of the web UI does | [The web UI](Web-UI) |
| Look up an option | [Configuration reference](Configuration-Reference) |
| Fix something | [Troubleshooting](Troubleshooting) and [Undo and recovery](Undo-and-Recovery) |

## What it does

Each feature runs only when its section is in the config, so you can start with one and add the rest later.

| Feature | What it does | Needs |
|---|---|---|
| [Metadata](Metadata) | Matches the books you point it at with ABS's own providers (Audible, Google and others), fills in what Audible doesn't have (ISBN, original year, series) from Hardcover and Open Library, makes new covers square, then tidies genres, author and narrator spellings, initials, series names, language codes and title junk | ABS only (Hardcover token optional) |
| [Co-authors](Metadata) | Rules for books with several authors: translators and the like out of the author list, the co-author you collect first, books stay in the author folder you filed them under, team folders, an anthology folder, franchise folders (Star Wars and the like, whoever wrote the book); unclear ones wait in `_unorganized` | ABS only |
| [Collections](Collections) | Rule-based collections (`Recently Added`, `Quick Listens`, genre + decade...) and automatic ones (one per series, author, narrator, decade...), kept in sync | ABS only |
| [Covers and overlays](Covers-and-Overlays) | Custom covers from a folder, and badges drawn on covers: series number, NEW, runtime, ABRIDGED, or your own PNGs | ABS only |
| [Intake](Intake) | Watches a download client category or a watch folder and files each finished download into the right author (and series) folder, named after the book's title, converted to one m4b with chapters when needed; the download is never changed, and can be moved to a seeding category afterwards. The Downloads page shows what's still downloading, stalled or waiting, with progress | Download client or watch folder, folders mounted |
| [Bulk import](Bulk-Import) | Scans a folder of audiobooks already on disk, shows where each would go, imports the ones you tick | Folders mounted |
| [Folder correction](Folder-Correction) | Renames book folders into one layout, `Author/Series/01 - Title` by default, reusing your author folders' spelling; checks every move in ABS and clears left-behind missing entries; books it can't file without you wait in `_unorganized`, and two copies of the same book can be compared to keep the better one; every move can be undone | Library mounted |
| [Audio files](Audio-Files) | Merges multi-file books into one m4b with chapters, and writes the library's metadata into the files' tags | Admin API key |
| [Suggestions and missing books](Missing-Books) | What to get next: the next books of your series (with a notice when a new one appears), books listeners pair with yours, and more from your authors, from Audible's catalog | ABS only |
| [The wanted list](Wanted-List) | Books you want, found by searching Audible by title, author or series, and marked once they're in the library. shelfkeeper doesn't search or download ([why](Wanted-List#why-prowlarr-search-was-removed-170)) | ABS only |
| [Watching series and authors](Watching-Series-and-Authors) | New books of the series and authors you follow go on the wanted list automatically | Missing books / wanted list |
| [Notifications](Notifications) | Discord, email, Gotify, LunaSea, ntfy, Pushbullet, Pushover, Slack, Telegram, webhooks or Apprise, for imports, reviews, errors, finished runs and new books; set up and tested in **Settings → Notifications** | An agent |
| [API for scripts](API) | Everything the web UI does, over a small JSON API. **Settings → Connections** gives each app its own key, with ready-to-paste setups for Homepage, Home Assistant and Uptime Kuma (`/api/summary`) | |

## How it stays safe

- **Dry run first.** The example config starts with `dry_run: true`: every run only logs what it would change, as `[dry-run] ...` lines, until you switch it off.
- **Through Audiobookshelf.** Metadata, collections, covers and audio files are changed through ABS's own API and tools, so ABS keeps its own records and a rescan doesn't undo anything.
- **Undoable.** Every cover is backed up before it's changed, and every folder move is logged: **Restore original covers** and **Undo last folder moves** put them back. Merges and embeds keep the originals in ABS's cache.
- **Never overwrites.** A download or import whose book is already in the library waits for your decision instead.
- **Downloads untouched.** Intake reads downloads and writes only into the library, so seeding goes on as it was.
- **Checked.** After folder moves it waits for ABS's scan and confirms each book is at its new folder.

## How a run works

A run goes through the steps in this order, each only if its section is in the config:

**intake → metadata → folders → files → collections → covers → missing → search**

Runs happen on a schedule (`settings.schedule`, default 03:00), when the container starts (`run_on_start`), or when you click **Run** in the web UI. Intake also checks the download client on its own every few minutes, and any step can be given its own times. See [First run and going live](First-Run-and-Going-Live).

## Links

- [Repository and README](https://github.com/fa11en82/shelfkeeper)
- Images: [Docker Hub](https://hub.docker.com/r/fa11en82/shelfkeeper) and `ghcr.io/fa11en82/shelfkeeper` (see [Docker image](Docker-Image))
- [Report a problem](https://github.com/fa11en82/shelfkeeper/issues)
- [Licenses](Licenses): MIT, plus the libraries' own licenses
