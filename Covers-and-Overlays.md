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
      - /mnt/nas/artwork:/artwork:ro     # read-only is enough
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

**Matched artwork** shows each match with the cover now and the proposed image (click it for full size), how it matched, and **Set cover** or **Dismiss**. Filter by audiobooks or ebooks, by title, and by state (to review, set, dismissed); **Select all shown** and **Set selected covers** do many at once.

**Match by hand**: pick an image on the left (those nothing matched come first; search by file name for any other) and a book on the right (search by title, author, ASIN or ISBN), then **Set cover**.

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

**Covers set here** lists what you set from the page; **Remove** puts back the cover from before (the audiobook's image leaves the asset folder and its original returns, with overlays; the ebook's earlier cover is sent back through CWA).

Dry run is followed: with it on, Set cover and Remove only log what they would do. Scans and changes are logged under the **covers** function on the Overview page.
