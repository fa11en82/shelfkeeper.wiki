<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Installation

1. On the Docker host, make a folder and download the compose file:
   ```bash
   mkdir shelfkeeper && cd shelfkeeper
   curl -fsSLO https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docker-compose.yml
   ```
   It uses the published image `fa11en82/shelfkeeper:latest` (Docker Hub, amd64 and arm64). To build from source instead, clone the repo and replace `image:` with `build: .`.
2. Create a file named `.env` next to `docker-compose.yml`:
   ```
   ABS_TOKEN=paste-your-abs-api-key-here
   ```
   Keep this file private. It is not part of the repository.
3. Open `docker-compose.yml` and check these settings:
   - `ABS_URL`: the address shelfkeeper uses to reach ABS, for example `http://<abs-host>:13378`. If both containers are on the same Docker network, use `http://audiobookshelf:80`.
   - `TZ`: your time zone (for example `Europe/London`). Scheduled runs use it.
   - `user:`: the user and group IDs that own `./config` and the library folders, for example `"1000:1000"`.
   - `volumes:`: add the library (and, for intake, the download folder) when you need those features. See [Intake: importing downloads](Intake) and [Folder correction](Folder-Correction).
4. Start it:
   ```bash
   docker compose up -d
   ```
   To update later: `docker compose pull && docker compose up -d`. Your `config/` folder is kept.
5. Open `http://<docker-host>:8585`. The first time, it asks you to create the login account (username and password); after that it shows the login page. How the login works: [Security and remote access](Security).

> **shelfkeeper is best run locally**, on your home network. If you give it web access, it is strongly recommended that you make sure it's protected: see [Security and remote access](Security).

On first start, shelfkeeper writes an example `config/config.yml` with `dry_run: true`.
