# Telegram AI Agent on Cloudflare Workers

A personal Telegram AI agent that runs on **Cloudflare Workers**. It connects to OpenAI-compatible LLM providers, can search and read web pages, keeps short- and long-term memory, and can manage a Telegram channel through explicit user confirmation.

> [فارسی](README-fa.md)

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/ArshiaGalaxy/Telegram-AI-Agent-Cloudflare)

## Features

- Telegram bot webhook hosted on Cloudflare Workers.
- OpenAI-compatible provider support; configure the base URL, API key (optional), and model names in the Mini App.
- Web search providers: DuckDuckGo, Tavily, Brave, Google Programmable Search, and self-hosted SearXNG.
- Fetch and extract text from public web pages.
- Short conversation history and persistent long-term memory in Cloudflare KV.
- Optional image/audio handling when the selected provider/model supports the required capability.
- Telegram channel tools: read recent stored posts, draft posts, edit, delete, pin, and schedule posts.
- Channel-changing actions require a confirmation tap in Telegram.
- Persian RTL management Mini App at `/app`.
- Scheduled-post processing through a one-minute Cron Trigger.

## Architecture

- `worker.js`: Worker, Telegram webhook, Mini App, provider integration, tools, and scheduled-task processor.
- `CONFIG_DB`: provider settings, active model, search settings, and channel configuration.
- `MEMORY_DB`: chat history, long-term memory, pending confirmations, channel history, and scheduled posts.
- Worker secrets: Telegram token, admin password, allowed Telegram user ID, and webhook secret.

## Requirements

