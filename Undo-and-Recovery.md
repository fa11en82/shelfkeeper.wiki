<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Undo and recovery

| To | Do |
|---|---|
| Reverse the last folder moves | Folders page: **Undo last folder moves** (live mode), or `docker compose run --rm shelfkeeper --undo-moves`. Repeat to go further back. |
| Put every original cover back | Covers page: **Restore original covers**, or `--reset-covers` |
| Re-check a download intake already handled | Needs review: **Check again**; for other downloads, remove its entry from `intake` in `config/state/state.json` while the container is stopped |
| Go back to the previous config | `config/config.yml.bak` |

Back up the whole `config/` folder. It holds your rules, the state and the cover originals.
