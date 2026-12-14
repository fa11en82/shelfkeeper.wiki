# Configuration reference

Everything lives in `config/config.yml`. On first start shelfkeeper writes an example there, with every section explained in comments and `dry_run: true`. Edit it under **Settings → Config file** in the web UI: **Validate** checks it without saving and names the setting that has a problem; **Save** keeps the previous version as `config.yml.bak`. An unknown key is an error, so a typo is caught instead of ignored.

This page lists every option. The feature pages explain how each one behaves.

```yaml
abs:          # how to reach Audiobookshelf
settings:     # schedule, dry run, notifications: for the whole install
libraries:    # one block per ABS library, by its exact name
  Audiobooks:
    intake:               # Intake
    authors:              # Metadata (co-authors)
    metadata:             # Metadata
    folders:              # Folder correction
    files:                # Audio files
    collections:          # Collections
    dynamic_collections:  # Collections
    overlays:             # Covers and overlays
    missing:              # Missing books
    search:               # The wanted list
    watch:                # Watching series and authors
```

## Environment variables in the config

`${VAR}` is replaced with the container's environment variable `VAR`, and `${VAR:-default}` uses `default` when it isn't set. Keep tokens, keys and passwords in `.env`, pass them in `docker-compose.yml`, and refer to them like this. A `${VAR}` that isn't set and has no default is a config error.

## abs

| Key | Default | |
|---|---|---|
| `url` | `${ABS_URL}` | How shelfkeeper reaches ABS, e.g. `http://audiobookshelf:80` on the same Docker network |
| `token` | `${ABS_TOKEN}` | An ABS API key for a user that can update, upload and delete. The [audio file tools](Audio-Files) need an admin's key |

## settings

