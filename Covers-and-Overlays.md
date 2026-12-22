<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Covers, artwork and overlays

**Custom covers**: put images in `config/assets/<Library name>/` (or `config/assets/`), named by ASIN, ISBN, ABS item id, `Author - Title` or `Title`. Overlays are drawn on custom covers too. The covers step applies them on its own. To choose covers yourself from a folder of artwork, for audiobooks and ebooks, use the artwork sources on the **Covers & artwork** page ([Artwork sources (1.23.0)](Covers-and-Overlays#artwork-sources-1230)).

**Overlays**: text badges (series number, NEW, runtime, ABRIDGED) or your own PNGs, placed on the cover. Each is drawn on the saved original, so they never stack.
- If a book stops matching every overlay, its original cover is restored.
- If you change a cover in ABS yourself, your new cover becomes the original.
- Originals are kept in `config/state/originals/`.

## Artwork sources (1.23.0)

The **Covers & artwork** page lets you pick covers from folders of images, for the books in your Audiobookshelf libraries and in your ebook library ([Ebooks (Calibre-Web Automated)](Ebooks)). Nothing is applied on its own: you choose each cover, or a selection.

**Sources.** A source is a folder the container can see. Mount it in `docker-compose.yml` first:

```yaml
    volumes:
      - /mnt/nas/artwork:/artwork:ro     # read-only is enough (read-write for Rename on apply)
```

A folder on another computer or NAS is mounted on the host (NFS or SMB, for example in `/etc/fstab`) and then passed in the same way. Then add it on the page (**Add source**: a name and the folder as the container sees it), or in the config:

```yaml
settings:
  artwork_sources:
    - { name: NAS posters, path: /artwork }
    - { name: Downloads, path: /downloads/covers }
```

**Scan sources** lists every image (`.jpg`, `.jpeg`, `.png`, `.webp`, in subfolders too) and matches it to your books:

1. An ASIN (`B0…`) or ISBN in the file or folder name: that book, in every library that has it. One image can match the audiobook and the ebook of the same book.
2. Otherwise the title and author: `Author - Title.jpg`, `Title - Author.jpg`, `Author - Series 02 - Title.jpg`, or `Title.jpg` (only when one book has that title). A generic file name (`cover.jpg`, `poster.png`, `folder.jpg`) is named by its folders: `Author/Title/cover.jpg`. Years and tags in brackets (`(2019)`, `[HQ]`) are ignored.

**Matched artwork** shows each match with the book's title on top, then the cover now and the proposed image (click it for full size), how it matched, and **Set cover** or **Dismiss**. The two images sit side by side, each with its pixel size and file size underneath (`1500×1500 · 687 KB`) and the larger pixel size in green, so you can see whether the proposed image is a better copy. The proposed image's file name is under the author line. Filter by audiobooks or ebooks, by title, and by state (to review, in use, set, dismissed); **Select all shown** and **Set selected covers** do many at once.

The scan also compares each matched image with the book's current cover:
- **In use**: the image already is the cover: the same file, or the same picture saved again at the same size (for example a cover you uploaded in Audiobookshelf or CWA yourself). It isn't offered for review.
- **The same picture at another size**: offered for review, marked *the same picture as now, at another size*: usually a larger copy of the cover you have.
- **Alternate**: another image matches a book whose cover already is one of the source's images. It's offered for review, marked *alternate to* the image in use, so a new or better image added to the folder later shows up for you to compare.

**Match by hand**: pick an image on the left (those nothing matched come first; search by file name for any other) and a book on the right (search by title, author, ASIN or ISBN), then **Set cover** (both sizes are shown here too).

**What Set cover does:**
- **Audiobook**: the image is copied into the asset folder (`assets/<Library>/` if that folder exists, otherwise `assets/`), named by the book's ASIN, or its item id if it has none, and the cover is updated at once, with your overlays. From then on the covers step keeps it, like any custom cover. An asset of the same name that was already there is set aside in `state/artwork-replaced/`, not deleted.
- **Ebook**: the cover is changed through CWA, the way its *Edit metadata* page does it: shelfkeeper opens the book's edit form, sends every field back as CWA filled it in, and adds the image. Nothing else about the book changes (CWA's form has no time of day for the publication date, so a stored time becomes midnight, as when you press Save in CWA yourself). The cover from before is kept in `state/originals/ebooks/`. This needs a CWA user with the *Edit* permission:

```yaml
ebooks:
  cwa_url: https://books.example.com
  cwa_username: shelfkeeper         # a CWA user with Edit (and Upload) permission
  cwa_password: "${CWA_PASSWORD}"
  # cwa_verify_ssl: false           # only for a self-signed certificate
```

**Rename on apply** (1.31.0, per source, off by default): when you set an image as an audiobook's cover, the image in the source folder is renamed to its book, so the folder stays tidy and the next scan matches it exactly:
- The name is `Author - Title [ASIN].ext` (`Author - Title.ext` for a book without an ASIN), in the same folder.
- If the folder already has an image of that name: the same picture (identical bytes) stays and the one you applied is set aside; a different picture keeps its name and yours becomes `Author - Title [ASIN] (2).ext`.
- Exact copies of the applied image elsewhere in the source (any name, same bytes) are set aside too, so the same artwork isn't offered twice.
- Set aside means moved to the source's `_duplicates` folder, keeping their subfolders; scans skip it, and you can empty it when you like. Nothing is deleted.
- Ebook covers don't rename anything (the image keeps the name its audiobook gave it). Dry run renames nothing.

Turn it on with the **Rename on apply** box when adding a source or in the sources table, or with `rename: true` in the config. The folder must be mounted read-write (no `:ro`); on a read-only folder the cover is still set and the log says it couldn't rename.

```yaml
settings:
  artwork_sources:
    - { name: NAS posters, path: /artwork, rename: true }
```

**Pending folder** (1.33.0, per source, with Rename on apply): a subfolder of the source for images that don't have a book yet. Drop new artwork there; it's scanned and matched like the rest. Once an image is assigned, it's renamed to its book and moves up into the source folder itself, so the pending folder only holds what's still waiting:
- **Set cover** on the Covers page assigns it.
- So does setting it as the cover yourself, in Audiobookshelf or CWA: the next scan sees that the image already is the book's cover (see *In use* above) and moves it.
- The folder is made at the next scan if it doesn't exist. Dry run only logs what would move.

Set it in the **Pending folder** box when adding a source or in the sources table, or with `pending:` in the config (one subfolder name):

```yaml
settings:
  artwork_sources:
    - { name: NAS posters, path: /artwork, rename: true, pending: Pending }
```

**Covers set here** lists what you set from the page; **Remove** puts back the cover from before (the audiobook's image leaves the asset folder and its original returns, with overlays; the ebook's earlier cover is sent back through CWA).

Dry run is followed: with it on, Set cover and Remove only log what they would do. Scans and changes are logged under the **covers** function on the Overview page.
