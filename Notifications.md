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

Without `events:`, an agent gets `import`, `review`, `error` and `missing`. (`grab` was for Prowlarr grabs, removed in 1.7.0; it's accepted and ignored.) Dry runs send nothing.

**Agents** (the ones the *arr apps and Seerr offer, plus Apprise). Required settings in bold:

| Agent (`type:`) | Settings | Notes |
|---|---|---|
| Discord (`discord`) | **`webhook`**, `username`, `avatar_url`, `embed`, `webhook_import`, `webhook_review`, `webhook_error`, `webhook_run`, `webhook_missing` | `embed: true` sends a coloured card (green import, orange review, red error) instead of text. Without `avatar_url` the bot shows the shelfkeeper icon (1.25.0). `webhook_<type>` sends that notification type to another channel (1.25.0); a type without one uses `webhook` |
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
