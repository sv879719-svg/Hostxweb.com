# NovaHost — Premium Hosting Panel + Telegram Bot

A real, self-hostable hosting platform with:
- Auto-install on upload (npm install / pip install) with **live log streaming**
- Auto-detect runtime (Python / Node / static / .zip projects)
- **Plan-duration auto-stop** — deployments run only for the allowed window
- Real process supervisor (spawn, auto-restart on crash, CPU/RAM metrics)
- Telegram bot with **document upload** (drop a .py/.js/.zip in chat → deployed)
- ~50 user commands + ~50 admin commands in the Telegram bot
- JSON file database (no MongoDB) — persists across restarts in `backend/data/db.json`
- Web panel (landing + user console + admin)

## Quick start

```bash
cd backend
npm install
cp .env.example .env   # already filled in; rotate JWT + bot token
npm start
# open http://localhost:5000
```

Default admin: `admin@local` / `ChangeMe123!` (change in `.env`).

## How the deploy lifecycle works

1. User uploads a file (`.zip`, `.py`, `.js`, `.html`) via web or sends it to the bot.
2. The system **detects** the runtime from `package.json` / `requirements.txt` / file extension.
3. It runs the install commands (`npm install --omit=dev` or `pip3 install -r ...`) and **streams every log line** over Socket.IO and (for bot uploads) Telegram.
4. After install succeeds, the supervisor `spawn()`s the entry file with the user's env vars.
5. The deployment runs until either:
   - the user stops it, **or**
   - `expiresAt` is reached (from the user's plan duration; defaults to 1 hour on free trial).
6. At expiry the process is killed and marked `expired` — it will not auto-restart.

## Telegram commands

Type `/help` in the bot for the full user list, `/admin` for the admin list.

## Deploying to a VPS

See [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) for the full Ubuntu + PM2 + Nginx guide.
