<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# The web UI

**Login** (1.28.0): a login page (or the browser's pop-up) set up in **Settings → General → Security**, with *Remember me* and a log-out button in the top bar ([Login and remote access](Security)).

A menu on the left opens a page per function (1.13.0). Each page has its own address (`/#metadata`), so it can be bookmarked. The **Dry run** switch in the top bar is `settings.dry_run` itself (1.24.1): it applies to everything, the scheduled runs, the download check and every action you start in the web UI (Run, Update, Move, Apply, Undo…). Switching it saves the setting in config.yml straight away (turning it off asks first); **Settings → General** shows the same switch. Bulk import has its own **Dry run** tick that starts as the setting says, to preview or import one batch either way.

**Overview**: the status of everything at a glance.
- **Audiobookshelf** (reachable or not, checked once a minute), **Config** (valid, dry run or live) and **Now** (what's running, or the next scheduled run).
- A card per function: **green** when it works and has had no error in the last 24 hours, **red** when it has (with the latest error), **grey** when it isn't set up. Counts show what's waiting for you: downloads to review, match suggestions, books in the review folder, wanted books… Click a card to open its page.
- Counters for collections, covers, matches, folder moves and imported downloads.

Every function page starts with the same status line, the function's errors from the last 24 hours with **Clear errors** (it turns green again until the next error; errors stay in the log and in `config/state/errors.json` for 7 days), and **Run … now** for steps that run on their own.

**Downloads (intake)**: **Pending downloads** (1.16.0), what your download client has in the intake category that isn't in the library yet, updated every 15 seconds while the page is open:
- **downloading** with its progress, speed and time left; **stalled** (no peers sending) or **error** (the client reports one, such as missing files) when it's stuck;
- **waiting** once it's finished but can't go in yet: not in the download folder here yet (your sync hasn't brought it), still syncing, or files changed in the last few minutes (`settle_minutes`);
- **ready**: goes in on the next download check (every `interval_minutes`; **Run intake now** checks at once).

It reads the client named in `intake.client` (qBittorrent, Transmission, Deluge, rTorrent, SABnzbd, NZBGet; SABnzbd and NZBGet show their queue too). With a watch folder there's no progress to show, only waiting and ready. Downloads already imported, sent to review or ignored aren't listed.

Below it: **Waiting for review**, the downloads intake left for you (see [After the import, and reviews](Intake#after-the-import-and-reviews)), and **Downloads**, every download it looked at, what it decided and where the book went.

**Calendar** (1.18.0): the wanted list on a release calendar, with **Week**, **Month** (the default) and **Year** views, colour-coded like Sonarr's and Radarr's: not out yet, out but not in the library, in the library, skipped. See 17.4.

**Metadata**: **Match suggestions** (see [Metadata](Metadata)), **Fix metadata** (matching and cleanup for the books you list, one folder per line, relative to the library folder like `Frank Herbert/Dune` or as a full path; **Missing details** lists the books missing an ASIN, or whatever `when_missing` lists, and those matched to an edition of the wrong length; **Author fixes** the books your `authors` rules would change, see [Co-authors: who the book belongs to](Metadata#co-authors-who-the-book-belongs-to); **Preview** writes what would change to the log, **Update** does it) and **No match found**.

**Folders**: **Review folder**, the books waiting in `_unorganized` with **Fix folder…**, **Compare…** and **Dismiss** (see [Folder correction](Folder-Correction)); **Fix folders** (the folders you list, one per line; **No author folder** fills in the book folders that sit straight in the library folder; **Preview** / **Move**); **Folder moves**, every move from → to; **Undo last folder moves**.

**Files**, **Collections** (your collections: imported from ABS, hand-picked or rule-based, see [Your collections, made in the web UI (1.24.0)](Collections#your-collections-made-in-the-web-ui-1240); suggested universe collections; every collection in ABS), **Covers & artwork** (artwork sources, matched artwork, match by hand and **Restore original covers**; see [Artwork sources (1.23.0)](Covers-and-Overlays#artwork-sources-1230)), **Ebooks** ([Ebooks (Calibre-Web Automated)](Ebooks)) and **Suggestions** (1.19.0, replaces Missing books: the next books of your series, books listeners pair with yours, and more from your authors, each with **Want** and **Dismiss**; see 15).

**Wanted**: **Find a book** (search Audible by title, author or series and choose what to add, or **Want series** on a book to add its whole series; **Library** picks which of your libraries the book is for) and the books you want, from that search, missing books, watched series and authors, or added by hand, with **Skip** and **Remove** (see [The wanted list and watching series and authors](Wanted-List)). **Bulk import**: import from a folder (see [Bulk import](Bulk-Import)). Notifications are under **Settings** (1.14.2); the dot next to **Settings** in the menu shows their status.

**Statistics** (1.29.0, under System): what's in your libraries and how they're used, read from Audiobookshelf and Calibre's database (nothing is changed).
- **Each audiobook library**: books, authors, narrators, series, genres, total listening length, size on disk, average book length and audio files; how many books are one audio file (the rest can be merged, see [Merge into one m4b](Audio-Files#merge-into-one-m4b)), matched to Audible (ASIN) and have a cover; books added per month (two years); top authors, narrators, series and genres; publication decades, languages, and the longest and largest books.
- **Listening** (needs an admin API key): hours listened in total and in the last 30 days, listening per day, the most listened books, and a row per user (all time, last 30 days, books finished, last seen).
- **Podcast libraries**: shows, episodes, length and size.
- **Ebooks** (with `ebooks:` set up): books, authors, series, publishers, files and size; formats and the space each takes; covers, ISBNs and ratings; books added per month; top authors, series and tags; publication decades and languages.
- **Disk space** of the disks the libraries are on (two folders on one disk show as one row), and what shelfkeeper has done: books merged, imports, the wanted list, followed series and managed collections.

<p align="center"><img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docs/screenshots/statistics.png" alt="The Statistics page: an audiobook library" width="48%"> <img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docs/screenshots/statistics-listening.png" alt="The Statistics page: listening and ebooks" width="48%"></p>

The numbers are read in the background (a big library takes a few seconds) and kept for 30 minutes; **Refresh** reads them again. Each bar shows its value when you point at it, and each chart over time has a **Table** under it.

**Runs & jobs**
- **Now**: what's running, the last run and its result, the next scheduled run, the mode, Audiobookshelf and the config.
- **Run now**: choose steps and a library, then **Run**. Steps that run on command only (**metadata** and **folders**, unless you changed them) start unticked; those only touch the books and folders you point them at (the Metadata and Folders pages). Only one run happens at a time.
- **Jobs**: every scheduled job: the main run, steps on their own schedule (`step_schedules` below), steps that run on command only and the download check. Each shows when it runs, its next and last run, **Run now** and **Pause** (on-command jobs have only **Run now**). A paused job skips its schedule until you resume it, also after a restart (kept in `config/state/jobs.json`).

**Log**: streams live. Untick **Follow** to scroll back. Type in the filter box, or pick **Warnings and errors** or **Errors only**, to show only matching lines; **Search all logs** (or Enter) searches the log files too, back to before the last restart, and **Back to live log** returns.

**Settings → Config file** (1.21.0; was the Config tab): edit `config.yml` in the browser. Ctrl+S saves. A saved config applies on the next run, and schedule changes apply straight away.

**Settings** (1.10.0) has six sections along the top:
- **General**: **Dry run**, **Run times**, **Run on start** and the ABS request timeout, as switches and fields. **Save changes** writes them into `settings:` in config.yml; the rest of the file, comments included, is left as it is, and the previous version goes to `config.yml.bak`. Below them, **Appearance** sets the theme: **Light**, **Dark** or **Match system** (the default), saved in your browser; the sun/moon button at the top right switches too.
- **Notifications**: one page per agent (Discord, Email, Gotify, LunaSea, ntfy, Pushbullet, Pushover, Slack, Telegram, Webhook, Apprise). Each has **Enable agent**, its settings, the **Notification types** it gets, **Save changes**, **Test** (sends a test with what's in the form, before saving) and **Remove**. A green dot in the list marks an enabled agent, orange a disabled one. **Test all saved agents** sends one message to every enabled agent in config.yml. See 14.
- **Connections** (1.17.0; was API tokens): the apps that connect to shelfkeeper (Homepage, Home Assistant, Uptime Kuma, a calendar app, your scripts), each with its own key, when it last connected, and **Remove**. Adding one shows a ready-to-paste example for that app. Below it, the **API** card: how to send the key and the main endpoints (see [API for scripts](API)). `/#connections` opens it.
- **Backups** (1.21.0): **Back up now**, **Download config.yml** and **Download config.yml.bak** (the config before the last save from the web UI). **Automatic backups**: off, every day, every week (a weekday) or every month (a day, 1 to 28), at a time, keeping the newest N (default 14); a scheduled backup is skipped when `config.yml` hasn't changed since the newest one. **Restore** lists `config.yml.bak` and the backups (`config/backups/`), each with **Download**, **Restore** and **Delete**, and **Restore from a file…** takes a file from your computer. A restore checks the file first, backs up the current config, and is used from the next run. API keys can't reach backups, only the password can. The schedule is in `config/state/backups.json`.
- **Config file** (1.21.0; was the Config tab): the whole `config.yml` (see above).
- **About**: the version, the config file in use, **This version** (the What's new window again), and links to the wiki, changelog, source and image.

**What's new** (1.21.0): the first time you open the web UI after an update, a window shows what changed since the version that browser last saw (each browser keeps its own; a new browser starts at the current version).

Libraries, intake, authors and the other per-library settings stay in **Settings → Config file**.
