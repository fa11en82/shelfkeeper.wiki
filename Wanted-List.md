<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# The wanted list

The **Wanted** page lists the books you want, so you can get them however you like. shelfkeeper doesn't search for or download them (see [Why Prowlarr search was removed (1.7.0)](Wanted-List#why-prowlarr-search-was-removed-170) for why). Books get on the list from the page's **Find a book** search (below), with **Want** on the Suggestions page, or with `want_missing: true` (every missing book). Watched series and authors ([Watching series and authors](Watching-Series-and-Authors)) add theirs too.

**Find a book** searches Audible's public catalog. Nothing is added until you choose:

- **Library**: the shelfkeeper library the book is for. The list holds the libraries in your config (`libraries:`), so with one library it has one entry. The library decides which books count as already in the library, and which Audible region and language are searched: `audible_region` and `language` from the library's `watch:` or `missing:` section, otherwise `us` and English.
- **Title**, **Author** or **Series**, then the search words and **Search** (or Enter):
  - **Title**: Audible's title search, best match first.
  - **Author**: the author's books, newest first. Audible mixes every language into an author's books; only the library's language is shown.
  - **Series**: the series whose name matches (up to 3; "The Mistborn Saga" is found by "Mistborn"), every book of each in series order.
- Each result shows its author, series and number, narrator, release date and length, and links to the book on Audible. Podcasts, other languages and abridged editions (when the unabridged one is there) are left out.
- A book you have shows **in the library**, one already listed shows **on the wanted list**; **Hide books I have** (on by default) hides the first kind.
- **Want** puts one book on the list; **Want all shown** puts every shown book you don't have and haven't listed (after a confirmation). Books not out yet go on as **not out yet**.
- **Want series** (1.18.0), next to a book's series: lists every book of that series in order, and a bar above them offers **Want N book(s)** (the ones you don't have and haven't listed) with **Also add future releases automatically** ticked: that follows the series ([Following series (1.20.0)](Wanted-List#following-series-1200)). A book in several series (Audible files *The Final Empire* under both *The Mistborn Saga* and *The Cosmere*) has one button per series, named after it. **Back to results** returns to your search.
- **Not on Audible? Add a book by hand** opens the old form: title and author, an ASIN if you have one.

The **search** step runs last in each run (or on its own times with `settings.step_schedules: { search: "04:00" }`). Despite its name it searches nothing: it adds watched books and (with `want_missing`) missing books to the list, and keeps each entry's status up to date:

- A book that isn't out yet waits as **not out yet**, and becomes **wanted** on its release date.
- A book that turns up in the library (same ASIN, or same title and author) is marked **in the library**, however it got there.
- **Skip** keeps a book on the list without counting it as wanted; **Want again** undoes that; **Remove** takes it off.

```yaml
    search:
      want_missing: false           # true = every missing book (missing:) goes on the wanted list
```

## Following series (1.20.0)

Following a series puts its **future** releases on the wanted list by themselves: books released on or after the day you followed it, and announced ones (as *not out yet*). Books already out stay as they are; use **Want series** or Continue your series for those. Follow a series with **Want series** (17, the **Also add future releases automatically** box) or **Follow** under **Follow your series** on the Suggestions page, which lists your series that are still going (a book out in the last 4 years, or one announced; up to 25 checked per build, the ones you added lately first, re-releases not counted).

The followed series are under **Series you follow** on the Wanted page, with **Stop following** (books already listed stay). The search step checks each one every 3 days, also in dry run (where it only logs what it would add), and new books are notified like missing books (`missing` event). They're kept in `state.json` under `follow`. Series under `watch:` in the config ([Watching series and authors](Watching-Series-and-Authors)) are listed there too; they add every book you don't have, old ones included.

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

## Release calendar (1.18.0)

The **Calendar** page, under Downloads in the menu, shows every book on the wanted list on its release day (Audible's date), coloured the way Sonarr and Radarr colour episodes and films:

| Colour | Means |
|---|---|
| blue | not out yet |
| red | out, but not in the library yet |
| green | in the library |
| grey, struck through | skipped |

- **Month** (the default) shows the month as a grid of weeks; **Week** shows one week with each book's author, series and status; **Year** shows twelve small months with each release day coloured (red wins over blue, blue over green), and clicking a month opens it. **‹** and **›** step through the weeks, months or years and **Today** goes back. The view you pick is remembered in your browser.
- The line above the calendar counts the period's books by status and names the next book to come out.
- On a phone, the week and month are shown as a list of days.
- Books without a release date (added by hand, for example) aren't on the calendar.

**In your phone's calendar.** Under **Settings → Connections**, add a **Calendar app** connection and subscribe to the address it shows (`…/api/wanted/calendar.ics?key=sk_...`): Google Calendar (*Other calendars → From URL*), Apple Calendar (*File → New Calendar Subscription*), Outlook (*Add calendar → Subscribe from web*), Thunderbird (*New Calendar → On the Network*). Each book is an all-day event on its release day; books out but not in the library yet start with ●, books in the library with ✓, and skipped books are left out. Calendar apps fetch it every few hours. Google and Outlook fetch it from their own servers, so they need the address shelfkeeper has on the internet (through your reverse proxy); Apple Calendar and Thunderbird can use your home address while you're at home. The key in the address only opens this feed and can't change anything; **Remove** the connection to cut it off.
