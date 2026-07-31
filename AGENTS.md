<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Cursor Cloud specific instructions

Single Next.js 16 app (App Router, JavaScript, npm). Dependencies are refreshed automatically by the startup update script (`npm install`), so you normally don't need to install anything manually.

- Run the dev server with `npm run dev` (Turbopack, serves on http://localhost:3000). Fast Refresh / hot-reload works — edits to files under `app/` update the browser automatically without a manual refresh.
- Build with `npm run build` and serve the production build with `npm start` (see `package.json`).
- There are no lint or test scripts configured in this repo (no `test`/`lint` in `package.json`, no ESLint or test-framework config). Don't assume `npm test`/`npm run lint` exist.
- `next.config.mjs` enables the React Compiler (`reactCompiler: true`), backed by the `babel-plugin-react-compiler` dev dependency.
