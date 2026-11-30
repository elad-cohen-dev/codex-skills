# React basics

- **Components are small.** One component per file in `client/src/components/`, named after what it shows (`RecipeCard.tsx`). Pages go in `client/src/pages/`. Split a component once it passes ~150 lines.
- **Data flows down, events flow up.** Pass data to children as props; children call a function prop (`onSave`) to report changes. Keep state in the lowest component that needs it.
- **Fetching data.** Put all server calls in one file, `client/src/api.ts`, with one function per endpoint. Components call those functions, never `fetch` directly. Always handle three states: loading, error, and empty ("No recipes yet — add your first one").
- **Forms.** Controlled inputs, disable the submit button while saving, show the server's error message next to the form. Validate on the server too; the browser check is only for convenience.
- **Styling.** Pick one approach at the start (plain CSS modules or Tailwind) and stick to it. Keep colors and spacing in one place so the look stays consistent.
- **No secrets in the client.** Anything in `client/` is visible to every visitor. API keys live only on the server.
- **Router.** Add `react-router` only when there is a second page.
- **Check it.** After a UI change, open the page in the browser and click through the change, including the empty and error states.
