<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Intake: importing downloads

Intake watches one category in your download client, or a watch folder. When a download in it is finished and complete on disk, intake copies the book into your library, in the right author folder, then tells ABS to scan.

## How the files reach shelfkeeper

Shelfkeeper must see the downloaded files. Two common setups:

- **Same machine.** The client saves to `/data/downloads/audiobooks` and shelfkeeper mounts that same folder.
- **Remote seedbox plus a sync tool.** The client saves on a seedbox, and a sync tool such as Syncthing copies the folder to your server. Intake waits until the sync is complete before importing.

`path_map` translates the client's path into the path inside the shelfkeeper container. For example, the client reports `/data/torrents/audiobooks/Some Book`, the sync tool puts it on your server at `/srv/synced/audiobooks/Some Book`, and you mount `/srv/synced` into the container at `/downloads`:

```yaml
# docker-compose.yml
    volumes:
      - ./config:/config
      - /srv/audiobooks:/audiobooks          # the library: same container path as in ABS
      - /srv/synced:/downloads               # where the downloads arrive
```

```yaml
# config.yml
    intake:
      path_map:
        /data/torrents: /downloads
```

## The download client

Set `client:` under `intake:`, with the `type` of client and how to reach it. Keep keys and passwords in `.env` and
pass them through in `docker-compose.yml`.

