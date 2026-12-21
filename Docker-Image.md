# Docker image

## Where to get it

Published for **amd64** and **arm64** (so it also runs on a Raspberry Pi 4/5 or an ARM NAS):

| Registry | Image |
|---|---|
| Docker Hub | [`fa11en82/shelfkeeper`](https://hub.docker.com/r/fa11en82/shelfkeeper) |
| GitHub Container Registry | `ghcr.io/fa11en82/shelfkeeper` |

| Tag | Follows |
|---|---|
| `latest` | The newest release |
| `1.3` | The newest `1.3.x` (fixes only) |
| `1.3.0` | Exactly that release |

Pin `major.minor` (for example `fa11en82/shelfkeeper:1.3`) if you want fixes but no new features without choosing to. Update with `docker compose pull && docker compose up -d`; your `config/` folder is kept. Releases are listed on the [repository's tags](https://github.com/fa11en82/shelfkeeper/tags).

## docker-compose.yml explained

```yaml
services:
  shelfkeeper:
    image: fa11en82/shelfkeeper:latest
    container_name: shelfkeeper
    user: "1000:1000"                     # the owner of ./config and of the library folders
    ports:
      - 8585:8585                         # the web UI
    environment:
      - TZ=Etc/UTC                        # your time zone: scheduled runs use it
      - ABS_URL=http://audiobookshelf:80  # how shelfkeeper reaches ABS
      - ABS_TOKEN=${ABS_TOKEN}            # from .env
    volumes:
      - ./config:/config                  # config, state, logs, covers
      # - /srv/audiobooks:/audiobooks     # the library: SAME container path as in ABS (folder correction, intake, bulk import)
      # - /srv/books:/ebooks:ro          # optional: the Calibre library CWA runs (Ebooks), read-only
      # - /srv/cwa-ingest:/cwa-ingest     # optional: CWA's ingest folder (ebook downloads)
      # - /mnt/nas/artwork:/artwork:ro    # optional: an artwork source (Covers & artwork page)
      # - /srv/downloads:/downloads       # downloads (intake)
      # - /srv/old-books:/import          # a folder to bulk import from
    restart: unless-stopped
```

- **`user:`** must be able to write `./config`, and for folder correction, intake and bulk import, the library folders. Find the IDs with `id` on the host, or `ls -n` on the library.
- **The library mount** must use the same container path as your Audiobookshelf container (for example both `/audiobooks`), or set `folders.path_map` / `intake.library_path`. ABS reports book paths as it sees them.
- **Same Docker network as ABS?** Use `ABS_URL=http://audiobookshelf:80` (the service name and ABS's internal port). Otherwise use the host's address and ABS's published port, for example `http://192.0.2.10:13378`.

## Environment variables

| Variable | Default | |
|---|---|---|
| `ABS_URL`, `ABS_TOKEN` | none | Used by the example config's `abs:` section |
| `WEBUI_USER`, `WEBUI_PASSWORD` | none | Optional, from before 1.28.0: the login account until you save **Settings → General → Security** once. New setups create the account in the web UI instead ([Security](Security)) |
| `WEBUI_PORT` | `8585` | The port inside the container |
| `TZ` | `UTC` | Time zone for schedules and log times |
| `SHELFKEEPER_CONFIG` | `/config/config.yml` | Another config path |
| anything else | | Available to the config as `${NAME}`, e.g. `CLIENT_API_KEY`, `MAM_ID`, `DISCORD_WEBHOOK`, `PROWLARR_API_KEY` |

Put secrets in a `.env` file next to `docker-compose.yml` (`NAME=value`, one per line) and pass them as `NAME=${NAME}`. Keep `.env` private.

## Build it yourself

```bash
git clone https://github.com/fa11en82/shelfkeeper.git && cd shelfkeeper
# in docker-compose.yml, replace the image: line with: build: .
docker compose up -d --build
```

The image is `python:3.12-slim` with shelfkeeper and its few Python dependencies. It needs no ffmpeg: audio work is done by Audiobookshelf's own tools. The libraries and their licenses are listed under [Licenses](Licenses); the image includes mutagen, which is GPL-2.0-or-later.

## Remote access

shelfkeeper is best run locally. If you give it web access, it is strongly recommended that you make sure it's protected. Don't publish port 8585 to the internet: use a VPN, or a reverse proxy with HTTPS and its own login in front of it, and keep shelfkeeper's own login on. Details: [Security and remote access](Security).
