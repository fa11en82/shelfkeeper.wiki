<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# The web UI

**Dashboard**
- **Status**: what's running now, the last run and its result, the next scheduled run, and whether the config is in dry-run mode.
- **Needs review**: appears only when intake has a download for you to decide on (see [After the import, and reviews](Intake#after-the-import-and-reviews)).
- **Run now**: choose steps, a library, and dry run or live, then **Run**. Steps that run on command only (**metadata** and **folders**, unless you changed them) start unticked. Metadata and folder correction only touch the books and folders you point them at: use **Fix metadata** and **Fix folders** for that. Only one run happens at a time. Starting one while another is running is refused.
- **Needs review**: downloads intake left for you, and books waiting in the review folder (`_unorganized`) with the reason; **Fix folder…** and **Dismiss** for those (see [Folder correction](Folder-Correction)).
- **Fix metadata**: matching and cleanup for the books you list, one folder per line, relative to the library folder (`Frank Herbert/Dune`) or as a full path. **Missing details** fills in the books missing an ASIN (or whatever `when_missing` lists); **Author fixes** the books your `authors` rules would change (see [Co-authors: who the book belongs to](Metadata#co-authors-who-the-book-belongs-to)). **Preview** writes what would change to the log, **Update** does it (see [Metadata](Metadata)).
- **Fix folders**: folder correction for the folders you list, one per line, relative to the library folder (`Wicked [B002V8N45C]`, `Star Wars Saga`) or as a full path. **No author folder** fills in the book folders that sit straight in the library folder. **Preview** writes the moves to the log, **Move** does them (see [Folder correction](Folder-Correction)).
- **Undo**: **Undo last folder moves** and **Restore original covers**. Both follow the Dry run switch.
- **Jobs**: every scheduled job: the main run, steps on their own schedule (`step_schedules` below), steps that run on command only and the download check. Each shows when it runs, its next and last run, **Run now** and **Pause** (on-command jobs have only **Run now**). A paused job skips its schedule until you resume it, also after a restart (kept in `config/state/jobs.json`).
- **Log**: streams live. Untick **Follow** to scroll back. Type in the filter box, or pick **Warnings and errors** or **Errors only**, to show only matching lines; **Search all logs** (or Enter) searches the log files too, back to before the last restart, and **Back to live log** returns.

**Config**: edit `config.yml` in the browser. Ctrl+S saves. A saved config applies on the next run, and schedule changes apply straight away.

**Import**: bulk import from a folder (see [Bulk import](Bulk-Import)).

**Wanted**: the books you want, from missing books, watched series and authors, or added by hand, with their last search and best result, and **Search**, **Skip** and **Remove** (see [The wanted list and the search step](Prowlarr-and-Wanted-List#the-wanted-list-and-the-search-step)).

**History**
- Counters for collections, covers, matches, folder moves and imported downloads.
- **Downloads (intake)**: every download intake looked at, what it decided and where the book went.
- **Folder moves**: every move, from → to.
- **No match found**: books no metadata provider matched.
- **Managed collections**: collections shelfkeeper created or adopted.
- **Missing from your series**: the books you don't have yet, with **Search** and **Want** (see [Missing books in your series](Missing-Books) and [Prowlarr: search and download missing books](Prowlarr-and-Wanted-List)).
- **Sent to download (Prowlarr)**: every release sent to the download client, and whether it arrived (see [Prowlarr: search and download missing books](Prowlarr-and-Wanted-List)).

**Settings**
- **Appearance** sets the theme: **Light**, **Dark** or **Match system** (the default). The sun/moon button at the top right of every page switches between light and dark too. The choice is saved in your browser.
- **Notifications**: **Send test notification** sends one message to every target in `settings.notifications` (see [Notifications](Notifications)).
- **API tokens**: create and revoke tokens for scripts (see [API for scripts](API)).

The UI asks for the password whenever `WEBUI_PASSWORD` is set. Don't expose port 8585 to the internet. Put it behind your reverse proxy with authentication if you need remote access.
