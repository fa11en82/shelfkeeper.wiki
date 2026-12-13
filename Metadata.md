<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Metadata

```yaml
metadata:
  match:
    providers: [audible, google]
    when_missing: [asin]
    override_details: false
  cleanup:
    split_genres: true
    author_map: { Stephen E. King: Stephen King }
```

**Only the books you point it at** (since 1.5.0): metadata isn't changed on a schedule. To update books:

1. On the Dashboard, under **Fix metadata**, list the book folders, one per line: relative to the library folder (`Frank Herbert/Dune`) or a full path. A folder can hold many books (`Frank Herbert` updates every book inside it). **Missing details** fills in every book missing a field in `when_missing` (an ASIN by default).
2. Click **Preview** and read the log: which books would be matched, and through which provider.
3. Click **Update**. Each run does at most `max_per_run` books; click again for the next batch.

From the command line: `docker compose run --rm shelfkeeper --run --book "Frank Herbert/Dune"` (add `--dry-run` to preview). Over the API: `POST /api/run` with `{"action": "run", "books": ["..."]}`; `GET /api/metadata/needs-match` lists the books missing details.

New books that intake files or you import aren't matched on their own any more: click **Missing details** now and then to pick them up (they lack an ASIN), or set `scope: library`.

To check **every** book instead, as before 1.5.0, set `metadata.scope: library`. It then runs on command (the **Metadata** job, or `--only metadata`), or in the main run with `settings.step_schedules: { metadata: run }` (see [Going live](First-Run-and-Going-Live#going-live)).

- **Matching** runs ABS's own quick match, the same as the Match button. It tries each provider in order until one matches.
  - A book you point at is matched even if nothing is missing or it was matched before. With `scope: library`, only books missing a field in `when_missing` are matched; a matched book isn't matched again, and unmatched books are retried after `retry_unmatched_days`.
  - With `override_details: false` it only fills empty fields.
  - `max_per_run` limits each run.
- **Cleanup** rules run on the same books, and only change something when a rule applies. You can split, rename and drop genres, fix author, narrator and series spellings, normalise initials, map language codes, and strip title junk such as `(Unabridged)`.
- All changes go through the ABS API, so ABS updates its own `metadata.json` and a rescan won't undo them.
