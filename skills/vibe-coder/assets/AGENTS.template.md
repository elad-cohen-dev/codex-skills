# <App name>

## What it does
<One or two sentences in plain language.>

## Who it's for
<The owner is not a developer: explain changes in plain words and ask before anything destructive.>

## How to run
```
npm install
npm run dev        # client on http://localhost:5173, API on http://localhost:3000
npm test
```

## Stack
- client/: React + Vite + TypeScript
- server/: Node.js + Express + TypeScript, Drizzle + libSQL (local file in dev, Turso online)
- Secrets in `.env` (see `.env.example`), never committed

## Rules
- Every schema change: `npx drizzle-kit generate --name <change>` then `npx drizzle-kit migrate`; never edit an applied migration, never `drizzle-kit push`.
- Commit after each working step.
- Run typecheck and tests before saying a change is done.

## Online
- Live URL: <not deployed yet>
- Render service: <name> (https://dashboard.render.com/)
- Turso database: <name> (https://app.turso.tech/elad-cohen-dev)

## Decisions
- <YYYY-MM-DD> <decision and why>

## Next up
- <ideas the owner mentioned for later>
