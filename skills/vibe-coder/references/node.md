# Node.js API basics

- **Layout.** `server/src/index.ts` starts the app. Routes go in `server/src/routes/<thing>.ts` (`recipes.ts`), one file per kind of data. Keep database code out of `index.ts`.
- **REST shape.** `GET /api/recipes` list, `GET /api/recipes/:id` one, `POST /api/recipes` create, `PATCH /api/recipes/:id` update, `DELETE /api/recipes/:id` delete. Return JSON.
- **Validate every input.** Use `zod` to check request bodies and params before touching the database. Reply `400` with a readable message when input is wrong.
- **Status codes.** `200` ok, `201` created, `400` bad input, `404` not found, `500` server bug. Never send a stack trace to the browser; log it on the server.
- **One error handler.** A single Express error middleware turns thrown errors into `{ "error": "message" }`. Routes use `async` handlers and let errors flow to it.
- **Config.** Read `PORT`, `DATABASE_URL` and keys from `process.env` (via `dotenv`). Fail at startup with a clear message if a required value is missing.
- **Tests.** Use `vitest` + `supertest`. At least one test per route: the happy path and one bad input. Tests use a separate test database.
- **Serve the built client.** In production Express also serves `client/dist` and answers unknown non-`/api` paths with `index.html`, so the whole app is one service on one URL. In development Vite proxies `/api` to the server.
- **Listen on `process.env.PORT`.** Hosting platforms like Render set it.
- **Security basics.** Never build SQL from strings (Drizzle's query builder handles this). Never trust IDs from the client to mean "this belongs to the user" once accounts exist.
