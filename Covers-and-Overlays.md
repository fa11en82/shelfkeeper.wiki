<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Covers and overlays

**Custom covers**: put images in `config/assets/<Library name>/` (or `config/assets/`), named by ASIN, ISBN, ABS item id, `Author - Title` or `Title`. Overlays are drawn on custom covers too.

**Overlays**: text badges (series number, NEW, runtime, ABRIDGED) or your own PNGs, placed on the cover. Each is drawn on the saved original, so they never stack.
- If a book stops matching every overlay, its original cover is restored.
- If you change a cover in ABS yourself, your new cover becomes the original.
- Originals are kept in `config/state/originals/`.
