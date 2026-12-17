# Configuration reference

Everything lives in `config/config.yml`. On first start shelfkeeper writes an example there, with every section explained in comments and `dry_run: true`. Edit it under **Settings → Config file**: **Validate** checks it without saving and names the setting that has a problem; **Save** keeps the previous version as `config.yml.bak`. An unknown key is an error, so a typo is caught instead of ignored.

This page lists every option. The feature pages explain how each one behaves.

```yaml
abs:          # how to reach Audiobookshelf
settings:     # schedule, dry run, notifications, artwork sources: for the whole install
libraries:    # one block per ABS library, by its exact name
  Audiobooks:
    intake:               # Intake
    metadata:             # Metadata
    folders:              # Folder correction
    files:                # Audio files
    collections:          # Collections
    dynamic_collections:  # Collections
    overlays:             # Covers and overlays
    missing:              # Suggestions and missing books
    search:               # The wanted list
    watch:                # Watching series and authors
ebooks:       # Ebooks: a Calibre library run by Calibre-Web Automated (optional)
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
| `step_schedules` | none | Steps that run on their own times instead of in the main run, e.g. `{ missing: "05:30", covers: ["01:00", "13:00"] }`. Steps: `metadata folders files collections covers missing search ebooks` (intake has `interval_minutes`); `manual` = on command only |
| `run_on_start` | `true` | Also run when the container starts |
| `dry_run` | `true` in the example | Log what would change, change nothing |
| `delete_removed_collections` | `true` | Delete collections shelfkeeper created that you remove from the config |
| `delete_below_minimum` | `true` | Delete its collections that drop under `minimum_items` |
| `asset_directory` | `/config/assets` | Custom covers (see [Covers, artwork and overlays](Covers-and-Overlays)) |
| `artwork_sources` | none | Folders of cover images to choose from on the Covers & artwork page: `[{ name: NAS posters, path: /artwork }]`, each mounted in the container (see [Covers, artwork and overlays](Covers-and-Overlays#111-artwork-sources-1230)) |
| `request_timeout` | `60` | Seconds to wait for ABS |
| `notifications` | none | A list of targets (see [Notifications](Notifications)) |

## metadata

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
| `mode` | `hardlink` | `hardlink` (copies across file systems), `copy` or `move` |
| `after_import` | none | `category`, `tags`, `tracker_tags: { tracker.domain: TAG }` |
| `unknown_author_folder` | `_unorganized` | Where books with no author found go |
| `multi_author` | `auto` | `auto` (the library's habit), `combined` (`A, B`) or `first` |
| `initials` | `auto` | `auto`, `compact` (`J.R.R.`), `spaced` (`J. R. R.`) or `keep` |
| `nest_series` | `true` | Use an existing `<Author>/<Series>` folder |
| `audible_region` | `us` | `us uk ca au de fr it es jp in`, or `null` to turn Audible off |
| `convert` | none | Turn downloads that aren't one m4b into one m4b with chapters, e.g. `{ chapters: files }` (see [Intake](Intake)) |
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
| `want_missing` | `false` | Every missing book goes on the wanted list |

Nothing is searched for or downloaded: Prowlarr search and grabs were removed in 1.7.0, and their old settings are reported as errors so you can delete them.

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

## ebooks

A top-level section, beside `libraries:` (see [Ebooks](Ebooks)).

| Key | Default | |
|---|---|---|
| `library` | | The Calibre library folder (with `metadata.db`), mounted read-only |
| `ingest_folder` | | CWA's ingest folder (needed for `intake`) |
| `cwa_url` | none | CWA's address: book links on the Ebooks page, and ebook covers |
| `cwa_username`, `cwa_password` | none | A CWA user with Edit permission, to change ebook covers from the Covers & artwork page |
| `cwa_verify_ssl` | `true` | `false` only for a self-signed certificate |
| `checks` | `true` | The library checks; or `{ ignore_folders: [...] }` |
| `intake.client` | | As for audiobook intake |
| `intake.category` | `ebooks` | The download client's category for ebooks |
| `intake.path_map` | none | `client's path: container path` |
| `intake.mode` | `hardlink` | `hardlink` (copies across file systems) or `copy` |
| `intake.formats` | `[epub, kepub, azw3, mobi, azw, pdf, fb2, cbz, cbr, docx, rtf, txt]` | Taken in this order of preference, one file per book |
| `intake.add_formats` | `true` | A book you have gets a format it lacks |
| `intake.settle_minutes`, `interval_minutes`, `max_per_run` | `5`, `10`, `20` | |
| `intake.after_import` | none | `category`, `tags`, `tracker_tags` |

## Filters

All keys in one filter must match. Use `any`, `all` and `not` for logic.

| Kind | Keys | Example |
|---|---|---|
| Text, exact (case-insensitive) | `author narrator series genre tag title subtitle publisher language asin isbn decade` | `genre: [Horror, Thriller]` |
| Text, part | `<field>_contains` | `series_contains: Stormlight` |
| Text, regular expression | `<field>_regex` | `title_regex: '^The '` |
| Numbers | `year_min year_max duration_min duration_max` (hours) `added_within_days added_before_days published_within_years` | `duration_max: 5` |
| Number in series (1.26.0) | `series_number series_number_min series_number_max`: the book's number in any of its series; a book without one never matches | `series_number: 1` |
| Date (1.26.0) | `added_after`: added to the library on or after that day | `added_after: 2026-12-17` |
| True/false | `explicit abridged has_series has_cover`, `finished` (1.26.0: listened to the end by the Audiobookshelf user of shelfkeeper's API token) | `has_series: false` |
| Logic | `any: [filters]`, `all: [filters]`, `not: {filter}` | `not: { author: Stephen King }` |

First books of series plus books outside any series, added from a date on (the web UI's rule groups write the same thing):

```yaml
filter:
  all:
    - { added_after: 2026-12-17 }
    - any: [ { has_series: false }, { series_number: 1 } ]
```

`sync_mode: append` (1.26.0) keeps books that stop matching, and a book the rule added that you remove in Audiobookshelf stays out.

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
