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

# Optional public-facing branding overrides
BRAND_NAME=<optional display name>
BRAND_SIGNATURE_NAME=<optional email signature name>
BRAND_ADDRESS=<optional address line>
BRAND_PHONE=<optional phone line>
BRAND_PAYMENT_IBAN=<optional payment iban>
BRAND_PAYMENT_BANK=<optional payment bank>
BRAND_PAYMENT_BIC=<optional payment bic>
```

## Run locally

```bash
npm install
npm start
```
