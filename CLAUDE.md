# Repository guidelines (Claude Code)

Canonical agent instructions live in **[AGENTS.md](./AGENTS.md)** (Next.js notes, Astryx UI rules, local checks, docs style). Apply the Next.js and Astryx rules for changes under `src/`.

Also use when reviewing or editing:

- [.cursor/rules/pull-requests.mdc](.cursor/rules/pull-requests.mdc) — base branch, author paragraph, PR format. Read before opening a PR.
- [.cursor/rules/releases.mdc](.cursor/rules/releases.mdc) — versioning and release steps. Read before cutting a release.
- [docs/architecture.md](docs/architecture.md) — data flow and APIs

Product naming and storage ids: [.cursor/rules/brand.mdc](.cursor/rules/brand.mdc) (import `brand` / `APP_ID` helpers; do not hardcode product or protocol strings in components).
