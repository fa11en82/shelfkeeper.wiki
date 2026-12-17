<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# First run and going live

1. Go to **Settings → Config file** (the Config tab before 1.21.0).
2. Under `libraries:`, change `Audiobooks` to the exact name of your library in ABS. Add more libraries the same way if you have them.
3. Delete or comment out the examples you don't want: collections, overlays, cleanup rules.
4. Click **Validate**. It checks the config without saving and names the setting that has a problem.
5. Click **Save**. The previous version is kept as `config.yml.bak`.
6. Open **Runs & jobs**, leave **Dry run** (top bar) ticked, and click **Run**.
7. Read the **Log**. Every change it would make is listed as `[dry-run] ...`. Nothing in ABS or on disk has changed.

Repeat until the log shows what you want.

## Going live

1. In the config, set `dry_run: false` and save.
2. Scheduled runs (`settings.schedule`, default `03:00`) now make real changes. With `run_on_start: true`, a run also happens when the container starts.

   To run a step on times of its own instead of in the main run, list it under `step_schedules`, for example the missing-books check at another hour:
   ```yaml
   settings:
     schedule: ["03:00"]
     step_schedules:
       missing: "05:30"          # one time, or a list: ["01:00", "13:00"]
       covers: ["01:00", "13:00"]
   ```
   Those steps then leave the main run. Intake has its own `interval_minutes`, so it can't be listed.

   Instead of times, a step can be `manual` (it runs only when you start it: **Run now** on its job, or `--only STEP`) or `run` (it stays in the main run). **Metadata and folders are `manual` by default**, and they only change the books and folders you point them at (see [Metadata](Metadata) and [Folder correction](Folder-Correction)). New downloads that intake files are still put in the right place straight away.
3. To try one live run first, untick **Dry run** in the top bar, click **Run** on **Runs & jobs**, and tick it again afterwards. Since 1.24.1 the switch is the `dry_run` setting itself: while it's off, scheduled runs and the download check are live too.

Each run goes through the steps in this order: **intake → metadata → folders → files → collections → covers → missing → search**. A step runs only if its section is in the config. Intake also runs on its own every few minutes (see [Intake: importing downloads](Intake)).
