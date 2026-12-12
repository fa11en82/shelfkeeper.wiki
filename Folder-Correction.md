<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Folder correction

Renames book folders into one layout, by default `Author/Series/01 - Title`.

1. Mount the library into shelfkeeper with **the same host folder and the same container path** as in your ABS container. If the paths differ, set `folders.path_map` (`ABS path: container path`).
2. On the Dashboard, tick only **folders**, keep **Dry run**, and click **Run**. Read the `move A -> B` lines.
3. When they look right, run it live: untick **Dry run** and **Run** again, or **Run now** on the **Folders** job (with `dry_run: false`). Each run moves at most `max_moves_per_run` folders; run it again for the next batch.

Folder correction runs **only when you start it**: scheduled runs leave it out and log `folders: renamed only on command`. To have it run on a schedule, set `settings.step_schedules: { folders: run }` (every main run) or give it times of its own (see [Going live](First-Run-and-Going-Live#going-live)).

How it works:
- **Renamed, never copied.** Folders are renamed on the same disk. A renamed folder keeps its inode, and ABS uses that to recognise the book, so progress, bookmarks and collections stay. Moves across disks are refused.
- **Nothing is merged.** If the target exists, the book is skipped and logged as a conflict. Loose single-file books in the library root are left alone. Empty folders left behind are removed.
- **ABS catches up.** After moving, shelfkeeper starts a library scan and waits `scan_wait_seconds`.
- **Undoable.** Every move is written to `config/state/moves.jsonl`, and **Undo last folder moves** reverses the most recent run's moves.
- **Templates** use the overlay variables plus `{series_sequence_padded}` (`1` → `01`).
- **Permissions.** The container's `user:` must be allowed to rename folders in the library.
