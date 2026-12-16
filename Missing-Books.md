<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Suggestions and missing books

The **Suggestions** page (1.19.0; it replaces the Missing books page, and `/#missing` still opens it) suggests what to get next, from Audible's public catalog. Pick the library at the top if you have more than one. Every suggestion has **Want** (onto the wanted list, source `suggestion`) and **Dismiss** (never suggested again; **Show N dismissed again** brings them back). Books you have or have on the wanted list are never suggested; nor are other languages, podcasts or abridged editions.

- **Continue your series**: the next books of your series you don't have and haven't listed (the missing-books report below, for libraries with a `missing:` section), with **Want all** per series.
- **Listeners also enjoyed**: Audible's "listeners also enjoyed" titles for up to 24 of your books: your most recent downloads first (intake's history), then your newest books. Each is scored by how many of your books point to it (downloads from the last 90 days count three times, other downloads and books added in that time twice), plus a bonus when it's in your top genres (from your books' genres, weighted the same way) or by an author you have. It shows the genres that matched and which of your books it came from. The top 12 are shown; **Show all** shows up to 40.
- **More from your authors**: for the 10 authors you have the most books by, their other books, newest first (from Audible's "by the same author"). Anthologies they only contributed to, and books where they're only credited for an introduction or translation, are left out. **Want all** per author.

Suggestions are rebuilt by the **missing** step of a run at most once a day (about 35 catalog requests per library), also in dry run, since they only read Audible's catalog; **Rebuild suggestions** does it at once. They're kept in `state.json` under `suggestions`.

## Missing books in your series

Lists the books of your series that aren't in the library yet, including ones that are announced but not out, using Audible's public catalog. It's part of the missing step of a run, and the list is under **Continue your series** on the Suggestions page, with a link to each book on Audible.

```yaml
    missing:
      audible_region: us        # the Audible store to ask: us uk ca au de fr it es jp in
      refresh_days: 7           # check each series again after this many days
      max_lookups_per_run: 50   # series per run; the rest follow on later runs
      include_unreleased: true  # also list books with a release date in the future
      language: english         # only list books in this language (Audible's name for it); off when left out
      ignore_series: [Star Wars]
      # filter: { genre: Fantasy }   # only series of these books
```

`missing: true` uses those defaults.

How it works:
- For each series, a book that has an **ASIN** leads to Audible's series. A series where no book has an ASIN can't be checked. **Fix metadata** ([Metadata](Metadata)) fills ASINs in: **Missing details** lists the books without one.
- **Series names don't have to match Audible's exactly.** Audible often names a series a little differently, and a book is often in a wider series too: your `Mistborn` is Audible's `The Mistborn Saga`, and the same book is also in `The Cosmere`. shelfkeeper picks the Audible series with the same name, then the same name without `The`, `Saga`, `Series`, `Trilogy` and the like, then one whose name contains the other. When none of those is clear, the series shows **Audible doesn't list this series** rather than a guess: rename the series in ABS to Audible's name, or watch it by its Audible link ([Watching series and authors](Watching-Series-and-Authors)).
- Only numbered books count. Box sets (`1-3`) and unnumbered extras are skipped, and a number you already have counts as owned, whichever edition.
- New books that turn up later are sent as a `missing` notification ([Notifications](Notifications)), so you hear about new releases in series you collect.
- Each series costs two or three catalog calls, so the first check of a big library is spread over several runs.
