# AAF_Bot

Telegram auto-forward bot for forwarding messages from selected source chats to selected destination chats.

## Render deployment

The included `render.yaml` configures a Python web service on the `main` branch, installs `requirements.txt`, runs `python -u main.py`, checks `/health`, and deploys each commit when the service is created or synced from this Blueprint. Provide the `API_ID`, `API_HASH`, `SESSION`, and `BOT_TOKEN` environment variables when prompted. Keep those values in Render's environment settings; do not commit them.

The HTTP server binds to `0.0.0.0` on Render's `PORT` (default `10000`) and starts before Telegram connects. `GET /`, `GET /health`, and the backward-compatible `GET /healthz` return `200 OK` without making Telegram API calls. For an existing Render service not managed by this Blueprint, set its health check path to `/health` and turn on **Auto-Deploy** for the `main` branch in Render's service settings; changing this file alone does not update a manually configured service.

Render's Free web services sleep after 15 minutes without incoming HTTP traffic. Telegram connections and bot activity do not keep the web service awake, so this bot may stop forwarding messages while the Free instance sleeps and wake when it receives a web request. There is no safe code-only fix for this platform limit; continuous operation requires an always-on paid service/worker.

The bot saves task configuration to Telegram Saved Messages and restores the newest copy at startup. Keep the user `SESSION` valid and do not delete the `#AUTO_CONFIG_DB` message in Saved Messages. Changes to sources and destinations are backed up as they are selected.

A cron request may wake a free Render service after it has spun down, but the first request can still be delayed or fail while Render starts the instance. Health checks cannot prevent platform/deployment outages or guarantee zero 503s; use an always-on instance if uninterrupted availability is required. `requirements.txt` lists the existing `aiohttp` and `telethon` runtime dependencies; no additional package is needed for the health endpoints.
