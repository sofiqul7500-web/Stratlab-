# StratLab

No-code trading strategy builder and backtester. Next.js (App Router), TypeScript, Postgres.

It does **not** place orders. Backtest results are not investment advice.

## Run locally

Needs Node 20.9 or newer.

```bash
npm install
npm run dev        # http://localhost:3000
```

No database setup is needed locally: without `DATABASE_URL`, an embedded Postgres (PGlite) stores data in `.data/`.

## Deploy: Vercel + Neon

1. Push this folder to a GitHub repository.
2. Create a Postgres database at neon.tech and copy the **pooled** connection string.
3. In Vercel, import the repository and set:
   - `DATABASE_URL`: the Neon string (keep `sslmode=require`)
   - `NEXT_PUBLIC_SITE_URL`: your final URL, for example `https://your-app.vercel.app`
4. Deploy, then open `/api/health`. It should return `{"status":"ok"}`.

Tables are created automatically on the first request. Redeploy after changing `NEXT_PUBLIC_SITE_URL`.

## Deploy: your own server (Docker)

```bash
POSTGRES_PASSWORD=choose-letters-and-numbers NEXT_PUBLIC_SITE_URL=https://your.domain docker compose up -d --build
```

Put an HTTPS reverse proxy (Caddy or Nginx) in front of port 3000. Login cookies are `Secure`, so plain HTTP only works on `localhost`. The proxy must overwrite `X-Forwarded-For` and forward the original `Host`.

## Tests

```bash
npm test               # engine, data parsing, auth and database
npm run build && npm run typecheck
npm run test:e2e       # builds, starts and drives the app in a mobile browser
```

Before the first e2e run: `npx playwright install chromium`.
Set `TEST_DATABASE_URL` (a disposable database) to also run the real-Postgres test.

## Architecture

```
Browser                                    Server (Next.js)             Postgres
 Builder -> backtest engine (runs locally)  /api/auth/*        ------>  users, sessions
         -> save / load  ------------------>/api/strategies/*  ------>  strategies, rate_limits
 Binance public candles (direct fetch)      /api/health
```

```
src/
  app/            pages, API routes, SEO files, loading and error screens
  components/     UI (builder, rule editor, results, charts, dashboard)
  lib/engine/     pure functions: indicators, backtest, data, validation, templates
  lib/server/     database, auth, repository, HTTP error handling
  lib/client/     fetch wrapper and formatting
tests/  e2e/      unit, integration and browser tests
```

The engine has no UI or server dependencies, so it can later move to a worker or a queue. The app servers keep no state, so you can run several.

## Backtest rules

- Long only, one position at a time.
- Signals are read at candle close and filled at the **next** candle open.
- Stop loss and take profit are checked inside each candle. If both are hit, the stop is assumed first. Gaps fill at the open.
- Fees and slippage apply to both sides. Open positions close at the last candle.
- Fractional quantities are allowed; lot sizes, taxes and corporate actions are not modelled.

## CSV format

Header with `date, open, high, low, close` and optionally `volume`. Dates: `2025-01-31`, `31-01-2025`, `31-Jan-2025` or epoch time. Limit 5 MB / 20,000 rows. The file never leaves the browser, so select it again after reopening a strategy.

## Not included yet

Password reset and email verification (need an email provider), account deletion, short selling, live or paper trading, parameter optimisation, and error monitoring. Add the first three before opening sign-ups to the public.

## Maintenance

- Back up Postgres (Neon has point-in-time restore; for Docker use `pg_dump`).
- Schema is in `src/lib/server/db.ts`. It only creates missing tables, so add a migration tool before changing columns.
