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
  - **Covers come out square.** Audible's covers are square; other providers give tall book covers. When a match brings in a new cover that isn't square, shelfkeeper makes it square: the whole cover centred on a blurred, darkened copy of itself, so nothing is cut off (`square_covers: pad`, the default). `crop` takes the centre square instead; `false` leaves covers as they come. Covers a match didn't change are never touched.
  - `max_per_run` limits each run.
- **Cleanup** rules run on the same books, and only change something when a rule applies. You can split, rename and drop genres, fix author, narrator and series spellings, normalise initials, map language codes, and strip title junk such as `(Unabridged)`.
- All changes go through the ABS API, so ABS updates its own `metadata.json` and a rescan won't undo them.

## Filling in what Audible doesn't have

Audible never gives an ISBN, its year is when the audiobook came out, and some books have no series there. `enrich` looks those up elsewhere, after matching and on the same books, and fills only empty fields:

```yaml
metadata:
  enrich:
    sources: [hardcover, openlibrary]       # tried in order
    fields: [isbn, original_year, series]
    hardcover_token: ${HARDCOVER_TOKEN}     # hardcover.app > Settings > Hardcover API
    contact_email: ${OPENLIBRARY_CONTACT}
```

- **isbn**: a print edition's ISBN-13 (the audiobook itself usually has none).
- **original_year**: when the book first came out. By default it's added as a tag, `First published 1839` (`original_year_tag`), so ABS's year stays the audiobook's; `original_year: year` replaces the year instead. Nothing is added when it's the same year as the audiobook.
- **series**: only for books with no series.
- A result is used only when its title and an author agree with the book.

Each source is used within its own rules:

- **Hardcover** needs your own free API token, with only the **read:catalog** scope (public catalog data and search; nothing in your account): https://hardcover.app/account/api/keys/new?scope=read:catalog opens the form with it ticked. The free plan allows 60 lookups a minute and 5,000 a day; shelfkeeper waits a second between lookups and stops for the run if Hardcover says the limit is reached. Hardcover tokens can be reset while their API is in beta: if lookups start failing with HTTP 401/403, make a new one.
- **Open Library** needs no key, but asks apps to send a contact email (`contact_email`), to make at most one request a second, and not to download in bulk. So it's only used for books you point at, never with `scope: library`. If Open Library blocks your IP, contact openlibrary@archive.org.
- **Google Books** isn't offered: its terms forbid keeping permanent copies of what its API returns. **Goodreads** has no public API.

With `scope: library`, enrich looks up books missing a field in `fields` and doesn't look a book up again for `retry_days` (30).

## Covers: always square

Audible's covers are square; book covers from other providers are tall. When a match brings in a new cover that isn't square, shelfkeeper makes it square:

- `square_covers: pad` (default): the whole cover, centred on a blurred, darkened copy of itself. Nothing is cut off.
- `square_covers: crop`: the centre square.
- `square_covers: false`: covers stay as they come.

It's set under `metadata.match`. Covers that a match didn't change (one you picked, or `override_cover: false` keeping the old one) are never touched.

## Co-authors: who the book belongs to

Co-authored books list their authors in whatever order the provider gave: the adapter before Neil Gaiman for *The Sandman*, a translator next to the author, seven names for an anthology. By default (as before 1.6.0) the first-listed author wins: their name leads in Audiobookshelf and their folder gets the book. The `authors` section of a library changes that. It applies in three places with the same result: the author list in Audiobookshelf (metadata cleanup, on the books you point at), the author folder (folder correction), and where intake and bulk import file new books.

