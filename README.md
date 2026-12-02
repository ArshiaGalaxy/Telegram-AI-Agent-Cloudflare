# Telegram AI Agent — Cloudflare Workers

A single-user AI agent that lives entirely in **one `worker.js`** on Cloudflare Workers — no npm dependencies, no build step, free-tier friendly. It chats, searches the web, manages channels, publishes media, runs scheduled and recurring jobs, and ships with a built-in **Mini App admin panel**.

Works with **Telegram** and **Bale** (بله) out of the box.

<div align="center">

**Quick download — no clone needed**

[![Download worker.js](https://img.shields.io/badge/Download-worker.js-2CA5E0?style=for-the-badge&logo=github&logoColor=white)](https://raw.githubusercontent.com/ArshiaGalaxy/Telegram-AI-Agent-Cloudflare/main/worker.js)
[![Download ZIP](https://img.shields.io/badge/Download-Repository%20ZIP-2088FF?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ArshiaGalaxy/Telegram-AI-Agent-Cloudflare/archive/refs/heads/main.zip)
[![Deploy to Cloudflare](https://img.shields.io/badge/Deploy-Cloudflare%20Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://deploy.workers.cloudflare.com/?url=https%3A%2F%2Fgithub.com%2FArshiaGalaxy%2FTelegram-AI-Agent-Cloudflare)

Direct links: [worker.js](https://raw.githubusercontent.com/ArshiaGalaxy/Telegram-AI-Agent-Cloudflare/main/worker.js) · [whole repo as ZIP](https://github.com/ArshiaGalaxy/Telegram-AI-Agent-Cloudflare/archive/refs/heads/main.zip)

</div>

> Full Persian documentation (راهنمای کامل فارسی): **[README-fa.md](README-fa.md)**

---

## Highlights

- **Two messengers, one agent** — Telegram and Bale behave identically: chat, memory, tools, channels.
- **Multi-channel management** (up to 6 channels from both messengers): post, edit, delete, pin, schedule (text *and* media), read messages.
- **Robust media publishing** — server-side copy via `file_id`, internet-URL downloads up to 20 MB with anti-SSRF guards, and a **cross-platform bridge**: a photo received in Telegram is downloaded and re-uploaded (multipart) to a Bale channel — fixes Bale's `failed to get HTTP URL content` failure.
- **Scheduled posts, including media** — "post this photo in 5 minutes" works end-to-end: the scheduler tool accepts `file_id`/URL plus caption, a per-minute cron (Asia/Tehran) executes on time, failed runs retry up to 10 times and report errors to the admin.
- **Custom cron jobs** — run any prompt every X minutes (min 5) or daily at a fixed Tehran time; managed from chat or the Mini App "Auto" tab, with run-now testing and per-job target (Telegram/Bale).
- **Keyless web search** — DuckDuckGo by default; Tavily / Brave / Google Custom Search with keys; self-hosted SearXNG (compatible with `vksco/free-web-search`) with automatic DuckDuckGo fallback.
- **Human-in-the-loop safety** — the model never touches a channel directly; every channel action requires your confirmation button (prompt-injection defense).
- **No silent deaths** — resumable job machine (checkpointed in KV) + per-minute cron watchdog; every run ends with an answer or a readable Persian error with cause and fix.
- **Memory you control** — browse every `MEMORY_DB` key grouped by type and delete single keys, groups, or the whole database from the Mini App "Memory" tab.
- **Telegram channel history** — for public channels (`@username`) the backlog from before the bot existed is read via `t.me/s/<username>`, stored and fed to the model (`read_channel` with `source=web`).
- **Multi-provider LLMs with automatic fallback** — active model, then other models of the same provider, then other providers (up to 6 attempts); keys are always masked in the UI.
- **Rich Telegram formatting** — bold, italic, underline, strikethrough, links, spoilers, code blocks, quotes; model Markdown/HTML is normalized automatically, with parse-mode fallback so messages are never lost.

## Repository layout

| File | Purpose |
| --- | --- |
| `worker.js` | The entire bot + Mini App in one file (zero dependencies) |
| `wrangler.toml` | Workers config: two KV bindings + every-minute cron trigger |
| `README.md` | This page (English) |
| `README-fa.md` | Complete Persian guide and code notes |

## Quick start

1. `npm install -g wrangler && wrangler login`
2. Create two KV namespaces and paste their IDs into `wrangler.toml`:
   `wrangler kv namespace create CONFIG_DB` and `wrangler kv namespace create MEMORY_DB`
3. Set the secrets (table below) with `wrangler secret put <NAME>`.
4. `wrangler deploy` and note your worker URL.
5. Add the bot as channel admin — being admin with **send-messages** permission is enough (edit/delete/pin only needed for those tools).
6. Open `https://<worker-url>/setup?key=<ADMIN_PASSWORD>` to attach the Telegram webhook; the panel lives at `https://<worker-url>/app`.
7. Bale (optional): create a bot with `@BotFather` inside Bale, store token + numeric admin id in the panel, press "Test Bale connection" then "Connect Bale webhook", and add your Bale channel (the numeric channel id arrives by DM after the first channel message).

### Secrets

| Secret | Purpose |
| --- | --- |
| `BOT_TOKEN` | Telegram bot token from @BotFather |
| `ADMIN_PASSWORD` | Password for the Mini App and the `/setup` route |
| `ALLOWED_USER_ID` | Numeric id of the single allowed Telegram user |
| `WEBHOOK_SECRET` | Random string validating webhooks (e.g. `openssl rand -hex 32`) |
| `BALE_TOKEN` (optional) | Bale bot token — if not stored in the panel |
| `BALE_USER_ID` (optional) | Numeric Bale admin id — if not stored in the panel |

Panel-stored values take priority over the optional Bale secrets.

### wrangler.toml

```toml
name = "telegram-ai-agent"
main = "worker.js"
compatibility_date = "2024-09-23"

[triggers]
crons = ["* * * * *"]   # every minute: scheduled posts, cron jobs, watchdog

[[kv_namespaces]]
binding = "CONFIG_DB"
id = "<KV_NAMESPACE_ID>"

[[kv_namespaces]]
binding = "MEMORY_DB"
id = "<KV_NAMESPACE_ID>"
```

No `compatibility_flags` are required — the code deliberately avoids `global_fetch_strictly_public` (not available in all wrangler/dashboard versions); long agent runs survive via checkpointed jobs and the cron watchdog.

## Model tools (14)

| Tool | Purpose |
| --- | --- |
| `save_memory` / `delete_memory` | Long-term memory (max 100 items, 300 chars each) |
| `web_search` | Web search (engine configurable in the panel) |
| `fetch_webpage` | Read a public web page (max 2 MB, anti-SSRF) |
| `read_channel` | Read channel messages: bot-observed history + pre-existing backlog of public Telegram channels (`source=web`) |
| `list_channels` | Configured channels + Telegram/Bale connection status |
| `channel_post` | Request **immediate** text post (HTML) — "right now" only |
| `channel_edit` / `channel_delete` / `channel_pin` | Edit / delete / pin a channel message (by `message_id`) |
| `channel_schedule` | Schedule for the **future** — text (`text`) *or media* (`source` = `file_id` or URL, `caption`); relative times are computed from the current-time note injected into the prompt |
| `channel_media_post` | Request immediate media post (photo/video/file/audio) from `file_id` or internet URL + caption |
| `send_file` | Send media/file directly to the user in DM (no confirmation): URL download (≤ 20 MB) or `file_id` |
| `cron_jobs` | Manage custom recurring prompt jobs: list / create / toggle / delete |

With multiple channels configured, each target channel produces its own separately-confirmed request.

## Security model

- The model has **no access to `CONFIG_DB`**; tools only touch `MEMORY_DB`.
- Nothing is ever posted to a channel without the user's confirmation button.
- Tokens/keys never appear in messages or logs; API responses always mask them (`sk-…abcd`).
- `/api/*` is protected by the admin password (+ optional signed initData); 5 wrong attempts = 10-minute IP lock.
- Telegram webhook validated by secret header; Bale webhook by secret path segment (`/webhook/bale/<WEBHOOK_SECRET>`).
- Tool fetches refuse local/private/link-local/`*.internal`/IPv4-mapped targets (anti-SSRF).

## What's new

- Scheduled **media** posts end-to-end (`channel_schedule` accepts `file_id`/URL + caption; per-minute cron executes; Mini App shows and cancels them).
- Cross-platform media bridge Telegram ↔ Bale (byte download + multipart upload, ASCII-safe filenames, layered send fallback).
- `send_file` tool for direct DM file delivery.
- Custom cron jobs with Mini App management ("Auto" tab).
- Manual `MEMORY_DB` cleanup from the Mini App ("Memory" tab, `GET/DELETE /api/storage`).
- Public Telegram channel history scraping (`t.me/s/<username>`).
- Resumable job machine + cron watchdog — no more silent stops, including Bale's ~20 s connection cut.

## License

MIT — see [LICENSE](LICENSE).
