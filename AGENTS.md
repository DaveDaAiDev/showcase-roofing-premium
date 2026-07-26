<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Cursor Cloud specific instructions

Single Next.js 16 (App Router, Turbopack) + React 19 static showcase site — no backend, database, auth, or environment variables required. Scripts live in `package.json` (`dev`, `build`, `start`, `lint`).

- Dev server: `npm run dev` serves on `http://localhost:3000` (start it in a persistent/tmux session, not a one-shot foreground command).
- There is no automated test runner; QA is manual per `docs/qa-checklist.md`. Use `npm run lint` and `npm run build` as the CI-equivalent checks.
- The contact form (`src/components/sections/Contact.tsx`) is UI-only: submit shows a local success message with no network call.
