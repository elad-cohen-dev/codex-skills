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
- server/: Node.js + Express + TypeScript, Prisma + SQLite
- Secrets in `.env` (see `.env.example`), never committed

## Rules
- Every schema change goes through `npx prisma migrate dev --name <change>`; never edit an applied migration.
- Commit after each working step.
- Run typecheck and tests before saying a change is done.

## Decisions
- <YYYY-MM-DD> <decision and why>

## Next up
- <ideas the owner mentioned for later>
