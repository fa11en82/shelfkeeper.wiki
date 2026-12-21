<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Troubleshooting

| Log message | Cause and fix |
|---|---|
| `config error: ...` | The config has a mistake. **Validate** under **Settings → Config file** shows where. |
| `library 'X' not found in Audiobookshelf (have: ...)` | The name under `libraries:` must match ABS exactly, including capitals. |
| `Audiobookshelf error: ... HTTP 401` | Wrong or expired `ABS_TOKEN`. |
| `can't see '...' inside the container` | Folder correction: the library isn't mounted at the path ABS uses. Fix the volume or `folders.path_map`. |
| `can't move ...: source and target are on different filesystems` | Folder correction only renames within one disk. Change the template so books stay on their disk. |
| `intake: library folder '...' isn't visible in the container` | Mount the library, or set `intake.library_path`. |
| `intake: <client> unreachable` / `refused the request (HTTP 401/403 ...)` | Check `client.url` and the API key or username and password. The client's own reason is shown in brackets (SABnzbd: `Hostname verification failed` → see [The download client](Intake#the-download-client)). |
| `intake: qBittorrent login failed` | Wrong username or password, or too many failed logins (qBittorrent then blocks the address for a while). |
| `waiting for '...': not in the download folder yet` | The sync hasn't started yet, or `path_map` is wrong: check the path in the log. |
| `waiting for '...': still syncing (...)` | Normal: it's imported once the sync is complete. |
| `intake.mam: MyAnonamouse support was removed` | Delete `mam:` under `intake:` (and `MAM_ID` from `.env`); see [Finding the author](Intake#finding-the-author). |
| `can't hardlink into ..., copying instead` | The download and library are on different file systems; `mode: hardlink` copies there. |
| `web UI login is off` | Settings → General → Security has Authentication: None, so anyone who can reach the web UI can use it. Choose Forms unless a proxy in front asks for a login ([Login and remote access](Security)). |
| `web UI: no login account yet` | Open the web UI and create the account. |
| `Too many failed logins` | 5 wrong passwords in a row from that address: wait the time shown. Forgot the password? Stop the container, delete `config/state/auth.json`, start it and create the account again. |
| `failed web UI login from <address>` | A wrong username or password. Many of them from an address you don't know: someone is trying to get in ([Login and remote access](Security)). |
| `merge m4b: ... can't see ... here` | `method: local` needs the library mounted in shelfkeeper's container at the same path as in ABS, or `folders.path_map`. |
| A web UI action says `a run is in progress` | Wait for the run to finish and try again. |
| `embed metadata into '...' failed: ... HTTP 403` | `ABS_TOKEN` isn't an admin's API key. ABS only lets admins use its file tools. |
| `merge m4b: '...': the merged file is ... min long` | The merge lost audio. Play the book, and if it's wrong, put the originals back from ABS's `metadata/cache/items/<id>` folder. |
| `merge m4b: '...': still running after ... minutes` | Raise `timeout_minutes`. ABS keeps going; the next run checks the book again. |
| `merge m4b: '...': ABS still sees 0 audio files ... min after the merge` | ABS's rescan of the book hadn't finished (a busy ABS, a slow disk). Look at the book in ABS: one m4b of the right length means it worked. Raise `rescan_wait_minutes`. |
| `bulk import: ... that folder is inside the library already` | Scan a folder outside the library. To tidy books that are already in the library, use folder correction. |
| `notification to <target> failed: HTTP 401/403` | Wrong token or key for that target. `ConnectionError`: the URL isn't reachable from the container. |