```yaml
libraries:
  Audiobooks:
    authors:
      drop_roles: [translator, illustrator, foreword, introduction, afterword, producer, adaptation]
      main_author: library            # first: as listed (default); library: the co-author you collect most
      never_main: [Dirk Maggs]        # adapters and the like: never the main author when others are listed
      primary:                        # when both are listed, the second name leads
        Terry Maggert: J.N. Chaney
      teams:                          # these authors together share one folder: "Sharon Lee & Steve Miller"
        - [Sharon Lee, Steve Miller]
      team_join: " & "
      anthology: { min_authors: 5, folder: Anthologies }
      unclear: review                 # no co-author stands out: review (wait in _unorganized) or first
      keep_current: true              # a book already in one of its authors' folders stays there (default)
```

What each rule does, in the order they're applied:

1. **`drop_roles`**: providers often list contributors as `Ingrid Wolf - translator` or `Neil Gaiman - foreword`. Names with one of these roles are taken out of the author list (`editor/translator` counts when any part is listed). A book never ends up with no author: if every name has a role, they all stay. Leave `editor` out of the list if your anthologies are filed by their editor.
2. **`teams`**: when a book's authors are exactly a team, it goes in the team's shared folder (`Sharon Lee & Steve Miller`, joined with `team_join`). The author list in ABS keeps both names.
3. **`anthology`**: a book with at least `min_authors` authors (after roles are dropped) goes in the anthology folder (`Anthologies`) instead of a folder named after seven people.
4. **`primary`**: `Terry Maggert: J.N. Chaney` means: when both are listed, J.N. Chaney leads, whatever the order.
5. **`keep_current`** (on by default, 1.9.2): a book that's already in the folder of one of its authors keeps that author as the lead and stays where it is. A book in a folder named for all its authors (`Ewan McGregor, Charley Boorman`, `Sara Quin & Tegan Quin`) stays there too. A book folder sitting straight in the library folder and named after one of its authors counts the same way: *Last Chance to See* (Mark Carwardine, Douglas Adams) in a folder called `Douglas Adams` goes to `Douglas Adams/Last Chance to See` instead of waiting for review. Where you've already filed a book is the best evidence of who it belongs to, so a prolific co-author doesn't pull books out of the folder you chose (an *Auburn Tempest* book co-written with Michael Anderle stays with Auburn Tempest). It only looks at **author** folders: a series or franchise folder (`Star Wars Saga`, `Warhammer 40k The Horus Heresy`) isn't an author, so books in it are filed by the rules (novels to their author, collections to `Anthologies`). `never_main` still wins, and `primary` and the rules above it come first. New books (intake, bulk import) have no current folder, so it doesn't apply to them. `keep_current: false` turns it off.
6. **`main_author: library`**: otherwise the co-author you collect most leads: first one with a folder of their own in your library, then the one with the most books. A book's current folder doesn't count as evidence for itself. **`never_main`** names never lead when someone else is listed (with `main_author: first` it still applies).
7. **`unclear`**: with `main_author: library`, when no co-author stands out (both or neither have a folder, and as many books) and no rule above applies, the book isn't guessed: `review` sends it to the review folder (`_unorganized`, see 8) until you decide; `first` uses the first-listed author.

**Folder spelling.** A book always goes into the author folder you already have, however it's spelled: when ABS says `J.N. Chaney` and your folder is `J. N. Chaney` (or `Chugong` / `Chu-Gong`, `Mojikakiya` / `MOJIKAKIYA`), the book goes into `J. N. Chaney` instead of a second folder for the same person. This applies to folder correction with or without an `authors` section (1.9.2).

**Choosing `min_authors`.** Books with a handful of co-writers are often one author's book (Brandon Sanderson's *Shadows Beneath* lists four), while collections usually list five or more. 5 is a good start; look at the Anthologies rows in **Author fixes** before moving.

To see what the rules would change, click **Author fixes** in the Dashboard's **Fix metadata** box: it fills in every book whose author list would change, or that the rules would move to another folder (books that stay where they are with the same authors aren't listed). **Preview** shows the new author lists; the same paths in **Fix folders** preview the moves. `GET /api/authors/changes` gives the same list. A full library scan suits this because it's read-only; nothing changes until you click **Update** or **Move**.
