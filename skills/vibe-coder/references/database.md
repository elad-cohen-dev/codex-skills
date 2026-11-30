# Database: models and migrations

Explain it this way: **a model** describes one kind of thing the app remembers (a Recipe has a title, ingredients, a created date). **A migration** is a saved, numbered step that changes the database to match the models. Migrations are the history of the database, like commits are the history of the code.

## Setup

- **Drizzle ORM + libSQL** (`drizzle-orm`, `@libsql/client`, `drizzle-kit`). libSQL is SQLite-compatible, so the same code works against a local file and against Turso online.
- Connection comes from env: `DATABASE_URL` (`file:local.db` in development, `libsql://<db>-elad-cohen-dev.turso.io` online) and `DATABASE_AUTH_TOKEN` (empty locally, a Turso token online).
- `drizzle.config.ts` uses `dialect: "turso"` and reads the same two env values, so `drizzle-kit` commands work against either database.
- Creating the Turso database and its token: see [deploy.md](deploy.md).

## Rules

- **Models live in one file:** `server/src/db/schema.ts`. Every table has `id`, `createdAt` and `updatedAt`.
- **Every schema change is a migration.** Edit the schema, run `npx drizzle-kit generate --name <what-changed>` (`add-recipe-rating`), read the generated SQL, then apply it with `npx drizzle-kit migrate`. Commit the schema and the new file in `server/drizzle/` together.
- **Never use `drizzle-kit push`** on a database with real data: it changes the database without leaving a migration behind.
- **Never edit or delete a migration that already ran.** To fix a mistake, make a new migration.
- **Never change the database by hand** (no manual SQL, no table edits in the Turso dashboard).
- **Ask before destructive changes.** Removing or renaming a column or table can delete data. Explain what will be lost and get a yes first. Prefer adding a new field over changing an existing one.
- **Back up before risky migrations.** Locally, copy the `.db` file. On Turso, create a branch or a dump first (`turso db shell <db> .dump > backup.sql`).
- **Relations.** Name them plainly (a Recipe has many Ingredients). Decide what happens on delete (cascade or block) and say it out loud.
- **Seed data.** Keep sample data in `server/src/db/seed.ts` so the app never starts empty during development. Never seed the production database without asking.
- **Queries** live in `server/src/db/` or the route files and fetch only what the screen needs.
