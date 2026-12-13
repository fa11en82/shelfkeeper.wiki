<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# The wanted list

The **Wanted** tab lists the books you want, so you can get them however you like. shelfkeeper doesn't search for or download them (see [Why Prowlarr search was removed (1.7.0)](Wanted-List#why-prowlarr-search-was-removed-170) for why). Add a book there by title and author (an ASIN helps), with **Want** next to a missing book on the History tab, or let `want_missing: true` put every missing book on it. Watched series and authors ([Watching series and authors](Watching-Series-and-Authors)) add theirs too.

The **search** step runs last in each run (or on its own times with `settings.step_schedules: { search: "04:00" }`). Despite its name it searches nothing: it adds watched books and (with `want_missing`) missing books to the list, and keeps each entry's status up to date:

- A book that isn't out yet waits as **not out yet**, and becomes **wanted** on its release date.
- A book that turns up in the library (same ASIN, or same title and author) is marked **in the library**, however it got there.
- **Skip** keeps a book on the list without counting it as wanted; **Want again** undoes that; **Remove** takes it off.

```yaml
    search:
      want_missing: false           # true = every missing book (missing:) goes on the wanted list
```

## Why Prowlarr search was removed (1.7.0)

Up to 1.6.0, shelfkeeper could search your Prowlarr indexers for missing and wanted books and send a release to your download client (**Search** and **Grab**, `settings.prowlarr`, `search.auto_grab`). That was removed in 1.7.0.

shelfkeeper was written with AI help. Some private trackers now forbid AI-written tools from touching their sites in any way: MyAnonamouse's rule 1.7, for example, bans them outright, including indirect use, and accounts that break it are banned permanently. Prowlarr search reached every indexer you had set up, so shelfkeeper could have run searches and fetched .torrent files on such a site on your behalf, under your account. Skipping known sites isn't a safe enough guarantee: tracker rules change, and a site can be added to Prowlarr under any name. So shelfkeeper no longer talks to Prowlarr, indexers or trackers at all, and never adds downloads to your client. Intake still files whatever your client finishes, however you got it.

What changed for you:
- A config with `settings.prowlarr`, or with the old scoring and grab settings under `search:` (`prefer_formats`, `prefer_protocol`, `min_seeders`, `reject_words`, `min_size_mb`, `auto_grab`, `min_score`, `max_searches_per_run`, `max_grabs_per_run`, `grab_timeout_days`), is refused with a message saying so. Delete them, and `PROWLARR_URL` / `PROWLARR_API_KEY` from `.env` and `docker-compose.yml`. Only `want_missing` is left under `search:`.
- The **Search** and **Grab** buttons, the **Prowlarr** card on the Settings tab and **Sent to download** on the History tab are gone, and so are `/api/prowlarr/*` and `POST /api/wanted/search`.
- The wanted list, watching, and missing books all stay; they only read Audible's public catalog. Books that were *downloading* (grabbed) become *wanted* again, and are marked *in the library* once intake files them.
- The `grab` notification is no longer sent; an `events:` list that still names it is accepted.
- shelfkeeper never adds downloads to a client any more: it only reads the intake category and, after an import, tags or moves the download.

If you want automatic searching, use a tool that you have checked against your trackers' rules yourself, and point its downloads at the intake category: intake files them as before.
