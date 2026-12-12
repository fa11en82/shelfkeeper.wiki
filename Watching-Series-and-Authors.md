<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Watching series and authors

New books of the series and authors you watch go on the wanted list, from Audible's catalog. The search step checks them before it searches, every `refresh_days`.

```yaml
    watch:
      series:
        - Stormlight Archive                         # a series the library has a book of (with an ASIN)
        - https://www.audible.com/series/B0BR9HX5RP  # or any Audible series link, or just its ASIN
      authors: [Brandon Sanderson, Martha Wells]
      # min_release_year: 2024      # also want authors' books from this year on, from the first check
      # language: english           # only books in this language
      # include_unreleased: true    # also books not out yet (they wait for their release date)
      # audible_region: us          # default: the region of missing:, or us
      refresh_days: 3
```

- **A series**: every numbered book of it that isn't in the library goes on the wanted list, old or new. A series named by its title needs a book of it in the library with an ASIN; the name is matched to Audible's the same loose way as for missing books ([Missing books in your series](Missing-Books)), so `Mistborn` finds `The Mistborn Saga`. For any other series, or when the name doesn't match, give its Audible link or ASIN.
- **An author**: the first check only notes the books Audible already has, so a long back catalog doesn't flood the list. Books not out yet, and any book that turns up later, are wanted. Set `min_release_year` to also want the books from that year on. Podcasts and abridged editions are left out, and so are books where the author is only a narrator or co-credit under another name.
- Books already in the library (same ASIN, or same title and author) are never added. New books are sent as a `missing` notification.
- With `auto_grab: true` ([The wanted list and the search step](Prowlarr-and-Wanted-List#the-wanted-list-and-the-search-step)), a watched book is grabbed as soon as it's out and a release scores well enough.
