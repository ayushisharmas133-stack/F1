# BookNook — Docker & Deploy Starter

BookNook is a tiny reading-list app: an Express API that stores books in PostgreSQL, plus a one-page web client. It runs locally but is **not yet ready for containers or production**. Your job is to configure, containerize and deploy it.

## Get started

```bash
git clone https://github.com/Kalvium-Program/booknook-docker-starter.git
cd booknook-docker-starter
npm install
npm run check
```

`npm run check` needs no Docker and no database. It prints PASS/FAIL for 18 checks. Do not edit `scripts/check.js`.

## Project layout

| Path | Purpose |
|---|---|
| `server.js` | Express API (`/health`, `/api/books`) |
| `client/` | One-page web client and its `Dockerfile` |
| `scripts/check.js` | Self-check (do not edit) |
| `DEPLOYMENT.md` | Fill in after deploying to Render |
| `screenshots/` | Put your two proof screenshots here |

## Your tasks

1. Read config from environment variables and add `.env.example`.
2. Write the API `Dockerfile`.
3. Write `docker-compose.yml` (`db`, `api`, `web`).
4. Deploy the API to Render and submit proof.

Follow the full instructions in your question paper.

## Notes

- Never commit your real `.env`.
- Move or delete `.env` before running `npm run check` and before zipping.
