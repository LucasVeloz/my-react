# my-react — project rules

React implemented from scratch (study project, public repo). Parcel 2, TypeScript 4.8, bun 1.4.5 (`npx --yes bun@1.4.5` if the local bun is older). Hub standards: `~/LucasVeloz/hub/docs/03-standards.md`. Reply to the owner in pt-BR; code, commits and docs in English. Start with `docs/HANDOFF.md`.

## Gate
`bun install --frozen-lockfile && bun run build`

## Deploy
Cloudflare Workers Builds (Git integration, configured in the dashboard by the owner): merge to `main` = release; other branches do not build. Build `bun install --frozen-lockfile && bun run build`, deploy `npx wrangler deploy`. Worker `my-react`, https://my-react.lucasveloz.com. No GitHub deploy workflow or secrets. Agents never deploy or merge.
