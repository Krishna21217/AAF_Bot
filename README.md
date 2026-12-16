# AAF_Bot

Telegram auto-forward bot for forwarding messages from selected source chats to selected destination chats.

## Render deployment

Set the `API_ID`, `API_HASH`, `SESSION`, and `BOT_TOKEN` environment variables. The HTTP server starts before Telegram connects, so Render can reach `/healthz` even while Telegram is initializing. Set the Render health check path to `/healthz`; a cron monitor can request `https://<your-service>.onrender.com/healthz`.

The bot saves task configuration to Telegram Saved Messages and restores the newest copy at startup. Keep the user `SESSION` valid and do not delete the `#AUTO_CONFIG_DB` message in Saved Messages. Changes to sources and destinations are backed up as they are selected.

A cron request can reduce idle spin-down on a free Render web service, but it cannot guarantee zero 503s during deployments, platform incidents, or cold starts. For consistently available forwarding, use an always-on Render instance.
