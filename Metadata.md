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

- **Matching** runs ABS's own quick match, the same as the Match button, for books missing any field in `when_missing`. It tries each provider in order until one matches.
  - With `override_details: false` it only fills empty fields.
  - A matched book isn't matched again. Unmatched books are retried after `retry_unmatched_days`. `max_per_run` limits each run.
- **Cleanup** rules run on every book on every run, and only change something when a rule applies. You can split, rename and drop genres, fix author, narrator and series spellings, normalise initials, map language codes, and strip title junk such as `(Unabridged)`.
- All changes go through the ABS API, so ABS updates its own `metadata.json` and a rescan won't undo them.
