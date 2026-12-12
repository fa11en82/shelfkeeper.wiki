<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Requirements

You need:

- **Audiobookshelf** (ABS) with at least one book library.
- **Docker** with the Compose plugin on the machine that will run shelfkeeper. The same machine as ABS is easiest.
- An **ABS API key** for a user that can update, upload and delete. Create it in ABS under **Settings → API Keys**. On older versions it's under **Settings → Users → (user) → API Token**.

Only for some features:

| Feature | Also needs |
|---|---|
| Folder correction | The library folder mounted into shelfkeeper, at the same container path ABS uses |
| Intake | A download client shelfkeeper can reach (qBittorrent, Transmission, Deluge, rTorrent/ruTorrent, SABnzbd or NZBGet), or a watch folder, and the download folder and library mounted into shelfkeeper |
| Intake: MyAnonamouse lookup | A MyAnonamouse `mam_id` session |

Nothing is changed until you switch off dry-run mode ([Going live](First-Run-and-Going-Live#going-live)).
