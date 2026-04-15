# Node polling bot

Minimal Node.js Telegram polling service for Railway-style deployment.

## Required environment variables

```
TELEGRAM_BOT_TOKEN=<bot token>
ALLOWED_USERS=<comma-separated telegram user ids>
API_URL=<backend url>
API_EMAIL=<backend login email>
API_PASSWORD=<backend login password>
OPENAI_API_KEY=<optional>
OPENROUTER_API_KEY=<optional>
TELEGRAM_NOTIFY_USER=<optional>
```

## Run locally

```bash
npm install
npm start
```
