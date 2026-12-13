# Commands

The container normally runs the web UI and the scheduler together (`--web`, the image's default). Everything below is also available from the web UI, which is the better place while the container is running: it makes sure two runs never overlap.

## One-off runs

Run these from the folder with `docker-compose.yml`. `run --rm` starts a second, temporary container with the same settings and removes it afterwards.

```bash
docker compose run --rm shelfkeeper --run                       # run the main run's steps once now (not folders)
docker compose run --rm shelfkeeper --run --book "Frank Herbert/Dune"  # update this book's metadata (repeatable; add --dry-run to preview)
docker compose run --rm shelfkeeper --run --folder "Star Wars Saga"   # fix the books in this folder (repeatable; add --dry-run to preview)
docker compose run --rm shelfkeeper --run --dry-run             # preview: log only, change nothing
docker compose run --rm shelfkeeper --run --only intake         # one step; repeat --only for several
docker compose run --rm shelfkeeper --run --library "Audiobooks"   # one library; repeatable
docker compose run --rm shelfkeeper --run --debug               # more detail in the log
docker compose run --rm shelfkeeper --reset-covers              # restore every original cover, then exit
docker compose run --rm shelfkeeper --undo-moves                # move back the last run's folder moves, then exit
docker compose run --rm shelfkeeper --conflicts                 # list books whose folder was taken, comparing the two copies
docker compose run --rm shelfkeeper --resolve-conflict "_unorganized/Book [ASIN]" --keep new   # or --keep old
```

| Option | What it does |
|---|---|
| `--run` | Run once and exit |
| `--dry-run` | Log what would change, change nothing (overrides `dry_run: false` for this run) |
| `--only STEP` | Only this step: `intake metadata folders files collections covers missing search`. Repeatable. Without it, a run does the main run's steps: steps with their own times or `manual` (metadata and folders, by default) are left out |
| `--book PATH` | Metadata matching and cleanup for the book(s) in this folder, relative to the library folder or a full path. Repeatable. Implies `--only metadata` |
| `--folder PATH` | Folder correction for the books in this folder, relative to the library folder or a full path. Repeatable. Implies `--only folders` |
| `--library NAME` | Only this library. Repeatable |
| `--reset-covers` | Put every cover shelfkeeper changed back to its original. Follows `dry_run` in the config |
| `--undo-moves` | Reverse the most recent run that moved folders. Repeat to go further back. Follows `dry_run` |
| `--conflicts` | List the books waiting in the review folder because their folder was already taken, with both copies compared (length, bitrate, codec, files, size) and a suggestion, then exit (1.9.4) |
| `--resolve-conflict PATH --keep new\|old` | Resolve one: `new` replaces the library copy with the review copy, `old` removes the review copy (ABS entry and files). PATH is the review-folder path or the folder it wanted. Follows `dry_run` |
| `--debug` | Debug-level logging |
| `--config PATH` | Another config file (default `/config/config.yml`, or `SHELFKEEPER_CONFIG`) |
| `--web` | Start the web UI and the scheduler (what the container does by default) |

Exit code: `0`, or `2` when the config can't be loaded.

## Everyday Docker commands

```bash
docker compose up -d                          # start (or apply changes to docker-compose.yml)
docker compose pull && docker compose up -d   # update to the newest image
docker compose logs -f shelfkeeper            # follow the log
docker compose restart shelfkeeper            # restart
docker compose down                           # stop and remove the container (config/ is kept)
```

## From the web UI or a script

The Dashboard's **Run now** does the same as `--run` with your choice of steps, library and dry run, and the **Jobs** list runs or pauses any scheduled job. Scripts can do it all through the [API](API), for example:

```bash
curl -X POST -H "Authorization: Bearer sk_..." -H "Content-Type: application/json" \
     -d '{"only": ["collections", "covers"], "dry_run": false}' http://shelfkeeper:8585/api/run
```
