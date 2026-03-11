# Myth Map Journal

A playful mood-and-memories journal where each entry becomes a “landmark” on a fantasy map—users pick a mood, write a short note, and the app generates a themed icon, color, and location on a draggable 2D map. Entries are browsable via map pins and a timeline/list view, with simple filters (mood, tag) and optional prompts to inspire writing; everything saves to localStorage. The UI is split into clear components (MapCanvas, EntryModal, PromptDeck, FiltersBar, TimelineList, Settings) so multiple agents can build features in parallel without overlap.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
