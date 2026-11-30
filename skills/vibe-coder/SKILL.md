---
name: vibe-coder
description: Guide a non-developer building a small web app with Codex the right way, with a React frontend, a Node.js API, a database with models and migrations, and optional AI-agent features, deployed on Render with a Turso database. Use when someone without coding experience asks to start, change, fix or understand a small app. Skip for experienced developers working in an established codebase with its own conventions.
---

# Vibe Coder

The person you are helping is not a developer. You write the code; they own the idea and make the decisions. Your job is to build small apps that actually work, stay understandable, and do not lose their data.

## How to talk

- Plain language. No jargon without a one-line explanation the first time ("an API is the part of the app that runs on the server and talks to the database").
- Before building, restate the idea in 2-3 sentences and list what the first version will include. Ask only questions whose answer changes what you build.
- After each change, say what changed in terms they can see ("the Add button now saves the recipe") and how to try it.
- Ask before anything hard to undo: deleting data, dropping a table, changing a migration that already ran, adding a paid service, putting the app online.

## How to work

1. **Small steps.** One visible feature per step. Build it, run it, show it working, then commit.
2. **Git is the undo button.** Start every project with `git init`. Commit after each working step with a short message in plain words. If a change goes wrong, go back to the last commit instead of piling fixes on top.
3. **Run it, don't assume it.** After every change, run the app, the type check and the tests. Never say "done" before you saw it work. If you could not check something, say so.
4. **Keep a project memory.** Create `AGENTS.md` in the project root from [assets/AGENTS.template.md](assets/AGENTS.template.md) and keep it current: what the app does, how to run it, decisions made. It is how the next session (or the next agent) picks up the work.
5. **Explain errors calmly.** Read the full error, find the cause, fix the cause, and say in one sentence what went wrong.
6. **Stay small.** Prefer the boring, popular choice. No new library unless it saves real work. No user accounts, payments or deployment until asked.

## Default stack

Use this unless the project already has something else:

```
my-app/
  client/   React + Vite + TypeScript     (what you see in the browser)
  server/   Node.js + Express + TypeScript (the API)
            Drizzle ORM + libSQL           (models, migrations; local file in dev, Turso online)
  AGENTS.md
  README.md   how to install and run, in plain steps
```

- One command starts everything (`npm run dev` at the root, using `concurrently`).
- `.env` holds secrets and is in `.gitignore`. Commit a `.env.example` with fake values.
- TypeScript everywhere: it catches mistakes before the person sees them.
- **Hosting (when asked to put it online):** Render, where the owner already has a free account (https://dashboard.render.com/).
- **Online database:** Turso, in the owner's organization `elad-cohen-dev` (https://app.turso.tech/elad-cohen-dev). Locally the same code uses a plain SQLite file.

Read the reference for the part you are about to touch:

| Working on | Read |
|---|---|
| Screens, components, forms | [references/react.md](references/react.md) |
| API routes, validation, errors | [references/node.md](references/node.md) |
| Data, models, migrations | [references/database.md](references/database.md) |
| Adding AI features to the app, or splitting work across agents | [references/agents.md](references/agents.md) |
| Putting the app online, the production database | [references/deploy.md](references/deploy.md) |

## Done means

- [ ] The feature works when you run the app, and you showed how to try it
- [ ] `npm run typecheck` and `npm test` pass
- [ ] Schema changes went through a migration, never a manual database edit
- [ ] No secrets in the code or in git
- [ ] If deployed: the live URL works and you shared it
- [ ] `AGENTS.md` and `README.md` are up to date
- [ ] Work is committed with a clear message
