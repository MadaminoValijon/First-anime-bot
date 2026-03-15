# Anime Bot Template (Aiogram 3 + PostgreSQL)

Production-ready starter structure for your anime Telegram bot.

## Included

- `aiogram 3` bot with polling
- Admin-only keyboard panel (`/admin` or `/start` for admins)
- Subscription middleware with inline channel buttons + recheck callback
- Anime workflows: add anime, add episodes, edit anime, add season
- Broadcast workflow (`Xabar yuborish`)
- Post workflows (`Post tayyorlash`) for full anime and ongoing episode post
- Channel management with subscriber count and auto-disable by limit
- Admin management (add/remove/list from DB)
- Public anime lookup by 6-digit code + episode delivery
- `.env` based configuration
- PostgreSQL async pool (`asyncpg`)
- Docker Compose for local PostgreSQL

## Project structure

```text
bot/
  database/
    pool.py
    repository.py
    schema.py
  handlers/
    admin.py
    anime_public.py
    common.py
    subscription.py
  keyboards/
  middlewares/
  services/
  states/
  __main__.py
  config.py
  logging_config.py
  main.py
```

## Setup

1. Create a bot in Telegram via BotFather and copy token.
2. Copy env template:

```powershell
Copy-Item .env.example .env
```

3. Put your real `BOT_TOKEN` in `.env`.
4. Put your Telegram numeric user ID in `ADMIN_IDS` (comma-separated for multiple admins).
5. Configure required channels in `REQUIRED_CHANNELS`.
6. Format: `@channel_one,@channel_two` or with custom invite URL: `@channel_one|https://t.me/channel_one`.
7. Start PostgreSQL:

```powershell
docker compose up -d postgres
```

8. Create virtual environment and install deps:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

9. Run bot:

```powershell
python -m bot
```

## Notes

- DB schema is auto-created on startup.
- Admin keyboard is available only for IDs from `ADMIN_IDS`.
- Subscription check runs for non-admin users in private chat.
