<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# API for scripts

Everything the web UI does goes through a small JSON API under `/api/`, so scripts, cron jobs, dashboards and home automation can use it too.

1. Open **Settings → Connections**, pick the app (**Homepage**, **Home Assistant**, **Uptime Kuma**, **Calendar app**, or **Script or other app**), give it a name and click **Add connection**. **Read-only** is ticked for dashboards and monitors; untick it for a script that starts runs. Copy the key: it's shown once. Only a hash of it is kept (`config/state/tokens.json`).
   - For Homepage, Home Assistant and Uptime Kuma, the page then shows a ready-to-paste example with your address and the key: a Homepage `customapi` widget, a Home Assistant `rest` sensor, or an Uptime Kuma JSON-query monitor that goes down when shelfkeeper reports a problem.
   - **Calendar app** (1.18.0): the page shows a subscription address for the release calendar, with the key in it ([Release calendar (1.18.0)](Wanted-List#release-calendar-1180)).
   - Homepage, Home Assistant and Uptime Kuma read `GET /api/summary`: `status` (ok, running or problem), `problems` and `problem_list`, `abs`, `mode` (dry run or live), `version`, `running`, and the counts `downloads_to_review`, `match_suggestions`, `unmatched`, `review_folder`, `wanted`, `not_out_yet`, `series_with_missing_books`.
2. Send it as a bearer token:
   ```bash
   curl -H "Authorization: Bearer sk_..." http://shelfkeeper:8585/api/status
   curl -X POST -H "Authorization: Bearer sk_..." -H "Content-Type: application/json" \
        -d '{"only": ["missing"], "dry_run": false}' http://shelfkeeper:8585/api/run
   ```

A key works only on `/api/` and can't add or remove connections. A **Calendar app** key is always read-only and works only for the release calendar (`/api/wanted/calendar.ics`), the one address where a key may also go in the address as `?key=`, because calendar apps can't send headers. A read-only key can only `GET`. Runs started with a key show up as `api (<name>): ...`. **Remove** a connection under Settings → Connections and its key stops working at once. With the login off (Authentication: None) the API is open to anyone who can reach port 8585, token or not.

| Endpoint | What it does |
|---|---|
| `GET /api/summary` | Status, problems and counts as flat values, for dashboards and monitors (see above). |
| `GET /api/status` | Version, current and last run, next scheduled run, config state. |
| `POST /api/run` | Start a run. Body: `only` (list of steps), `library`, `dry_run`, `folders` (folders to fix: implies `only: ["folders"]`), `books` (book folders whose metadata to update: implies `only: ["metadata"]`); or `action`: `undo_moves` / `reset_covers`. 409 while a run is going. |
| `GET /api/jobs` | Scheduled jobs with next and last run. |
| `GET /api/folders/no-author` | Book folders straight in the library folder, with no author folder above them (`?library=` for one library). |
| `GET /api/authors/changes` | Books whose author list or author folder the `authors` rules would change, with the new list and folder (`?library=`). |
| `POST /api/folders/review/dismiss` | Take a book off the review list (`{"id": "..."}`); it stays where it is. |
| `POST /api/metadata/suggestions/apply` | Match books to their suggested Audible edition (details replaced): `{"ids": ["<item id>", ...]}` or `{"ids": "all"}`, optional `"dry_run"`. Runs in the background like a run. The suggestions are in `GET /api/state` (`match_suggestions`). |
| `POST /api/metadata/suggestions/dismiss` | Keep the current match and stop suggesting: `{"ids": [...]}` or `"all"`. |
| `GET /api/metadata/needs-match` | Books missing what `metadata.match.when_missing` lists (an ASIN by default), and books whose Audible length is more than `length_check.tolerance_minutes` from their files (`why`), with their folder paths (`?library=` for one library). |
| `POST /api/jobs/<id>/run`, `/pause`, `/resume` | Run a job now, or pause or resume its schedule. Ids: `run`, a step name, `intake`. |
| `GET /api/state` | History: imports, folder moves, unmatched books, collections, missing books. |
| `GET /api/overview` | The Overview page: per function `status` (`ok`, `bad`, `off`, `run`), a one-line summary, counts of what's waiting, and its errors from the last 24 hours; also Audiobookshelf and config status. |
| `POST /api/overview/clear` | `{"id": "<function>"}`: mark its errors as seen (green until the next error). |
| `GET /api/logs?after=<seq>` | Recent log lines after a sequence number. |
| `GET /api/logs/search?q=&level=&limit=` | Search the log files. `level`: `WARNING` or `ERROR`. |
| `GET /api/config`, `PUT /api/config`, `POST /api/config/validate` | Read, save (checked first) or check `config.yml` as `{"text": "..."}`. |
| `POST /api/intake/resolve` | Settle a download that needs review: `{"hash": ..., "action": "keep" / "retry" / "ignore"}`. |
| `GET /api/import`, `POST /api/import/scan`, `POST /api/import/run` | Bulk import: the last scan, scan `{"library", "path"}`, import `{"ids", "mode", "dry_run", "convert"}` (`convert`: true = one m4b, as the **Convert to one m4b** box). |
| `POST /api/notify/test` | Send a test message to every enabled agent; with `{"target": {...}}`, to that one agent only (unsaved, as the Settings page's **Test**). |
| `GET /api/settings` | The Settings page's data: general settings and notification agents as written in config.yml (`${VAR}` shown as written), the agents' fields, the notification types. |
| `PUT /api/settings/general` | Save `dry_run`, `schedule` (list or comma-separated), `run_on_start`, `request_timeout`, `scan_watch` into config.yml. |
| `PUT /api/settings/notifications` | Save one agent: `{"type": "telegram", "target": {...}}` replaces the first agent of that type (or adds it); `{"type": ..., "remove": true}` removes it. |
| `GET /api/folders/conflicts/compare?id=` | Compare the two copies of a book whose folder was taken (length, bitrate, codec, files, size) with a suggestion. |
| `POST /api/folders/conflicts/resolve` | `{"id": ..., "keep": "new" / "old"}`: keep the review copy (replacing the library copy) or the library copy. |
| `GET /api/wanted` | The wanted list. |
| `GET /api/wanted/search?library=&by=&q=` | Search Audible's catalog for the wanted list: `by` is `title`, `author` or `series`. Each result has `asin`, `title`, `authors`, `narrators`, `series`, `sequence`, `series_asin`, `series_list` (every series the book is in: `title`, `asin`, `sequence`), `release_date`, `runtime` (minutes), `url`, `in_library`, `on_list`, `upcoming`. `by=series&series=<series ASIN>&q=<name>` lists that one series (**Want series**). |
| `GET /api/suggestions` | The Suggestions page: `libraries` (per library `built`, `genres`, `authors_top`, `seeds`, `because`, `authors`, `dismissed`) and `series` (missing books not on the wanted list). |
| `GET /api/collections/abs` | Every collection in ABS for your libraries: `library`, `name`, `books`, `description`, `made_by`, `rule`, `updated`. |
| `GET /api/lists?library=` | Your collections: hand-picked `lists` (items, pending, imported, in_abs, unsynced) and web-UI `rules`. |
| `GET /api/lists/books?library=&q=` | Search the library for books to add. |
| `POST /api/lists/save` | `{"library", "kind": "list"\|"rule", "name", "old_name", "description", "books" or "spec"}`: create, rename or change. |
| `POST /api/lists/add` | `{"library", "name", "books": [{"item_id"} or {"asin", "title", "authors"}], "source"}`: books not in the library wait. |
| `POST /api/lists/edit` | `{"library", "name", "remove": [ids], "remove_pending": [i], "move": {"id", "by"}}`. |
| `POST /api/lists/delete` | `{"library", "name", "kind", "mode": "delete"\|"forget"}`. |
| `POST /api/lists/import` | Import your ABS collections now; `{"again": [names]}` imports forgotten ones again. |
| `POST /api/collections/preview` | `{"library", "name", "spec"}`: the books a rule would hold. |
| `POST /api/collections/universe`, `/remove` | `{"library", "name", "series": [...], "asin"}`: keep a universe collection; `remove` `{"library", "name"}`. |
| `POST /api/follow`, `/api/follow/remove` | `{"library", "asin", "title"}`: follow an Audible series (its future releases go on the wanted list); `remove` `{"library", "asin"}`. `GET /api/wanted` also returns `follow` and the config's `watched` series. |
| `GET /api/backups`, `POST /api/backups` | The backups, the schedule and `config.yml.bak`; `POST` makes one now. Password only (API keys get 403), like every `/api/backups` address. |
| `PUT /api/backups/settings` | `{"schedule": "off\|daily\|weekly\|monthly", "time": "03:00", "weekday": 0, "day": 1, "keep": 14}` |
| `GET /api/backups/download?name=` | A backup, `config.yml.bak` or `config.yml`, as a file. |
| `POST /api/backups/restore`, `/delete` | `{"name"}` (a backup or `config.yml.bak`) or `{"text"}` (a file's contents): replaces `config.yml` after checking it; `delete` `{"name"}`. |
| `GET /api/changelog` | `CHANGELOG.md` as `sections` (`version`, `date`, `body`), newest first, and the running `version`. |
| `GET /api/logging`, `POST /api/logging` | Verbose logging: `{"verbose": true}` turns it on for 24 hours, `false` off. |
| `POST /api/suggestions/refresh` | Rebuild one library's suggestions now: `{"library"}` (about half a minute). |
| `POST /api/suggestions/dismiss`, `/undismiss` | `{"library", "asin"}` (or `"asins": [...]`): never suggest it again; `undismiss` `{"library"}` brings every dismissed one back. |
| `GET /api/wanted/calendar.ics` | The release calendar as an iCalendar feed: one all-day event per wanted book with a release date (not out yet, out, in the library; skipped ones left out). With a Calendar app key: `?key=sk_...`. |
| `GET /api/intake/pending` | Downloads in the intake category not in the library yet: `downloads` (`name`, `library`, `client`, `size`, `progress` 0–1, `speed`, `eta`, `status`: downloading, stalled, error, waiting or ready, `detail`), `errors` (a client that didn't answer), `every` (minutes between download checks). |
| `POST /api/wanted` | Add a book: `{"library", "book": {"title", "authors", "asin", "series", "sequence", "release_date"}}`, or several: `{"library", "books": [...]}` (answers `added`). Optional `source` (default "added by hand"). |
| `POST /api/wanted/skip`, `/unskip`, `/remove` | Change one entry: `{"library", "key"}` (`key` from `GET /api/wanted`). |
| `GET /api/stats` | The Statistics page (1.29.0): `data` (`libraries`, `listening`, `ebooks`, `disks`, `shelfkeeper`, `errors`, `at`), `building` while it's being read (call again in a few seconds), `error`. `?refresh=1` reads everything again. |
| `GET /api/ebooks` | The Ebooks page: `configured`, `library`, `checks` (the last library check: `books`, `authors`, `formats`, `counts` and up to 500 rows per list: `dead`, `missing_files`, `unlisted`, `duplicates`, `no_author`, `junk_titles`) and `downloads` (ebook intake). |
| `GET /api/ebooks/pending` | Downloads in the ebook category not handed to CWA yet. |
| `GET /api/artwork` | The artwork part of the Covers page: `sources` (`name`, `path`, `visible`, `images`), the last scan (`at`, `images`, `matches`: `src`, `rel`, `target`, `kind`, `library`, `id`, `title`, `authors`, `how`, `status` new/applied/dismissed; `unmatched` images) and `applied`. |
| `POST /api/artwork/scan` | Scan the sources and match them to your books (a background job). |
| `POST /api/artwork/apply` | Set covers: `{"pairs": [{"src", "rel", "target"}], "dry_run"}` (`target` from a match, or `GET /api/artwork/books`). |
| `POST /api/artwork/remove` | `{"targets": [...]}`: put back the covers from before. |
| `POST /api/artwork/dismiss` | `{"pairs": [...], "undo": false}`. |
| `GET /api/artwork/books?q=`, `GET /api/artwork/images?q=` | Search the books and the source images of the last scan. |
| `GET /api/artwork/image?src=&rel=&w=` | A source image (a thumbnail `w` pixels wide; `full=1` for the file). `GET /api/artwork/cover/audio/<item id>`, `/cover/ebook/<book id>`: the cover now. |
| `PUT /api/artwork/sources` | `{"sources": [{"name", "path", "rename"}]}`: set `settings.artwork_sources` (`rename`: rename images to their book when applied, 1.31.0). |
| `POST /api/ebooks/resolve` | An ebook download waiting for review: `{"hash", "action"}` with `keep`, `retry` or `ignore`. |
