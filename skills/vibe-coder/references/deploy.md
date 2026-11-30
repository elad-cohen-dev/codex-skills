# Putting the app online

Deploy only when the person asks, and confirm first: once it is online, anyone with the link can use it. Default to Render for hosting and Turso for the database, because the owner already has free accounts on both. Pick something else only if the app cannot fit there, and explain why.

- Render dashboard: https://dashboard.render.com/
- Turso organization `elad-cohen-dev`: https://app.turso.tech/elad-cohen-dev

The person signs in and clicks; you prepare everything and give exact, numbered steps. Never ask them to paste a password or token into the chat or into code.

## 1. Database on Turso

Render's free disk is wiped on every deploy and restart, so a local SQLite file would lose all data. Online, the app always uses Turso.

1. One database per app, named after it. With the Turso CLI (`turso auth login` first): `turso db create <app-name>`, then `turso db show <app-name> --url` for the URL and `turso db tokens create <app-name>` for the token. Without the CLI: create it in the Turso dashboard, then copy the URL and create a token there.
2. The URL and token become `DATABASE_URL` and `DATABASE_AUTH_TOKEN` on Render. Do not commit them.
3. Free plan: stay well inside the free limits; ask before anything that needs a paid plan.

## 2. App on Render

One **Web Service** runs the API and serves the built React app, so the whole app has one URL.

- Code must be on GitHub (a repo the person owns). Commit and push first.
- Add a `render.yaml` at the repo root so setup is repeatable:

```yaml
services:
  - type: web
    name: <app-name>
    runtime: node
    plan: free
    buildCommand: npm ci && npm run build
    startCommand: npm start
    healthCheckPath: /api/health
    envVars:
      - key: NODE_VERSION
        value: "22"
      - key: DATABASE_URL
        sync: false
      - key: DATABASE_AUTH_TOKEN
        sync: false
```

- In the Render dashboard: **New → Blueprint**, pick the repo, then fill in the `sync: false` values when Render asks.
- `npm run build` builds `client/` and `server/`; `npm start` runs `server/dist/index.js`.
- Add a `GET /api/health` route that returns `{ "ok": true }`.
- **Migrations run at startup:** the server calls Drizzle's `migrate()` (from `drizzle-orm/libsql/migrator`) before it starts listening. Already-applied migrations are skipped, so this is safe on every restart. Make sure `server/drizzle/` ships with the build.
- Every push to the main branch redeploys automatically.

## 3. After deploying

- Open the live URL and click through the main flow yourself. Check the Render logs if anything fails.
- Tell the person the free plan sleeps after about 15 idle minutes, so the first visit after a break takes up to a minute to load. That is normal.
- Write the live URL, the Render service name and the Turso database name in `AGENTS.md`.
