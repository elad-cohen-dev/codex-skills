# Database: models and migrations

Explain it this way: **a model** describes one kind of thing the app remembers (a Recipe has a title, ingredients, a created date). **A migration** is a saved, numbered step that changes the database to match the models. Migrations are the history of the database, like commits are the history of the code.

## Rules

- **Models live in one file:** `server/prisma/schema.prisma`. Every model has `id`, `createdAt` and `updatedAt`.
- **Every schema change is a migration.** Edit the model, then run `npx prisma migrate dev --name <what-changed>` (`add-recipe-rating`). Commit the schema and the new migration folder together.
- **Never edit or delete a migration that already ran.** To fix a mistake, make a new migration.
- **Never change the database by hand** (no manual SQL, no DB browser edits to structure).
- **Ask before destructive changes.** Removing a column or table, or renaming one, can delete data. Explain what will be lost and get a yes first. Prefer adding a new field over changing an existing one.
- **Back up before risky migrations.** With SQLite, copy the `.db` file first (`cp prisma/dev.db prisma/dev.db.bak`).
- **Relations.** Name them plainly (`Recipe` has many `Ingredient`). Decide what happens on delete (`onDelete: Cascade` or block) and say it out loud.
- **Seed data.** Keep sample data in `server/prisma/seed.ts` so the app never starts empty during development.
- **Queries go through Prisma Client** in the route files or a small `server/src/db/` module. Fetch only what the screen needs.

## When to leave SQLite

Stay on SQLite while the app runs on one computer. Move to Postgres only when the app goes online with several users; Prisma makes that a config change plus a fresh migration.
