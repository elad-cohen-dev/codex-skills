# Agents

Two meanings, both covered here.

## 1. Adding an AI agent or AI feature to the app

- **Server only.** The browser calls your API; your API calls the AI provider. The API key lives in `.env` on the server, never in `client/`.
- **Use the official SDK** of the provider and check its current docs for model names and API shape; do not guess them from memory.
- **Start with one call, not an agent.** Most features ("suggest a recipe title") are a single prompt in, text out. Add tools and loops only when the task needs several steps.
- **Tools are plain functions.** When the AI needs to read or change app data, give it narrow functions (`searchRecipes(query)`) that go through the same validation as the API. Never give it raw database or shell access.
- **Structured output.** When the app needs data back (not prose), ask for JSON with a schema and validate it with `zod` before using it.
- **Guard rails.** Set a max number of steps, a timeout and a max output length. Show a friendly message when the AI fails. Log each call's cost or token usage so surprises show up early.
- **Keep prompts in files** (`server/src/prompts/`), not scattered in code, so they are easy to read and tweak.
- **Ask before adding a paid service** and say roughly what it costs.

## 2. Using Codex agents well while building

- **One thread per feature.** Start a fresh thread for each new feature; long threads drift.
- **Plan first for anything bigger than a small change.** Write the plan, get a yes, then build.
- **Parallel agents only for independent work** (e.g. one writes tests while another builds a separate screen). Never two agents on the same files.
- **AGENTS.md is the handoff.** Any agent starting on the project reads it first; update it when a decision is made.
- **Review before keeping.** Show the person what changed (the diff, or a summary of files and behavior) before committing.
