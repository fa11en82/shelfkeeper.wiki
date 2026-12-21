<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Security and remote access

<p align="center"><img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docs/screenshots/login.png" alt="The login page" width="48%"> <img src="https://raw.githubusercontent.com/fa11en82/shelfkeeper/main/docs/screenshots/security.png" alt="Settings, General, Security" width="48%"></p>

> **shelfkeeper is best run locally**, on your home network, where only your own devices can reach it. It can
> rename and move your library's folders, change metadata, delete collections and read your download client and
> Audiobookshelf keys, so treat it like the *arr apps. **If you give it web access** (a reverse proxy, a tunnel or an
> open port), **it is strongly recommended that you make sure it's protected**: keep its login on, put it behind
> HTTPS, and preferably add a second layer in front of it (a VPN, or your proxy's or tunnel's own login).

## The login (1.28.0)

The web UI asks for a username and password. Set it up in **Settings → General → Security**:

| Setting | Choices |
|---|---|
| **Authentication** | **Forms (login page)**: a login page, then a session cookie. *Remember me* keeps you logged in for 30 days on that browser; the log-out button is in the top bar. **Basic (browser pop-up)**: the browser's own login box (close the browser to log out). **None (external)**: no login, only for when something in front of shelfkeeper already asks for one. |
| **Authentication required** | **Enabled**: every request needs the login. **Disabled for local addresses**: devices on your own network (private, loopback and link-local addresses) get in without logging in. |
| **Username / password** | One account. Saving any change here needs your current password. Changing the password logs out every other browser. |

**The first start** asks you to create the account before anything else. Older setups with
`WEBUI_USER` and `WEBUI_PASSWORD` in the environment keep working: that's the account until you save the Security
settings once, which moves it into shelfkeeper. After that the environment variables are no longer used.

**How the password is kept:** only as a salted hash (scrypt or PBKDF2) in `config/state/auth.json`, readable only by
the container's user. The session cookie is signed with a random key in `config/state/session.key`, is HttpOnly and
SameSite=Lax. Back both files up with the rest of `config/`; deleting `auth.json` brings back the first-start screen
(how to reset a forgotten password: stop the container, delete the file, start it, create the account again).

**Failed logins are slowed down:** after 5 wrong passwords in a row from one address, that address has to wait 30
seconds, then twice as long after each further 5 (at most 15 minutes). Each failure is logged with the address.

**API tokens** (Settings → Connections, see [API for scripts](API)) work instead of the login for scripts and apps,
whatever the Authentication setting. A token can't change the login, connections or backups.

## "Disabled for local addresses" behind a reverse proxy

Through a reverse proxy every request comes from the proxy's own address, which is local. So shelfkeeper treats a
request as local only when the proxy's address **and every address in `X-Forwarded-For`** are local. Visitors from
the internet still have to log in, as long as your proxy passes the visitor's address on (SWAG, Nginx Proxy Manager,
Traefik, Caddy and Cloudflare Tunnel do by default). If your proxy doesn't, keep **Enabled**.

## Giving it web access

If you need shelfkeeper away from home, in order of preference:

1. **A VPN** (WireGuard, Tailscale and the like) to your home network: nothing is exposed to the internet, and
   shelfkeeper stays a local app.
2. **A reverse proxy or tunnel with its own login in front**, for example SWAG or Nginx Proxy Manager with basic auth
   or Authelia/Authentik, or Cloudflare Tunnel with Cloudflare Access. Keep shelfkeeper's own login on as well, set to
   **Enabled**, not *Disabled for local addresses*.
3. **A reverse proxy with HTTPS and shelfkeeper's own login (Forms)** only. It works, but it's the least protection:
   a single password between the internet and your library.

Whichever you choose:

- **Never publish port 8585 straight to the internet** (no router port forward to it); without HTTPS the password
  and session cookie cross the network readable.
- **Don't choose Authentication: None** unless something in front of shelfkeeper asks for a login for every request.
- Use a **long, unique password**, not one you use for Audiobookshelf or anything else.
- Give scripts and dashboards an **API token** (read-only where they only read) instead of your password.
- Keep shelfkeeper **up to date**.
