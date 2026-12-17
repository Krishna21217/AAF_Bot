# AAF_Bot

Telegram auto-forward bot for forwarding messages from selected source chats to selected destination chats.

## Render deployment

Set the `API_ID`, `API_HASH`, `SESSION`, and `BOT_TOKEN` environment variables. The HTTP server binds to `0.0.0.0` on Render's `PORT` (default `10000`) and starts before Telegram connects. `GET /`, `GET /health`, and the backward-compatible `GET /healthz` return `200 OK` without making Telegram API calls. Set the Render health check path to `/health`; a cron monitor can request `https://<your-service>.onrender.com/health`.

The bot saves task configuration to Telegram Saved Messages and restores the newest copy at startup. Keep the user `SESSION` valid and do not delete the `#AUTO_CONFIG_DB` message in Saved Messages. Changes to sources and destinations are backed up as they are selected.

A cron request may wake a free Render service after it has spun down, but the first request can still be delayed or fail while Render starts the instance. Health checks cannot prevent platform/deployment outages or guarantee zero 503s; use an always-on instance if uninterrupted availability is required. `requirements.txt` lists the existing `aiohttp` and `telethon` runtime dependencies; no additional package is needed for the health endpoints.
