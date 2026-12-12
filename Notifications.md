<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Notifications

shelfkeeper can tell you when something happens. Add targets under `settings:`; each one picks its events.

| Event | Sent when |
|---|---|
| `import` | Intake put a download in the library (one message per check, listing every book). |
| `review` | A download is waiting under **Needs review** on the Dashboard. |
| `error` | A run, or the intake check, logged an error. The message holds the first 10 error lines. A config that stops loading is reported too, to the targets of the last config that worked. |
| `run` | A run finished, with how long it took and its result. Not sent for the 10-minute intake check. |
| `missing` | A book you don't have appeared in one of your series (see [Missing books in your series](Missing-Books)). Not sent for what the first check finds. |
| `grab` | A release was sent to the download client from a Prowlarr search (see [Prowlarr: search and download missing books](Prowlarr-and-Wanted-List)). |

Without `events:`, a target gets `import`, `review`, `error`, `missing` and `grab`. Dry runs send nothing.

```yaml
settings:
  notifications:
    - type: discord
      webhook: ${DISCORD_WEBHOOK}
    - type: ntfy
      topic: shelfkeeper              # https://ntfy.sh/shelfkeeper, or your own server:
      # url: https://ntfy.example.com
      # token: ${NTFY_TOKEN}          # or username: / password:
      # priority: 3                   # 1-5; errors default to 4
      events: [import, review, error, run, missing]
    - type: pushover
      app_token: ${PUSHOVER_APP_TOKEN}
      user_key: ${PUSHOVER_USER_KEY}
      # priority: 0                   # errors default to 1; device: and sound: are optional
    - type: apprise                   # an Apprise API server: reaches Slack, Telegram, Gotify, email and 100+ more
      url: http://apprise:8000
      key: shelfkeeper                # a saved Apprise config (optional tag: limits it), or instead:
      # urls: "tgram://bot-token/chat-id, mailto://user:pass@example.com"
      # token: ${APPRISE_TOKEN}       # if the Apprise server wants one
    - type: webhook                   # your own endpoint: POSTs {event, title, lines, text} as JSON
      url: http://example.local/hook
      # headers: { Authorization: "Bearer ${HOOK_TOKEN}" }
      events: [error]
```

- Keep tokens in `.env` and use `${VAR}`, like the ABS token. Failed sends are logged without the URL, because it usually holds a token.
- `name:` (optional) labels a target in the log.
- Discord, ntfy and Apprise get Markdown, Pushover gets the same text as HTML, and the webhook gets plain text.
- To check your targets, save the config and click **Send test notification** on the Settings tab.

Logs are in `config/logs/shelfkeeper.log`, and in `docker compose logs -f shelfkeeper`. Add `--debug` to a command-line run for more detail.
