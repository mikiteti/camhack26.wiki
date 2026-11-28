# Local setup

How to run the meme exchange backend on your own machine. All commands are run from the repo root unless noted. The API ends up on **http://localhost:3000/api** (see [[Home]] for the endpoints).

## 1. Get the code

```bash
git clone https://github.com/mikiteti/camhack26.git
cd camhack26
```

Already cloned? `git pull`.

## 2. Pick how to run it

### Option A: Docker for development (recommended)

Needs Docker Desktop. Nothing gets built: the stock Node image runs your `backend/` folder directly, mounted into the container.

```bash
docker compose -f docker-compose.dev.yml up        # add -d to run in the background
```

- **Saving a file reloads the server automatically** (`node --watch`), so you don't need to rebuild or even restart.
- After adding an npm package, restart so it installs: `docker compose -f docker-compose.dev.yml restart`
- Logs: `docker compose -f docker-compose.dev.yml logs -f`
- Stop: `docker compose -f docker-compose.dev.yml down`
- The database is the file `backend/data/exchange.db` (git ignores it). Delete it and restart to start fresh. The meme stocks are re-seeded on startup.
- `node_modules` for the container lives in a Docker volume, separate from any `backend/node_modules` on your machine.

### Option B: Plain Node (no Docker)

Needs Node **22.13 or newer** (it uses Node's built-in SQLite, so there's nothing native to compile).

```bash
cd backend
npm install
npm run dev     # reloads on save
npm test        # runs the API tests against an in-memory database
```

### Option C: Production-style Docker build

This is what we'll deploy to the servers. It builds an image and keeps the database in a Docker volume called `exchange-data`.

```bash
docker compose up --build -d
```

Rebuild with the same command after code changes.

## 3. Check it works

```bash
curl http://localhost:3000/api/health          # {"ok":true}
curl http://localhost:3000/api/stocks          # the seeded meme stocks
```

## Connecting the frontend

- Call the API with `credentials: 'include'` so the login cookie is sent, for example `fetch('http://localhost:3000/api/auth/me', { credentials: 'include' })`.
- The backend only accepts cookies from origins listed in `CORS_ORIGIN`. The default is `http://localhost:5173` (Vite's dev server). If your frontend runs elsewhere, start the backend with it set, e.g. `CORS_ORIGIN=http://localhost:3001 docker compose -f docker-compose.dev.yml up`. Several origins can be comma-separated.
- Alternatively, proxy `/api` through the frontend dev server to `http://localhost:3000` and you won't need CORS at all.

## Settings

All optional, set as environment variables (see `backend/.env.example`):

| Variable | Default | What it does |
|---|---|---|
| `PORT` | `3000` | Port the API listens on |
| `DB_PATH` | `./data/exchange.db` | SQLite database file |
| `CORS_ORIGIN` | `http://localhost:5173` | Frontend origin(s) allowed to send cookies |
| `COOKIE_SECURE` | `false` | Set to `true` once served over HTTPS |
| `STARTING_AURA` | `1000000` | Aura each new user gets |
| `SESSION_DAYS` | `7` | How long a login lasts |
| `TRADE_FEE` | `0.01` | AMM fee per trade (1%) |
| `INITIAL_SHARE_RESERVE` | `1000000` | Shares in each new stock's pool; bigger means steadier prices |

## Troubleshooting

- **Port 3000 already in use:** stop whatever is using it, or change the left side of `ports` in the compose file (e.g. `"3001:3000"`).
- **Logged in but every request says 401 from the frontend:** you're missing `credentials: 'include'`, or the frontend origin isn't in `CORS_ORIGIN`.
- **Want a clean slate:** stop the server, delete `backend/data/`, start again.
