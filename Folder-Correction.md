<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Folder correction

Renames book folders into one layout, by default `Author/Series/01 - Title`. **It only touches the folders you point it at**: renaming books already in your library changes paths that other tools (players, backups, scripts) may rely on, so nothing is renamed on a schedule or across the whole library unless you choose that.

1. Mount the library into shelfkeeper with **the same host folder and the same container path** as in your ABS container. If the paths differ, set `folders.path_map` (`ABS path: container path`).
2. On the Dashboard, under **Fix folders**, list the folders to fix, one per line: relative to the library folder (`Wicked [B002V8N45C]`) or a full path. A folder can hold many books (`Star Wars Saga` fixes every book inside it). **No author folder** fills in every book folder that sits straight in the library folder, with no author folder above it.
3. Click **Preview** and read the `move A -> B` lines in the log. Remove any folder you want left alone.
4. Click **Move**. Each run moves at most `max_moves_per_run` folders; click again for the next batch.

From the command line: `docker compose run --rm shelfkeeper --run --folder "Wicked [B002V8N45C]" --folder "Star Wars Saga"` (add `--dry-run` to preview). Over the API: `POST /api/run` with `{"action": "run", "folders": ["..."]}`.

To check **every** book instead, as before 1.4.0, set `folders.scope: library`. It then runs on command (the **Folders** job, or `--only folders`), or on a schedule with `settings.step_schedules: { folders: run }` (see [Going live](First-Run-and-Going-Live#going-live)).

Books with more than one author go under the first author Audiobookshelf lists, unless the library has `authors` rules (see [Co-authors: who the book belongs to](Metadata#co-authors-who-the-book-belongs-to)): then they decide, the same way intake does.

**The review folder.** Some books can't be filed without you. They go to `review_folder` (default `_unorganized`, the same folder intake uses for unknown authors) and show up on the Dashboard under **Needs review**, with the reason:

- **no author**: the book has no author in Audiobookshelf;
- **co-authors: unclear which one leads** (see [Co-authors: who the book belongs to](Metadata#co-authors-who-the-book-belongs-to), `unclear: review`);
- **target taken**: another book already has the folder this one should go to. Instead of skipping it, it waits in the review folder; nothing is merged or overwritten.

On the review list, **Fix folder…** puts the book's path in the **Fix folders** box: fix its author in Audiobookshelf (or add an `authors` rule, or rename the other book), then **Preview** and **Move**, and it leaves the review list. **Dismiss** takes it off the list and leaves it where it is. A book already in the review folder whose target is still taken stays put.

How it works:
- **Renamed, never copied.** Folders are renamed on the same disk. A renamed folder keeps its inode, and ABS uses that to recognise the book, so progress, bookmarks and collections stay. Moves across disks are refused.
- **Nothing is merged.** If the target exists, the book goes to the review folder instead (see above) and is logged as a conflict. Loose single-file books in the library root are left alone. Empty folders left behind are removed.
- **ABS catches up, and it's checked.** After moving, shelfkeeper starts a library scan, waits for it to finish, then checks every moved book in ABS: normally it's the same entry at its new folder (progress kept). If ABS instead added the book again and left the old entry as "missing", the old entry is removed once the new one is confirmed (files are never touched; listening progress on the old entry doesn't carry over, and the log says which book). A book that isn't at its new folder yet is only reported, nothing is removed. Other missing books in the library are left alone. `verify_minutes` (default 30) is the longest it waits; the log ends with `N of N moved book(s) confirmed in ABS`. (`scan_wait_seconds` from before 1.9.3 is no longer used.)
- **Undoable.** Every move is written to `config/state/moves.jsonl`, and **Undo last folder moves** reverses the most recent run's moves.
- **Templates** use the overlay variables plus `{series_sequence_padded}` (`1` → `01`).
- **Permissions.** The container's `user:` must be allowed to rename folders in the library.