- A Cloudflare account with Workers and Workers KV enabled.
- Node.js and npm (for the Wrangler CLI).
- A Telegram bot token from [@BotFather](https://t.me/BotFather).
- Your numeric Telegram user ID.
- An API key and model from an OpenAI-compatible provider, unless you use a provider that does not require a key.

Cloudflare plan limits apply. The Worker does not make an LLM provider free; provider pricing, rate limits, and free quotas are separate.

## Deploy

### Option A — Deploy button

1. Click **Deploy to Cloudflare** and sign in to Cloudflare/GitHub when prompted.
2. Review the Worker name and repository settings, then complete the deployment flow. Cloudflare reads `wrangler.toml` and can provision the two KV namespaces declared by this project.
3. After deployment, add the four required Worker secrets (`BOT_TOKEN`, `ADMIN_PASSWORD`, `ALLOWED_USER_ID`, and `WEBHOOK_SECRET`) in the Worker Settings → Variables and Secrets area.
4. Continue with [Configure Telegram](#configure-telegram) to set the webhook and finish setup.

The button imports the public repository into your GitHub account and deploys it through Workers Builds. It does **not** create a Telegram bot, generate credentials, or configure your LLM provider. Keep all secrets private.

### Option B — Wrangler CLI

Clone the repository:

```bash
git clone https://github.com/ArshiaGalaxy/Telegram-AI-Agent-Cloudflare.git
cd Telegram-AI-Agent-Cloudflare
npm install -g wrangler
wrangler login
```

Create the two KV namespaces:

```bash
wrangler kv namespace create CONFIG_DB
wrangler kv namespace create MEMORY_DB
```

Copy the IDs printed by Wrangler into the matching `[[kv_namespaces]]` entries in `wrangler.toml`, replacing the placeholder IDs.

Set the required secrets. Wrangler prompts for each value; do not put real secrets in `wrangler.toml` or commit them:

```bash
wrangler secret put BOT_TOKEN
wrangler secret put ADMIN_PASSWORD
wrangler secret put ALLOWED_USER_ID
wrangler secret put WEBHOOK_SECRET
```

- `BOT_TOKEN`: token from BotFather.
- `ADMIN_PASSWORD`: strong password for the management Mini App and `/setup`.
- `ALLOWED_USER_ID`: your numeric Telegram user ID. Only this Telegram account can use the agent.
- `WEBHOOK_SECRET`: a random secret string used to validate Telegram webhook requests. Generate one, for example, with `openssl rand -hex 32`.

Deploy:

```bash
wrangler deploy
```

Keep the deployed Worker URL; it will look like `https://telegram-ai-agent.<your-subdomain>.workers.dev`.

## Configure Telegram

1. Open BotFather and create a bot (or use an existing bot). Save its token as `BOT_TOKEN`.
2. Add the bot to your Telegram channel and promote it to administrator. Grant the permissions needed for posting, editing, deleting, and pinning.
3. Open this URL in a browser, replacing the host and password:

   ```text
   https://YOUR-WORKER.workers.dev/setup?key=YOUR_ADMIN_PASSWORD
   ```

   A successful response says that the webhook was configured. Keep this URL private: it contains the admin password. Do not share it or publish it in screenshots.

4. Open your bot in Telegram and send `/start`.
5. Open the management Mini App. It is also available at:

   ```text
   https://YOUR-WORKER.workers.dev/app
   ```

6. Enter your `ADMIN_PASSWORD` when prompted.

## Configure an LLM provider

In the Mini App's settings tab:

1. Add a provider with a name and an OpenAI-compatible **Base URL**.
2. Enter the API key if required. If the provider does not require authentication, enable the no-API-key option.
3. Add the exact model identifier(s) accepted by that provider.
4. Select the active provider and default model, then save.

The Worker calls the provider's `/chat/completions` endpoint. A typical Base URL ends in `/v1`, for example `https://api.example.com/v1`. Follow your provider's own documentation; not every service that resembles the OpenAI API implements tool calling or multimodal input.

## Configure web search

The management Mini App supports:

- **DuckDuckGo** — default option; no API key configured in this project.
- **Tavily** — requires a Tavily API key.
- **Brave Search** — requires a Brave Search API key.
- **Google** — requires a Programmable Search API key and Search Engine ID (CX).
- **SearXNG** — requires a publicly reachable SearXNG instance URL. The `/search` path is added automatically.

If SearXNG is unavailable, the Worker has a DuckDuckGo fallback for that search path.

## Configure the channel

In the Mini App's channel tab:

1. Enter the channel username (for example `@my_channel`) or numeric channel ID.
2. Save it and run **Test connection**.
3. Confirm that the bot is an administrator and has the required permissions.

The bot only stores channel posts it receives after it has been added and configured; it cannot reconstruct older channel history.

## How channel confirmations work

When you ask the agent to post, edit, delete, pin, or schedule something, it creates a preview/request and sends confirmation controls to the authorized user. The channel action is performed only after you confirm it. Do not treat a generated preview as a completed channel action.

Scheduled posts are checked by the Cron Trigger every minute. Times without an explicit timezone are interpreted as Tehran time (`Asia/Tehran`, UTC+03:30). A scheduled post is sent when due, using the configured channel.

## Useful URLs

| URL | Purpose |
|---|---|
| `/` or `/app` | Management Mini App |
| `/setup?key=...` | Set Telegram webhook (keep private) |
| `/webhook` | Telegram webhook endpoint |

## Security notes

- Never commit bot tokens, API keys, passwords, webhook secrets, or real `.dev.vars` files.
- Keep the GitHub repository free of credentials. Use Wrangler secrets for the four required secrets.
- Keep the repository public only if you are comfortable publishing its source code.
- Change `ADMIN_PASSWORD` if it is exposed. Reconfigure the webhook if you rotate `WEBHOOK_SECRET`.
- Only the configured `ALLOWED_USER_ID` is authorized to operate the bot.
- The model cannot directly access `CONFIG_DB`; channel-changing actions are gated by user confirmation.
- The `/setup` URL contains the admin password as a query parameter. Use it once, privately, and do not share it.

## Troubleshooting

- **Webhook setup fails:** check `BOT_TOKEN`, `WEBHOOK_SECRET`, and the Worker URL. Make sure the Worker is deployed and reachable over HTTPS.
- **Bot does not respond:** verify `ALLOWED_USER_ID`, check the Telegram webhook status, and confirm the webhook secret matches.
- **Provider errors:** check the Base URL, model ID, API key, quota, and whether the provider supports tool calling.
- **Channel test fails:** make the bot an administrator and grant the necessary channel permissions.
- **Scheduled posts do not send:** verify that the Cron Trigger is enabled and that a channel is configured.

## Limitations

- Incoming Telegram media download is limited by the code's configured 5 MB cap.
- Conversation history is limited to the latest 15 entries per user.
- Long-term memory is limited to 100 items, with up to 300 characters per item.
- The Worker depends on external services (Telegram and the selected LLM/search providers); Cloudflare hosting does not guarantee those services are always available.
- Cron execution cadence and resource limits are subject to Cloudflare's current plan and platform limits.

## License

MIT. See [LICENSE](LICENSE).
