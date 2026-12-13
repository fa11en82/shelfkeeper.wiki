<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Prowlarr search and the wanted list

With [Prowlarr](https://prowlarr.com) connected, each book under **Missing from your series** (History tab) has a **Search** button. It asks your Prowlarr indexers for the book, scores what they find, and **Grab** sends the release you pick to the library's intake download client, in the intake category. When the download finishes, intake files it as that book.

```yaml
settings:
  prowlarr:
    url: ${PROWLARR_URL}            # e.g. http://prowlarr:9696
    api_key: ${PROWLARR_API_KEY}    # Prowlarr: Settings > General > API Key
    # indexers: [AudioBookBay]   # only these, best first (default: every indexer except MyAnonamouse)
    # categories: [3030]            # Newznab categories to search (3030 = audiobooks)
    # timeout: 90                   # seconds to wait for all indexers

libraries:
  Audiobooks:
    intake: { ... }                 # needed: grabs go to this client and category
    search:                         # optional; these are the defaults
      prefer_formats: [m4b, mp3]
      prefer_protocol: torrent      # torrent | usenet
      min_seeders: 1
      reject_words: [abridged, epub, mobi, azw3, pdf]
      min_size_mb: 15
```

Click **Test connection** under **Prowlarr** on the Settings tab to check it.

How a result is scored (0 to 100):
- It's **ruled out** when its name doesn't contain the book's title (see below for titles with a colon), it has a reject word, it's smaller than `min_size_mb`, a torrent has fewer than `min_seeders` seeders, or it's the wrong kind for your client (a torrent for SABnzbd or NZBGet, an .nzb for a torrent client). Ruled-out results are greyed out with the reason, and you can still grab them.
- **MyAnonamouse is never searched**, even when it's one of your Prowlarr indexers: MAM's rule 1.7 doesn't allow tools written with AI help, and shelfkeeper is one. Every other enabled indexer is searched as before; if MAM is listed under `indexers`, it's skipped with a warning.
- Points for: the title (40), the author's last name (20), the series number (10, or 5 for the series name), a preferred format (15 for the first, 8 for the second), the preferred protocol (5), seeders (up to 10), and the indexer's place in `indexers` (up to 5).

**Titles with a colon.** Audible titles often carry the series or extras after a colon, and some put the series first. shelfkeeper searches for, and requires, the part that names the book:

| Title | Searched as (with the author's last name) |
|---|---|
| `The Final Empire: Mistborn Book 1` | `The Final Empire`: after the colon is only series or book information (book, volume, part, novel, series, saga, trilogy, edition...) or the series name |
| `Project Hail Mary: A Novel` | `Project Hail Mary` |
| `Mistborn: Secret History` (series Mistborn) | `Secret History`: before the colon is the book's series |
| `Star Wars: Thrawn` | `Star Wars Thrawn`: not clear, so a release must have both parts |

Text in brackets at the end, such as `(Unabridged)` or `(We Are Bob)`, is left out. This keeps a release of another book in the same series, such as `Mistborn 01 - The Final Empire` for `Mistborn: Secret History`, from passing the title check.

The search box shows what was searched (title and author's last name). Edit it and search again when nothing turns up.

What a grab does:
- **Torrent clients** (qBittorrent, Transmission, Deluge, rTorrent) get the .torrent file or magnet link, and **SABnzbd and NZBGet** get the .nzb, fetched through Prowlarr. The download is put straight into intake's category (Transmission and Deluge: label).
- shelfkeeper remembers the download (info hash or job id) with the book's ASIN, title and authors (`state.json`, under `grabs`). When intake imports it, the ASIN leads the Audible lookup, so the book lands in the right author and series folder even when the download's name is unclear.
- With a **watch folder** (`type: folder`), Prowlarr's own grab sends it to the download client set up in Prowlarr instead, so make that client save into the watch folder.
- With `dry_run: true`, Grab only logs what it would send.
- Each grab is listed under **Sent to download** on the History tab, and sent as a `grab` notification ([Notifications](Notifications)).

## The wanted list and the search step

The **Wanted** tab lists the books you want. Add one there by title and author (an ASIN helps), with **Want** next to a missing book on the History tab, or let `want_missing: true` put every missing book on it. Watched series and authors ([Watching series and authors](Watching-Series-and-Authors)) add theirs too.

The **search** step runs last in each run (or on its own times with `settings.step_schedules: { search: "04:00" }`). It searches Prowlarr for each wanted book that's due:

- A book that found nothing usable is searched again after 1 day, then 3, then 7, then every week. **Search** on the Wanted tab opens the same search window as on the History tab, any time.
- With `auto_grab: true`, the best release scoring at least `min_score` is grabbed, up to `max_grabs_per_run` a run. Without it, the step only searches, and the best result shows on the Wanted tab for you to grab.
- A book that isn't out yet waits as **not out yet** and is searched from its release date.
- A grab that hasn't been imported after `grab_timeout_days` counts as failed: that release is blocked for the book, and it's searched again.
- A book that turns up in the library (same ASIN, or same title and author) is marked **in the library**, however it got there. **Skip** keeps a book on the list without searching for it.

```yaml
    search:
      want_missing: false
      auto_grab: false              # start with false and look at the scores on the Wanted tab first
      min_score: 70
      max_searches_per_run: 10      # Prowlarr asks every indexer per search, so keep this modest
      max_grabs_per_run: 5
      grab_timeout_days: 3
```

With `dry_run: true` the step searches and logs what it would grab, and changes nothing.
