<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Requirements

#### Required

These are all shelfkeeper needs to run. Everything else is optional.

| What | Why | Notes |
|---|---|---|
| **Audiobookshelf** (ABS) with at least one book library | shelfkeeper works through ABS's API: it reads books, updates metadata, uploads covers, starts scans | Any current 2.x release. shelfkeeper must reach ABS's URL (`ABS_URL`) over the network |
| **An ABS API key** (`ABS_TOKEN`) | Logs shelfkeeper in to ABS | **Settings → API Keys** (older versions: **Settings → Users → (user) → API Token**). The user needs update, upload and delete permissions. Use an **admin**'s key if you use the audio-file tools ([Audio files: merge and embed metadata](Audio-Files)) or remove copies in conflict review ([Folder correction](Folder-Correction)): ABS only lets admins do those |
| **Docker** with the Compose plugin | Runs the image (`fa11en82/shelfkeeper`, amd64 and arm64) | The same machine as ABS is easiest, but any machine that can reach ABS works |
| **A config folder** mounted at `/config` | `config.yml`, state, logs, overlays | Writable by the container's `user:` |
| **The library folder** mounted at the **same path ABS uses** | Folder correction, intake, bulk import and conflict review read and write the book folders | Writable by the container's `user:`. If the paths have to differ, set `folders.path_map` |

Included in the image, nothing to install: ffmpeg and ffprobe (one-m4b conversion, comparing copies), Python and its libraries, the web UI.

#### Optional

None of these are needed for shelfkeeper to run. Each adds a feature; leave it out and that feature is simply off.

| Service | What it adds | Needs |
|---|---|---|
| **A download client**: qBittorrent, Transmission, Deluge, rTorrent/ruTorrent, SABnzbd or NZBGet | Intake: finished downloads go into the library on their own ([Intake: importing downloads](Intake)). With qBittorrent it can also move the download to another category and add tags afterwards (`after_import`) | The client's URL and login (qBittorrent 5.2+: an API key), a category or label for audiobooks, and the download folder mounted into shelfkeeper (read-only is fine). Without a client, a plain **watch folder** works too (`type: folder`) |
| **A sync tool** (Syncthing, rsync, Resilio…) | Intake from a seedbox: the client runs remotely, the files are synced home | The synced folder mounted into shelfkeeper; `path_map` from the client's path to it |
| **Audible's public catalog** | Confirms authors and series at intake; chapter lists for conversion (through ABS) | Internet access. No account. `audible_region`, `convert.regions` |
| **ABS's metadata providers** (Audible, Google Books, Open Library, iTunes…) | Matching books ([Metadata](Metadata)) | Set in the config (`metadata.match.providers`); no accounts |
| **Hardcover** | Fills in what Audible doesn't have: descriptions, genres, series ([Filling in what Audible doesn't have](Metadata#filling-in-what-audible-doesnt-have)) | A free API token (`HARDCOVER_TOKEN`, scope read:catalog) |
| **Open Library** | The same, as a second source | Internet access; no account |
| **Notifications**: Discord, email (SMTP), Gotify, LunaSea, ntfy, Pushbullet, Pushover, Slack, Telegram, any webhook, or Apprise | Messages about imports, reviews, errors, runs and new books in your series ([Notifications](Notifications)) | The agent's webhook, token or SMTP server; set up in **Settings → Notifications** |
| **A reverse proxy** (SWAG, Traefik, Caddy, nginx…) | HTTPS and a name for the web UI | Point it at port 8585 and keep shelfkeeper's login on; best with a login of its own in front ([Login and remote access](Security)) |

Not used and not needed: Prowlarr and indexers (removed in 1.7.0, see [Why Prowlarr search was removed (1.7.0)](Wanted-List#why-prowlarr-search-was-removed-170)), and MyAnonamouse (removed in 1.6.0).

Nothing is changed until you switch off dry-run mode ([Going live](First-Run-and-Going-Live#going-live)).
