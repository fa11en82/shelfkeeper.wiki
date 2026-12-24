<!-- GENERATED from docs/ by build_wiki.py: edit docs/GUIDE.md or docs/SETUP.md in the repo, not this page -->

# Notifications

shelfkeeper can tell you when something happens. The easiest way to set it up is **Settings → Notifications** in the web UI: pick an agent, switch on **Enable agent**, fill in its settings, tick the **Notification types**, click **Test**, then **Save changes**. It's saved under `settings.notifications` in config.yml, where you can also write it by hand.

**Notification types** (`events:`):

| Type | Sent when |
|---|---|
| `import` | Intake put a download in the library (one message per check, listing every book). |
| `review` | A download, or a book in the review folder, is waiting for review (Downloads or Folders page). |
| `error` | A run, or the intake check, logged an error. The message holds the first 10 error lines. A config that stops loading is reported too, to the agents of the last config that worked. |
| `run` | A run finished, with how long it took and its result. Not sent for the 10-minute intake check. |
| `missing` | A book you don't have appeared in one of your series (see [Suggestions and missing books in your series](Missing-Books)). Not sent for what the first check finds. |
| `unreadable` | Audiobookshelf couldn't read a file (1.27.0): see *Files ABS can't read* below. A second message follows once it can. |

Without `events:`, an agent gets `import`, `review`, `error`, `missing` and `unreadable`. An agent with its own `events:` list gets `unreadable` only once it's added there (tick it in Settings → Notifications). (`grab` was for Prowlarr grabs, removed in 1.7.0; it's accepted and ignored.) Dry runs send nothing.

**Files ABS can't read** (1.27.0, `settings.scan_watch`, default on; *Unreadable-file alerts* in Settings → General).
When Audiobookshelf's scanner can't read an audio file (a damaged download, or a tag its ffmpeg rejects, such as an
empty tag or a broken chapter list), it logs an error and leaves the book out of the library, or the file out of the
book's tracks, and tells no one. On every run, the 10-minute download check included, shelfkeeper reads Audiobookshelf's
log of the day and sends an `unreadable` notification the first time a file is reported: its name, library, path and
Audiobookshelf's reason. It's sent once per file, not on every hourly scan. When a later scan of that library no longer
reports it and the file is a track of a book in the library, or it's gone from the library folder (moved, renamed or
deleted), a follow-up says so. A file still unreadable after 30 days is no longer followed. Reading the log needs an
**admin** API key (the key shelfkeeper uses for everything else); with another key the check logs a warning and stays
off. The first run after the update only learns what's in the log, without notifying. Files are kept in `state.json`
under `scan_watch`. Fixing the file is up to you (for example remux it with ffmpeg); shelfkeeper doesn't touch it. Files that aren't there any more aren't reported (1.34.0): the original files of a book
shelfkeeper merged (ABS may log them as "No such file or directory" while it rescans), and any file ABS reports
that way whose library folder is there but the file isn't (moved or renamed). Reports like that from before the
update are dropped quietly.

**Agents** (the ones the *arr apps and Seerr offer, plus Apprise). Required settings in bold:

| Agent (`type:`) | Settings | Notes |
|---|---|---|
| Discord (`discord`) | **`webhook`**, `username`, `avatar_url`, `embed`, `webhook_import`, `webhook_review`, `webhook_error`, `webhook_run`, `webhook_missing`, `webhook_unreadable` | `embed: true` sends a coloured card (green import, orange review, red error) instead of text. Without `avatar_url` the bot shows the shelfkeeper icon (1.25.0). `webhook_<type>` sends that notification type to another channel (1.25.0); a type without one uses `webhook` |
| Email (`email`) | **`host`**, `port`, `security` (`starttls` default, `ssl`, `none`), `username`, `password`, **`from`**, `sender_name`, **`to`** (one or more) | Plain text and HTML. Gmail and similar need an app password |
| Gotify (`gotify`) | **`url`**, **`token`** (an application token), `priority` | Markdown; errors priority 8, the rest 5 |
| LunaSea (`lunasea`) | **`webhook`** (a device or user webhook), `profile` | |
| ntfy (`ntfy`) | **`topic`**, `url` (default ntfy.sh), `token` or `username`/`password`, `priority`, `tags` | Errors priority 4 |
| Pushbullet (`pushbullet`) | **`access_token`**, `channel_tag` | |
| Pushover (`pushover`) | **`app_token`**, **`user_key`**, `priority`, `device`, `sound` | HTML; errors priority 1 |
| Slack (`slack`) | **`webhook`** (an Incoming Webhook) | |
| Telegram (`telegram`) | **`bot_token`** (from @BotFather), **`chat_id`**, `thread_id` (a topic in a group), `silent` | |
| Webhook (`webhook`) | **`url`**, `auth_header`, `payload`, `headers` | See below |
| Apprise (`apprise`) | **`url`** (an Apprise API server), `key` or `urls`, `tag`, `token` | Reaches 100+ more services |

Every agent also takes `enabled: false` (keep it, send nothing; the **Enable agent** switch), `name:` (a label in the log) and `events:`. An agent can be listed more than once (two Discord channels, say); the Settings page edits the first of each type and leaves the others as they are.

**Discord: a channel per notification type (1.25.0).** One Discord agent can post each type to its own channel; the
types still have to be in `events:`. In **Settings → Notifications** these are the *Webhook for …* fields, and **Test**
sends one message to each webhook:

```yaml
    - type: discord
      webhook: ${DISCORD_WEBHOOK}                  # errors and everything without its own webhook
      webhook_import: ${DISCORD_IMPORT_WEBHOOK}    # Imported
      webhook_review: ${DISCORD_IMPORT_WEBHOOK}    # Needs review
      events: [import, review, error]
```

**Webhook payload.** Without `payload`, the webhook gets `{"event", "title", "lines", "text"}`. With it, you write the JSON yourself, and `{{event}}`, `{{subject}}`, `{{message}}` and `{{lines}}` (a JSON list) are filled in, the way Seerr's webhook works:

```yaml
    - type: webhook
      url: https://example.local/hook
      auth_header: Bearer ${HOOK_TOKEN}
      payload: '{"app": "shelfkeeper", "type": "{{event}}", "title": "{{subject}}", "body": "{{message}}"}'
```

Written by hand:

```yaml
settings:
  notifications:
    - type: discord
      webhook: ${DISCORD_WEBHOOK}
      embed: true
    - type: telegram
      bot_token: ${TELEGRAM_BOT_TOKEN}
      chat_id: "123456789"
      events: [import, review, error]
    - type: email
      host: smtp.gmail.com
      username: me@gmail.com
      password: ${SMTP_PASSWORD}
      from: me@gmail.com
      to: [me@gmail.com]
      events: [error]
    - type: ntfy
      topic: shelfkeeper
      enabled: false
```

- Keep tokens and passwords in `.env` and write `${VAR}`, like the ABS token; the Settings page shows `${VAR}` as it is, never the value. Failed sends are logged without the URL, because it usually holds a token.
- Discord, ntfy, Gotify and Apprise get Markdown; Pushover, Telegram and email get HTML; Slack gets its own bold; LunaSea, Pushbullet and webhooks get plain text.

Logs are in `config/logs/shelfkeeper.log`, and in `docker compose logs -f shelfkeeper`. For more detail, tick **Verbose** on the Log page (1.20.0): debug lines (every catalog request and decision, shown grey) go to the log and its files until you untick it, or for 24 hours at most; it lasts over a restart (`config/state/logging.json`). **Without debug lines** in the level menu hides them again. A command-line run takes `--debug` instead.
