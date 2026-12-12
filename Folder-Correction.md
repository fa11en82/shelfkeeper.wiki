<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Folder correction

Renames book folders into one layout, by default `Author/Series/01 - Title`. **It only touches the folders you point it at**: renaming books already in your library changes paths that other tools (players, backups, scripts) may rely on, so nothing is renamed on a schedule or across the whole library unless you choose that.

1. Mount the library into shelfkeeper with **the same host folder and the same container path** as in your ABS container. If the paths differ, set `folders.path_map` (`ABS path: container path`).
2. On the Dashboard, under **Fix folders**, list the folders to fix, one per line: relative to the library folder (`Wicked [B002V8N45C]`) or a full path. A folder can hold many books (`Star Wars Saga` fixes every book inside it). **No author folder** fills in every book folder that sits straight in the library folder, with no author folder above it.
3. Click **Preview** and read the `move A -> B` lines in the log. Remove any folder you want left alone.
4. Click **Move**. Each run moves at most `max_moves_per_run` folders; click again for the next batch.

From the command line: `docker compose run --rm shelfkeeper --run --folder "Wicked [B002V8N45C]" --folder "Star Wars Saga"` (add `--dry-run` to preview). Over the API: `POST /api/run` with `{"action": "run", "folders": ["..."]}`.

To check **every** book instead, as before 1.4.0, set `folders.scope: library`. It then runs on command (the **Folders** job, or `--only folders`), or on a schedule with `settings.step_schedules: { folders: run }` (see [Going live](First-Run-and-Going-Live#going-live)).

Books with more than one author go under the first author Audiobookshelf lists: fix the order there first if needed.

How it works:
- **Renamed, never copied.** Folders are renamed on the same disk. A renamed folder keeps its inode, and ABS uses that to recognise the book, so progress, bookmarks and collections stay. Moves across disks are refused.
- **Nothing is merged.** If the target exists, the book is skipped and logged as a conflict. Loose single-file books in the library root are left alone. Empty folders left behind are removed.
- **ABS catches up.** After moving, shelfkeeper starts a library scan and waits `scan_wait_seconds`.
- **Undoable.** Every move is written to `config/state/moves.jsonl`, and **Undo last folder moves** reverses the most recent run's moves.
- **Templates** use the overlay variables plus `{series_sequence_padded}` (`1` → `01`).
- **Permissions.** The container's `user:` must be allowed to rename folders in the library.
