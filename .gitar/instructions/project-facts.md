# Project facts

Facts every Gitar agent needs about this repository. Gitar's review already cites code, states impact, skips common generated files and ignores style, so this file holds only what it cannot infer.

- Languages and versions: `TypeScript 5, JavaScript (ES2022), SQL (SQLite)` — runs on Bun.
- Build and test commands: `bun run dev` (dev server), `bun test` (tests), `bun run seed` (seed database).
- Generated code outside the usual locations, which agents should not review or edit: none.
