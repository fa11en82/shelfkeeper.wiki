<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# API for scripts

Everything the web UI does goes through a small JSON API under `/api/`, so scripts, cron jobs and home automation can use it too.

1. On the **Settings** tab, under **API tokens**, give the token a name and click **Create token**. Tick **Read-only** for anything that only needs to look. Copy the token: it's shown once. Only a hash of it is kept (`config/state/tokens.json`).
2. Send it as a bearer token:
   ```bash
   curl -H "Authorization: Bearer sk_..." http://shelfkeeper:8585/api/status
   curl -X POST -H "Authorization: Bearer sk_..." -H "Content-Type: application/json" \
        -d '{"only": ["missing"], "dry_run": false}' http://shelfkeeper:8585/api/run
   ```

A token works only on `/api/` and can't create or revoke tokens. A read-only token can only `GET`. Runs started with a token show up as `api (<name>): ...`. Revoke a token on the Settings tab and it stops working at once. Without `WEBUI_PASSWORD` the API is open to anyone who can reach port 8585, token or not.

| Endpoint | What it does |
|---|---|
| `GET /api/status` | Version, current and last run, next scheduled run, config state. |
| `POST /api/run` | Start a run. Body: `only` (list of steps), `library`, `dry_run`, `folders` (folders to fix: implies `only: ["folders"]`), `books` (book folders whose metadata to update: implies `only: ["metadata"]`); or `action`: `undo_moves` / `reset_covers`. 409 while a run is going. |
| `GET /api/jobs` | Scheduled jobs with next and last run. |
| `GET /api/folders/no-author` | Book folders straight in the library folder, with no author folder above them (`?library=` for one library). |
| `GET /api/authors/changes` | Books whose author list or author folder the `authors` rules would change, with the new list and folder (`?library=`). |
| `POST /api/folders/review/dismiss` | Take a book off the review list (`{"id": "..."}`); it stays where it is. |
| `GET /api/metadata/needs-match` | Books missing what `metadata.match.when_missing` lists (an ASIN by default), with their folder paths (`?library=` for one library). |
| `POST /api/jobs/<id>/run`, `/pause`, `/resume` | Run a job now, or pause or resume its schedule. Ids: `run`, a step name, `intake`. |
| `GET /api/state` | History: imports, folder moves, unmatched books, collections, missing books. |
| `GET /api/logs?after=<seq>` | Recent log lines after a sequence number. |
| `GET /api/logs/search?q=&level=&limit=` | Search the log files. `level`: `WARNING` or `ERROR`. |
| `GET /api/config`, `PUT /api/config`, `POST /api/config/validate` | Read, save (checked first) or check `config.yml` as `{"text": "..."}`. |
| `POST /api/intake/resolve` | Settle a download that needs review: `{"hash": ..., "action": "keep" / "retry" / "ignore"}`. |
| `GET /api/import`, `POST /api/import/scan`, `POST /api/import/run` | Bulk import: the last scan, scan `{"library", "path"}`, import `{"ids", "mode", "dry_run", "convert"}` (`convert`: true = one m4b, as the **Convert to one m4b** box). |
| `POST /api/notify/test` | Send a test message to every enabled agent; with `{"target": {...}}`, to that one agent only (unsaved, as the Settings page's **Test**). |
| `GET /api/settings` | The Settings page's data: general settings and notification agents as written in config.yml (`${VAR}` shown as written), the agents' fields, the notification types. |
| `PUT /api/settings/general` | Save `dry_run`, `schedule` (list or comma-separated), `run_on_start`, `request_timeout` into config.yml. |
| `PUT /api/settings/notifications` | Save one agent: `{"type": "telegram", "target": {...}}` replaces the first agent of that type (or adds it); `{"type": ..., "remove": true}` removes it. |
| `GET /api/folders/conflicts/compare?id=` | Compare the two copies of a book whose folder was taken (length, bitrate, codec, files, size) with a suggestion. |
| `POST /api/folders/conflicts/resolve` | `{"id": ..., "keep": "new" / "old"}`: keep the review copy (replacing the library copy) or the library copy. |
| `GET /api/wanted` | The wanted list. |
| `POST /api/wanted` | Add a book: `{"library", "book": {"title", "authors", "asin", "series", "sequence", "release_date"}}`. |
| `POST /api/wanted/skip`, `/unskip`, `/remove` | Change one entry: `{"library", "key"}` (`key` from `GET /api/wanted`). |