| Key | Default | |
|---|---|---|
| `schedule` | `["03:00"]` | Daily run times, `HH:MM` in the container's `TZ` |
| `step_schedules` | `{ metadata: manual, folders: manual }` | Per step: times of its own (`"05:30"` or a list), `manual` (only when you start it) or `run` (in the main run). Metadata and folders are `manual` unless you set them, e.g. `{ folders: run, missing: "05:30" }`. Steps: `metadata folders files collections covers missing search` (intake has `interval_minutes`) |
| `run_on_start` | `true` | Also run when the container starts |
| `dry_run` | `true` in the example | Log what would change, change nothing |
| `delete_removed_collections` | `true` | Delete collections shelfkeeper created that you remove from the config |
| `delete_below_minimum` | `true` | Delete its collections that drop under `minimum_items` |
| `asset_directory` | `/config/assets` | Custom covers (see [Covers and overlays](Covers-and-Overlays)) |
| `request_timeout` | `60` | Seconds to wait for ABS |
| `notifications` | none | A list of agents: `discord`, `email`, `gotify`, `lunasea`, `ntfy`, `pushbullet`, `pushover`, `slack`, `telegram`, `webhook`, `apprise`. Each takes `enabled`, `name`, `events` and its own settings (see [Notifications](Notifications)); easiest in **Settings → Notifications** |
| `prowlarr` | | Removed in 1.7.0 (see [Why Prowlarr search was removed](Wanted-List#why-prowlarr-search-was-removed-170)); a config that still has it is refused |

## authors

Rules for books with more than one author. Used by metadata cleanup (the author list in ABS, for the books you point at), folder correction (the author folder), and intake / bulk import (where new books go). Without this section the first-listed author wins. See [Metadata](Metadata), "Co-authors".

| Key | Default | |
|---|---|---|
| `drop_roles` | `[]` | Roles to take out of the author list, e.g. `[translator, illustrator, foreword, introduction, afterword, producer, adaptation]`. Matches names like `Ingrid Wolf - translator`; `editor/translator` counts when any part is listed. A book never ends up with no author |
| `main_author` | `first` | `first`: as listed. `library`: the co-author with a folder of their own in the library leads, then the one with the most books |
| `never_main` | `[]` | Names that never lead when someone else is listed (adapters and the like) |
| `primary` | `{}` | `Minor: Main` pairs: when both are listed, `Main` leads |
| `teams` | `[]` | Lists of names that share one folder when a book's authors are exactly that team |
| `team_join` | `" & "` | How a team folder's names are joined |
| `anthology` | none | `{ min_authors: 5, folder: Anthologies }`: books with at least that many authors go in that folder (`true` uses these defaults) |
| `unclear` | `review` | With `main_author: library`, when no co-author stands out: `review` (wait in the review folder) or `first` |
| `keep_current` | `true` | A book already in one of its authors' folders (or a folder named for all of them) keeps that author as the lead and stays there. Series/franchise folders aren't author folders. `never_main` and `primary` still win (1.9.2) |
| `franchises` | `{}` | `Folder: [words]` (1.15.0), e.g. `Star Wars Saga: [Star Wars]`: a franchise's own folder, whoever wrote the book. Books already in it stay put and keep their authors; a new book whose series or title contains one of the words (whole words), or one of whose authors is one, is filed there. Checked before every other author rule |

## metadata

| Key | Default | |
|---|---|---|
| `scope` | `selected` | `selected`: only the books you point it at (Dashboard **Fix metadata**, `--book PATH`, `books` in `POST /api/run`); those are matched even if nothing is missing. `library`: every book missing a `when_missing` field, on command (Metadata job, `--only metadata`) or in the main run with `settings.step_schedules.metadata: run` |

### match

| Key | Default | |
|---|---|---|
| `providers` | `[audible]` | Tried in order: `audible audible.uk audible.ca audible.au google openlibrary itunes fantlab custom-<id>` |
| `when_missing` | `[asin]` | Only books missing any of: `asin isbn description narrator author genres series year publisher cover` |
| `override_details` | `false` | `true` replaces existing fields; `false` only fills blanks |
| `override_cover` | `false` | Also replace existing covers |
| `square_covers` | `pad` | A new cover from a match that isn't square: `pad` (whole cover on a blurred square), `crop` (centre square) or `false` |
| `retry_unmatched_days` | `30` | Try unmatched books again after this long |
| `rematch` | `false` | Match books again even when they were matched before |
| `max_per_run` | `100` | |
| `filter` | none | Only these books (see [Filters](#filters)) |

### enrich

Fills in what Audible doesn't have, after matching and on the same books; only empty fields. See [Metadata](Metadata).

| Key | Default | |
|---|---|---|
| `sources` | `[hardcover]` | Tried in order: `hardcover` (needs `hardcover_token`), `openlibrary` (needs `contact_email`; only for books you point at) |
| `fields` | `[isbn, original_year, series]` | What to fill in |
| `hardcover_token` | none | Your own Hardcover API token, scope `read:catalog` only |
| `contact_email` | none | Sent to Open Library in the User-Agent, as its guidelines ask |
| `original_year` | `tag` | `tag`: add `original_year_tag`; `year`: replace the year when the book is older than the audiobook |
| `original_year_tag` | `First published {year}` | Must contain `{year}` |
| `max_per_run` | `100` | |
| `retry_days` | `30` | With `scope: library`: don't look a book up again for this long |
| `filter`, `enabled` | | As elsewhere |

### cleanup

Runs on every book on every run, and only changes something when a rule applies.

| Key | Example | What it does |
|---|---|---|
| `split_genres` | `true` | `Action & Adventure` becomes `Action`, `Adventure` |
| `genre_map` | `{ Science Fiction: Sci-Fi, Science Fiction & Fantasy: [Sci-Fi, Fantasy] }` | Rename genres; a list makes one genre into several |
| `drop_genres` | `[Audiobook, Unabridged, General]` | Remove these genres |
| `genre_case` | `title` | `title` capitalises all-lowercase genres; `none` (default) leaves them |
| `max_genres` | `5` | Keep the first this many |
| `tag_map` / `drop_tags` / `add_tags` | `{ scifi: Sci-Fi }` / `[to-read]` / `[shelfkeeper]` | The same for ABS tags, and tags added to every book |
| `author_map` / `narrator_map` | `{ Stephen E. King: Stephen King }` | Fix spellings |
| `normalize_initials` | `true` | `J R R Tolkien` becomes `J.R.R. Tolkien` |
| `series_map` | `{ The Stormlight Archive: Stormlight Archive }` | Rename series |
| `publisher_map` | `{ Audible Studios: Audible Original }` | Rename publishers |
| `language_map` | `{ en: English, eng: English }` | Language codes to names |
| `strip_title_patterns` | `['\s*\((Unabridged\|Abridged)\)$']` | Regular expressions removed from titles |
| `filter` | | Only these books |

Maps match case-insensitively. All changes go through the ABS API.

## folders

| Key | Default | |
|---|---|---|
| `template` | `{author}/{series}/{series_sequence_padded} - {title}` | Books with a series number |
| `template_no_sequence` | `{author}/{series}/{title}` | In a series, no number |
| `template_no_series` | `{author}/{title}` | Not in a series |
| `max_moves_per_run` | `50` | |
| `verify_minutes` | `30` | After moving: wait for ABS's scan to finish, check every moved book, and clear old entries ABS left as missing (1.9.3; replaces `scan_wait_seconds`) |
| `path_map` | none | `ABS path: container path`, when they differ |
| `filter` | none | Only these books |
| `scope` | `selected` | `selected`: only the folders you point it at (Dashboard **Fix folders**, `--folder PATH`, `folders` in `POST /api/run`). `library`: every book, on command (Folders job, `--only folders`) or on a schedule with `settings.step_schedules.folders` |
| `review_folder` | `_unorganized` | Books that need you (no author, unclear co-author lead, target folder taken) wait here and are listed under **Needs review** |

Templates use the [template variables](#template-variables) plus `{series_sequence_padded}` (`1` becomes `01`).

## intake

| Key | Default | |
|---|---|---|
| `client` | | `type` (`qbittorrent transmission deluge rtorrent sabnzbd nzbget folder`), `url`, `api_key` or `username` + `password`, `verify_ssl`; `folder` takes `path`. See [Intake](Intake#the-download-client) |
| `category` | `audiobooks` | The category (Transmission, Deluge, rTorrent: label) to watch |
| `path_map` | none | `client's path: container path` |
| `library_path` | the library's first folder | Where books go, inside the container |
| `interval_minutes` | `10` | How often to check between runs |
| `settle_minutes` | `5` | Files must be unchanged this long |
| `mode` | `hardlink` | `hardlink` (keeps seeding, no extra space; copies across file systems or separate mounts), `copy` or `move`. Default was `copy` before 1.8.0 |
| `convert` | on | One `.m4b` with chapters from anything that isn't one already: `false` to turn off, or `chapters` (`files` / `audible`), `regions` (default `[us, ca, uk, au]`), `tolerance_seconds` (30), `bitrate` (`128k`), `timeout_minutes` (240). See [Intake](Intake#one-m4b-with-chapters) |
| `after_import` | none | `category` (qBittorrent, Transmission labels...: move the download there once the book is in the library), `tags`, `tracker_tags: { tracker.domain: TAG }`. Tags already on the download are kept; shelfkeeper only adds |
| `unknown_author_folder` | `_unorganized` | Where books with no author found go |
| `multi_author` | `auto` | `auto` (the library's habit), `combined` (`A, B`) or `first` |
| `initials` | `auto` | `auto`, `compact` (`J.R.R.`), `spaced` (`J. R. R.`) or `keep` |
| `nest_series` | `true` | Use an existing `<Author>/<Series>` folder |
| `folder_name` | `title` | Name of the new book folder: `title` (Audible's title, else the album tag, else the cleaned download name) or `download` (the download's own name). The download itself is never renamed (1.9.6) |
| `audible_region` | `us` | `us uk ca au de fr it es jp in`, or `null` to turn Audible off |
| `mam` | | Removed in 1.6.0 (MyAnonamouse's rule 1.7 doesn't allow tools written with AI help); a config that still has it is refused |
| `replace` | `: → ꞉`, `? * < > \| → _`, `" → '`, `\ / → -` | Characters not allowed in folder names |
| `max_per_run` | `20` | |
| `discord_webhook` | none | Older way to get import messages; use `settings.notifications` |

[Bulk import](Bulk-Import) uses the same settings for author matching and folder names.

## files

| Key | Default | |
|---|---|---|
| `merge_m4b.min_files` | `2` | Books with at least this many audio files |
| `merge_m4b.codec` / `bitrate` / `channels` | `aac` / `128k` / `2` | Passed to ABS |
| `merge_m4b.max_per_run` | `1` | Each merge re-encodes the book |
| `merge_m4b.timeout_minutes` | `180` | |
| `merge_m4b.retry_failed_days` | `7` | |
| `embed_metadata.backup` | `true` | ABS keeps the originals in its cache |
| `embed_metadata.chapters` | `false` | Also write ABS's chapters into the files |
| `embed_metadata.embed_existing` | `false` | Also do every book on the first run |
| `embed_metadata.skip_hardlinked` | `true` | Skip books whose files are still hardlinked to a download (ABS writes tags into the file itself, which would change the seeding download); they're embedded once the download is gone |
| `embed_metadata.max_per_run` | `50` | |

Both take `filter` and `enabled`, and `merge_m4b: true` / `embed_metadata: true` use the defaults.

## missing

| Key | Default | |
|---|---|---|
| `audible_region` | `us` | The Audible store to ask |
| `refresh_days` | `7` | Check each series again after this long |
| `max_lookups_per_run` | `50` | |
| `include_unreleased` | `true` | Also list books not out yet |
| `language` | off | Only books in this language (Audible's name, e.g. `english`) |
| `ignore_series` | none | Series to leave out |
| `filter` | none | Only series of these books |

`missing: true` uses the defaults.

## search

The search step keeps the wanted list up to date; it doesn't search indexers or download anything (see [The wanted list](Wanted-List)).

| Key | Default | |
|---|---|---|
| `want_missing` | `false` | Every missing book goes on the wanted list |

The Prowlarr settings `prefer_formats`, `prefer_protocol`, `min_seeders`, `reject_words`, `min_size_mb`, `auto_grab`, `min_score`, `max_searches_per_run`, `max_grabs_per_run` and `grab_timeout_days` were removed in 1.7.0; a config that still has them is refused with a message explaining why.

## watch

| Key | Default | |
|---|---|---|
| `series` | none | Series names from the library, Audible series links, or ASINs |
| `authors` | none | Author names |
| `min_release_year` | none | Also want authors' books from this year on, from the first check |
| `language` | off | Only books in this language |
| `include_unreleased` | `true` | Also books not out yet |
| `audible_region` | the region of `missing:`, or `us` | |
| `refresh_days` | `3` | |

## collections

```yaml
collections:
  Recently Added:                       # the collection's name in ABS
    filter: { added_within_days: 30 }
    sort: added.desc
    limit: 50
    description: "The {count} newest books on the shelf"
    minimum_items: 1
    sync_mode: sync                     # sync: exactly the filter's books; append: only add
```

## dynamic_collections

```yaml
dynamic_collections:
  - type: series                        # author narrator series genre tag publisher language decade year
    name: "{value}"                     # {value} is the series, author... ; {count} the number of books
    min_items: 3
    exclude: [Various Authors]          # values to skip
    # include: [Fantasy, Horror]        # only these values
    # filter, sort, limit, description, sync_mode as for collections
```

## overlays

```yaml
overlays:
  - name: series-number
    filter: { has_series: true }
    text: "#{series_sequence}"          # a template; or image: overlays/badge.png (relative to /config)
    position: top-right                 # top-left top top-right left center right bottom-left bottom bottom-right
    font_size: 0.08                     # fraction of the cover's width
    color: "#FFFFFF"                    # default; background default #000000B3
    background: "#000000B3"             # #RRGGBBAA
    # padding, margin, radius, banner: true (full width), image_width (fraction), font: /config/fonts/x.ttf
```

## Filters

All keys in one filter must match. Use `any`, `all` and `not` for logic.

| Kind | Keys | Example |
|---|---|---|
| Text, exact (case-insensitive) | `author narrator series genre tag title subtitle publisher language asin isbn decade` | `genre: [Horror, Thriller]` |
| Text, part | `<field>_contains` | `series_contains: Stormlight` |
| Text, regular expression | `<field>_regex` | `title_regex: '^The '` |
| Numbers | `year_min year_max duration_min duration_max` (hours) `added_within_days added_before_days published_within_years` | `duration_max: 5` |
| True/false | `explicit abridged has_series has_cover` | `has_series: false` |
| Logic | `any: [filters]`, `all: [filters]`, `not: {filter}` | `not: { author: Stephen King }` |

```yaml
filter:
  genre: Horror
  any:
    - { year_max: 1990 }
    - { series_contains: Dark Tower }
  not: { abridged: true }
```

## Sort

`title author narrator published added duration series`, each followed by `.asc` or `.desc`, e.g. `sort: published.asc`.

## Template variables

`{title} {subtitle} {author} {authors} {narrator} {narrators} {series} {series_sequence} {year} {decade} {publisher} {language} {genre} {duration} {duration_hours} {asin}`. Collections also have `{value}` (dynamic collections) and `{count}`; folder templates also have `{series_sequence_padded}`.
