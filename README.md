# Telegram Bot via n8n Webhook

A simple Telegram bot built with n8n — no AI, no database. Pure webhook mechanics.

## How it works

```
User sends message
    ↓
Telegram Bot API
    ↓  POST (webhook)
Cloudflare Tunnel  →  n8n (localhost:5678)
                           ↓
                    Webhook Node
                           ↓
                    Code Node (extract chat_id + text)
                           ↓
                    HTTP Request Node (sendMessage)
                           ↓
Telegram Bot API
    ↓
User receives reply
```

## Stack

- **n8n** — workflow automation, runs as systemd service
- **Cloudflare Tunnel** — exposes localhost to public HTTPS without ports or nginx
- **Telegram Bot API** — webhook mode (not polling)

## Workflow

Three nodes in n8n:

| Node | Type | Role |
|------|------|------|
| Webhook | Trigger | Receives POST from Telegram |
| Code in JavaScript | Code | Extracts `chat_id` and `message.text` |
| HTTP Request | Action | Calls `sendMessage` via Telegram API |

The workflow file is in [`workflow.json`](./workflow.json) — import it directly into n8n.

## Setup

1. Create a bot via [@BotFather](https://t.me/BotFather), get `BOT_TOKEN`
2. Install n8n: `npm install -g n8n`
3. Install cloudflared and start a tunnel: `cloudflared tunnel --url http://localhost:5678`
4. Import `workflow.json` into n8n, replace `{{$env.BOT_TOKEN}}` with your token
5. Activate the workflow
6. Register the webhook:
```bash
curl "https://api.telegram.org/bot<TOKEN>/setWebhook?url=<TUNNEL_URL>/webhook/telegram"
```

## Note on tunnel URL

Cloudflare quick tunnels (without an account) generate a random URL on each restart. After restarting cloudflared, re-register the webhook with the new URL.
