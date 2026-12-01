# Render keep-alive bot

Free-tier Render web services go to sleep after a period with no traffic, so the first request afterwards takes a long cold start. This script pings the recipe API every 80 seconds to keep it awake.

```bash
pip install requests
python bot.py
```

Change `API_URL` and `INTERVAL` at the top of `bot.py` to point it at another service.
