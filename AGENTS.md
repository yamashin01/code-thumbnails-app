# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is **code-thumbnails-app** — an AI-powered GitHub repository analyzer built with Next.js 16, React 19, and TypeScript. It is currently a scaffolded starter; no application logic has been implemented yet.

### Commands

- **Dev server**: `npm run dev` (starts on port 3000 by default)
- **Lint**: `npm run lint` (ESLint with Next.js core-web-vitals + TypeScript rules)
- **Build**: `npm run build`
- **Start production**: `npm run start`

See `package.json` `scripts` section for the full list.

### Notes

- The lockfile is `package-lock.json` — always use **npm** (not bun/pnpm/yarn) for dependency management.
- No database or Docker services are required; the app is a single Next.js monolith.
- Future development will require a `GEMINI_API_KEY` environment variable in `.env.local` for Google Gemini API integration. This is not needed for the current scaffold.
- Node.js v22 is used in this environment.