| `type` | Needs | Category is | `after_import` |
|---|---|---|---|
| `qbittorrent` | `url`; `api_key` (5.2+) or `username` + `password` | the category | `category` and `tags` |
| `transmission` | `url` (e.g. `http://transmission:9091`); `username` + `password` if set | a label, or the last folder of the download directory | `category` swaps the label; `tags` add labels |
| `deluge` | `url` of the web UI (e.g. `http://deluge:8112`), its `password` | a label (turn on the **Label** plugin) | `category` (no tags in Deluge) |
| `rtorrent` | `url` of the XML-RPC endpoint (e.g. `https://host/RPC2`, as ruTorrent and Flood use); `username` + `password` if set | the ruTorrent label | `category` (no tags in rTorrent) |
| `sabnzbd` | `url`, `api_key` (**Config → General**) | the category | none (finished jobs can't be changed) |
| `nzbget` | `url` (e.g. `http://nzbget:6789`); `username` + `password` (**Settings → Security → ControlUsername / ControlPassword**) | the category | `category` |
| `folder` | `path`: a folder inside the container | not used | none |

```yaml
    intake:
      client:
        type: qbittorrent           # see the table
        url: ${CLIENT_URL}          # e.g. http://qbittorrent:8080
        api_key: ${CLIENT_API_KEY}  # qBittorrent 5.2+: Tools → Options → WebUI → API key
        # username: ${CLIENT_USER}  # instead of api_key, or for clients that log in
        # password: ${CLIENT_PASSWORD}
        # verify_ssl: false         # only for a self-signed https certificate
      category: audiobooks          # the category (or label) to watch
```

Notes per client:

- **qBittorrent**: the older form `qbittorrent: { url: ..., api_key: ... }` (without `client:`) still works.
- **Transmission**: give the address without a path; shelfkeeper adds `/transmission/rpc`. Without labels, put the
  audiobooks in their own download folder (e.g. `/downloads/audiobooks`) and set `category: audiobooks`.
- **Deluge**: shelfkeeper talks to the web UI, which must be connected to the daemon (it connects to the first one if
  it isn't).
- **rTorrent**: needs an XML-RPC endpoint (`/RPC2`) your web server exposes; ruTorrent's labels are the categories.
- **SABnzbd / NZBGet**: finished jobs come from the history. Usenet downloads are unpacked after downloading, so
  readiness is judged by `settle_minutes` alone (no size check). SABnzbd refuses requests to hostnames it doesn't
  know: add the name shelfkeeper uses (e.g. `sabnzbd`) under **Config → Special → host_whitelist**.
- **Watch folder** (`type: folder`): for any other downloader (aria2, rqbit, JDownloader, a manual copy...). Every
  file or folder that appears in `path` is a download; it's imported once nothing in it has changed for
  `settle_minutes` and no temporary files (`.part`, `.!qB`, Syncthing's) are left. `path` is the folder **inside the
  container**, so `path_map` isn't needed. With `mode: copy` the originals stay; use `mode: move` to empty the folder.

#### Setting up the categories in your download client

Intake works on its own once every audiobook download lands in **one category** (or label) that nothing else uses. You need two:

| Category | What it's for | Save path (example) |
|---|---|---|
| `audiobooks` | Intake watches this one: every new audiobook download goes here | `/data/downloads/audiobooks` |
| `seeding` | Intake moves a download here after importing it (`after_import.category`), so it's never looked at twice | `/data/downloads/seeding` |

The names are up to you; `category:` and `after_import.category` in the config must match them exactly, capitals included. Keep both save paths on the **same disk as the library**, inside the one folder you mount into shelfkeeper and ABS ([Copy, hardlink or move](Intake#copy-hardlink-or-move)): then hardlinks work, and moving a download to `seeding` is an instant rename that keeps the library's hardlinked copy intact.

**qBittorrent**
1. In the left sidebar under **Categories**, right-click → **Add category…**. Name `audiobooks`, save path `/data/downloads/audiobooks`. Do the same for `seeding` (`/data/downloads/seeding`).
2. **Tools → Options → Downloads**: set **Default Torrent Management Mode** to **Automatic**, and **When Category Save Path changed** to **Relocate torrent**. Automatic mode is what puts a torrent in its category's folder, and moves it when intake changes the category.
3. When you add a torrent, pick `audiobooks` under **Category** in the add dialog. For RSS: **View → RSS Reader → RSS Downloader**, edit the rule and set **Assign Category** to `audiobooks`.

**Transmission**
- Transmission has no categories. Use a download folder of its own: when you add a torrent, set **Destination folder** to `/data/downloads/audiobooks`, and set `category: audiobooks` (the last folder name). Transmission 4 also has labels (torrent **Properties**); a label named `audiobooks` works too.
- `after_import.category` swaps the label; it doesn't move files.

**Deluge**
1. **Preferences → Plugins**: tick **Label** (web UI: the same, then reload the page).
2. In the sidebar under **Labels**, right-click → **Add Label** `audiobooks`, then **Label Options → Folders**: tick **Apply folder settings** and set the download folder (and optionally **Move completed to**). Add `seeding` the same way.
3. A label is set after adding a torrent (right-click → **Label**). To make it automatic, in **Label Options → Trackers** list the trackers whose torrents should get the label.

**rTorrent / ruTorrent**
1. When adding a torrent, type `audiobooks` in the **Label** field (or right-click a torrent → **Labels → New label**).
2. Optional: the **autotools** plugin (**Settings → Autotools**) can move finished torrents by label, and its watch-folder option can give everything dropped in a folder a label.

**SABnzbd**
1. **Config → Categories**: add `audiobooks`, with **Folder/Path** `audiobooks` (relative to the completed folder) or a full path; add `seeding` if you like (finished jobs can't be changed, so `after_import` does nothing here).
2. When adding an NZB, pick the category, or map your indexers' audiobook category to it under **Config → Categories → Indexer Categories / Groups** (e.g. `audio.audiobook`).

**NZBGet**
1. **Settings → Categories**: set **Category1.Name** to `audiobooks` and **Category1.DestDir** to the folder; add a second category `seeding` the same way. **Save all changes** and reload.
2. Pick the category when adding an NZB, or set it in the tool that sends NZBs.

**Anything else** (aria2, JDownloader, a manual copy...): use `type: folder` and make the downloader save finished books into that folder.

**Making it automatic.** Whatever adds the downloads has to set the category: an RSS rule, autobrr (the **Category** field of a filter's action), a browser extension's "add with category" setting, or the client's own watch folder (qBittorrent: **Options → Downloads → Monitored folder**, with the download path set to the category's folder). shelfkeeper itself never adds downloads ([Why Prowlarr search was removed (1.7.0)](Wanted-List#why-prowlarr-search-was-removed-170)); it imports whatever finishes in the category.

**For existing users** (a client full of audiobooks already):
1. Create the two categories as above.
2. Downloads that are **already in your library**: put them in `seeding`, not `audiobooks`. In `audiobooks`, intake would find them already in the library and list each under **Needs review** (nothing is overwritten, but it's noise).
3. Downloads **not yet in the library**: set them to `audiobooks`. Intake imports them on its next check.
4. With qBittorrent in Automatic mode, changing the category moves the files to the category's folder. If they're on another disk, that's a slow copy, and existing hardlinks to them become separate copies. Pick save paths on the same disk to avoid that.
5. Set `category:` / `after_import.category` and `path_map` (the client's save path → the same folder inside shelfkeeper) in the config, then try it with a dry run ([Trying it](Intake#trying-it)) before turning intake on for real.

## Finding the author

Intake reconciles two sources:

| Source | What it gives | Setting |
|---|---|---|
| **Audible** | Official author spelling and series, by ASIN or by title | `audible_region: us` (default; `null` turns it off) |
| **The download** | An `.opf` or `metadata.json`, then the audio tags (album artist, then artist without the narrators) | always on |

- **MyAnonamouse isn't used** (removed in 1.6.0). MAM's rule 1.7 doesn't allow tools written with AI help to use its site or API, and shelfkeeper is one. A config with `intake.mam` is refused with a message saying so: delete it, and `MAM_ID` from `.env`. For the same reason shelfkeeper no longer searches any indexer at all (see [Why Prowlarr search was removed (1.7.0)](Wanted-List#why-prowlarr-search-was-removed-170)).
- **Audible** is only trusted when the title matches and it shares an author with the other sources, so a wrong search result can't win.
- **Choosing the folder:** if any source names an author folder that already exists, that folder is used. Otherwise a new folder gets Audible's spelling, then the files'. As a last resort, the download name is matched against your existing author folders.
- **Co-authors** follow the library's `authors` rules (see [Co-authors: who the book belongs to](Metadata#co-authors-who-the-book-belongs-to)): roles dropped, main author first, team and anthology folders. When the lead is unclear (`unclear: review`), the book goes to the review folder.
- If nothing works, the book goes to `unknown_author_folder` (default `_unorganized`) for you to sort.

The **History** tab shows what each source said for every download.

## Where the book goes

`<library>/<Author>/<download name>`, following the style your library already uses:

- **Existing author folders are reused** when the name matches loosely: `J.N. Chaney`, `J. N. Chaney` and `jn chaney` are the same author, and so are `A, B` and `B, A`.
- **New author folders copy your library's habits**, learned from the folders already there:
  - several authors: `A, B` together or the first author only (`multi_author: auto | combined | first`);
  - initials: `J.R.R.` or `J. R. R.` (`initials: auto | compact | spaced | keep`);
  - characters that can't be used in folder names (`replace`, default `:` → `꞉` and `?` → `_`).
- **Book folder name** (`folder_name: title`, the default from 1.9.6): the new folder is named after the book's title: Audible's title when the book was found there, else the files' album tag, else the download's name without the author, `[ASIN]`, bitrate and similar. `Blessed by Death_ An Archmage's Second Life [B0HBHZX2QN].m4b` becomes `Euterpe/Blessed by Death꞉ An Archmage's Second Life`. `folder_name: download` keeps the download's own name, as before.
- **The download is never touched.** Only the new folder in the library gets the clean name: the download keeps its name, files and tags, so it keeps seeding as it is. With `mode: hardlink` the library files are hardlinks of the download's files in the new folder (the folder and links are new; the download's own names stay); conversion writes a new file; and embedding metadata skips books whose files are still linked to a download (see [Audio files: merge and embed metadata](Audio-Files)). You can mount the download folder read-only (`:ro`) to be sure.
- **Series folders**: if the author folder already has a folder for the book's series, the book goes inside it (`nest_series: true`).

## Copy, hardlink or move

| `mode` | What happens |
|---|---|
| `hardlink` (default) | Links the files instead of copying them: the book appears in the library and the download keeps seeding, with no extra disk space. Only possible when the download folder and the library are on the same file system and inside one container mount; otherwise it copies and says so once in the log. |
| `copy` | Copies the files. Seeding and syncing are not affected, but the book takes its space twice. |
| `move` | Moves the files. A torrent client can no longer seed them. With a watch folder, this empties it. |

Files are placed under a hidden temporary `.<name>.shelfkeeper-partial` name (ABS ignores hidden folders, 1.24.1); each file's size is checked before the folder gets its real name, so ABS never sees half a book.

**Why hardlink is the default (1.8.0).** A hardlink is a second name for the same file on disk. The library gets the book at once, the torrent keeps seeding from the original name, and nothing is stored twice; when the client later deletes the download, the library copy stays. Moving or renaming the library folder (folder correction) doesn't affect the download either.

**What not to do with hardlinked books.** Both names share one file, so anything that writes *into* the file changes the download too, and the torrent then fails its check:
- **ABS's Embed metadata** writes the new tags into the existing file. shelfkeeper's own embed step skips books that are still linked (`skip_hardlinked`, [Embed metadata](Audio-Files#embed-metadata)) and embeds them once the download is gone. Don't use **Embed metadata** in ABS's own menus on a book that's still seeding.
- **Merging into one m4b** is fine: it writes a new file and only takes the originals out of the library folder.
- Covers, `metadata.json`/`.opf` and folder moves are separate files or renames, so they're fine too.

**Converting to one m4b (1.9.0).** A download that isn't a single `.m4b` (mp3s, several m4b or m4a files, one mp3, flac, opus...) is built into **one new `.m4b` with chapters** in the library; see **One m4b with chapters** below. Its other files (cover, `.opf`...) are linked or copied as above. The download's own audio files are left as they are, so it keeps seeding; the m4b is a new file and takes its own space. A single `.m4b` download is linked as it is.

For hardlinks to work in Docker, the download folder and the library must be inside the **same container mount** (for example `- /srv/media:/srv/media`, holding both). Two separate mounts count as two file systems even on the same disk, and intake then copies (the log says so once). Set `mode: copy` to always copy.

#### One m4b with chapters

```yaml
      convert:                      # on by default; convert: false imports the files as they are
        chapters: files             # files: keep the release's chapters, else Audible's | audible: Audible's first
        regions: [us, ca, uk, au]   # Audible regions to try for chapters, like ABS's region picker
        tolerance_seconds: 30       # Audible's runtime must match the audio this closely
        bitrate: 128k               # the most to encode at (the source's bitrate if lower)
        timeout_minutes: 240
```

What happens to each download that isn't already one `.m4b`:

1. **Order.** Files go in disc/track order when every file has those tags, otherwise in natural name order (`2` before `10`, `CD1/` before `CD2/`).
2. **Audio.** AAC files (m4b, m4a, aac) with the same sample rate and channels are joined **without re-encoding**: no quality loss, and it takes seconds. Anything else (mp3, flac, opus...) is encoded to AAC with ffmpeg at the source's bitrate, at most `bitrate`; a 10-hour mp3 book takes a few minutes.
3. **Chapters**, with the default `chapters: files`:
   - the release's own chapters when it has real ones (a file with two or more), each file's chapters shifted by the length of the files before it;
   - otherwise **Audible's chapters** for the book's ASIN (when intake found the book on Audible, 7.3). They're fetched through Audiobookshelf's own chapter lookup, the same as **Lookup** in ABS's chapter editor, trying each of `regions` in turn. They're used only when Audible's runtime matches the audio within `tolerance_seconds`; a release with Audible's "This is Audible" intro and outro cut off is matched too, with the chapters shifted to fit. When several regions match, the closest wins;
   - otherwise one chapter per file, named from the file's title tag (or its name).
   With `chapters: audible`, Audible's chapters are tried first, then the release's.
4. **Tags and cover.** The m4b gets the title, author(s), and the cover (a `cover.jpg`/`folder.jpg` in the download, or the first file's embedded picture). ABS reads them on its scan.
5. **Check.** The m4b is written under a temporary name, its length is checked against the files', and only then does the book folder get its real name. There must be free space for it first.

If anything goes wrong (a damaged file, no ffmpeg, a timeout), the book is imported **as it is**, and the log, the Downloads page and the notification say why. Nothing is lost; ABS's **merge into one m4b** ([Merge into one m4b](Audio-Files#merge-into-one-m4b)) can still do it later.

The log shows what was done, e.g.:
```
[Audiobooks] intake: 'Some Book': converting 12 mp3 files -> one m4b (AAC 64k), 38 chapters from Audible us, runtime within 1s, Audible branding trimmed
```
A dry run shows the same line as `would convert: ...` without writing anything.

## After the import, and reviews

```yaml
      after_import:
        category: seeding                       # move the download to this category
        tags: []                                # tags to add to every imported download
        tracker_tags: { example-tracker.org: EX }   # add a tag when the tracker matches
```

After a book is safely in the library, the download gets its tags and moves to `category`, as far as the client supports it (see the table in 7.2; what a client can't do is skipped with a note in the log). With qBittorrent's Automatic Torrent Management on, the category change also moves its files to that category's folder, which takes them out of the synced download folder. If the client can't be reached, this is retried on the next check.

**Needs review.** Intake never overwrites anything. A download waits on the **Downloads (intake)** page under **Waiting for review** when:

- the book is already in the library: the target folder exists, or a folder with the same name is anywhere in that author's folder;
- the download has no audio files.

Nothing is copied, and the download stays in its category, untouched. Choose one:

| Button | Effect |
|---|---|
| **Keep library copy** | The book in the library is right. The download gets its tags and category (`after_import`). |
| **Check again** | Look at it again on the next check, for example after you removed or renamed the library copy. |
| **Ignore** | Leave the download alone and stop asking. |

## Timing and notifications

- Intake checks every `interval_minutes` (default 10), and at the start of every scheduled run.
- A download is only taken when it's finished in the client **and** complete in the download folder: total size reached, no temporary sync files, and nothing changed for `settle_minutes` (default 5).
- Each download is handled once. This is remembered in `config/state/state.json` under `intake`.
- Messages for imports and reviews: see [Notifications](Notifications). The older `discord_webhook` under `intake:` still works and posts both.

## Trying it

1. Uncomment the `intake:` section in the config and fill it in. Keep `dry_run: true`.
2. On **Runs & jobs**, tick only **intake** and click **Run** (or **Run intake now** on the Downloads page).
3. The log shows each download and what would happen to it, for example:
   ```
   [Audiobooks] intake: 'Some Book' authors: Audible Jane Doe; files Jane Doe
   [dry-run] [Audiobooks] intake: Some Book  ->  Jane Doe/Some Book  (author from Audible)
   [dry-run] [Audiobooks] intake: qBittorrent: 'Some Book' tag EX, category -> seeding
   ```
4. When it's right, go live ([Going live](First-Run-and-Going-Live#going-live)).
