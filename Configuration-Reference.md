# Configuration reference

Everything lives in `config/config.yml`. On first start shelfkeeper writes an example there, with every section explained in comments and `dry_run: true`. Edit it on the **Config** tab: **Validate** checks it without saving and names the setting that has a problem; **Save** keeps the previous version as `config.yml.bak`. An unknown key is an error, so a typo is caught instead of ignored.

This page lists every option. The feature pages explain how each one behaves.

```yaml
abs:          # how to reach Audiobookshelf
settings:     # schedule, dry run, notifications, Prowlarr: for the whole install
libraries:    # one block per ABS library, by its exact name
  Audiobooks:
    intake:               # Intake
    metadata:             # Metadata
    folders:              # Folder correction
    files:                # Audio files
    collections:          # Collections
    dynamic_collections:  # Collections
    overlays:             # Covers and overlays
    missing:              # Missing books
    search:               # Prowlarr and the wanted list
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
| `notifications` | none | A list of targets (see [Notifications](Notifications)) |
| `prowlarr` | none | `url`, `api_key`, and optionally `indexers`, `categories` (default `[3030]`), `timeout` (90), `verify_ssl` (see [Prowlarr and the wanted list](Prowlarr-and-Wanted-List)) |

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
| `retry_unmatched_days` | `30` | Try unmatched books again after this long |
| `rematch` | `false` | Match books again even when they were matched before |
| `max_per_run` | `100` | |
| `filter` | none | Only these books (see [Filters](#filters)) |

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
| `scan_wait_seconds` | `60` | Wait for ABS's scan after moving |
| `path_map` | none | `ABS path: container path`, when they differ |
| `filter` | none | Only these books |
| `scope` | `selected` | `selected`: only the folders you point it at (Dashboard **Fix folders**, `--folder PATH`, `folders` in `POST /api/run`). `library`: every book, on command (Folders job, `--only folders`) or on a schedule with `settings.step_schedules.folders` |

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
| `mode` | `copy` | `copy`, `hardlink` (copies across file systems) or `move` |
| `after_import` | none | `category`, `tags`, `tracker_tags: { tracker.domain: TAG }` |
| `unknown_author_folder` | `_unorganized` | Where books with no author found go |
| `multi_author` | `auto` | `auto` (the library's habit), `combined` (`A, B`) or `first` |
| `initials` | `auto` | `auto`, `compact` (`J.R.R.`), `spaced` (`J. R. R.`) or `keep` |
| `nest_series` | `true` | Use an existing `<Author>/<Series>` folder |
| `audible_region` | `us` | `us uk ca au de fr it es jp in`, or `null` to turn Audible off |
| `mam` | none | `{ mam_id: ${MAM_ID} }`: read the exact torrent's authors from MyAnonamouse |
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

| Key | Default | |
|---|---|---|
| `prefer_formats` | `[m4b, mp3]` | Points for these, the first most |
| `prefer_protocol` | `torrent` | `torrent` or `usenet` |
| `min_seeders` | `1` | |
| `reject_words` | `[abridged, epub, mobi, azw3, pdf]` | Results with these words are ruled out |
| `min_size_mb` | `15` | Smaller is an ebook or a sample |
| `want_missing` | `false` | Every missing book goes on the wanted list |
| `auto_grab` | `false` | Grab the best release scoring `min_score` or more |
| `min_score` | `70` | |
| `max_searches_per_run` | `10` | |
| `max_grabs_per_run` | `5` | |
| `grab_timeout_days` | `3` | A grab not imported by then is blocked and searched again |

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
