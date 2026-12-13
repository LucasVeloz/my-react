# Handoff (2026-12-12)

- State: live at https://my-react.lucasveloz.com (Worker `my-react`). Vercel deployment still exists, untouched.
- CI: `.github/workflows/ci.yml` (job `verify`): bun install --frozen-lockfile, bun run build; on pull requests and pushes to `main`. Actions pinned by SHA.
- Deploy: Cloudflare Workers Builds (Git), merge to `main` = release. Needs the Git connection created in the Cloudflare dashboard (build `bun install --frozen-lockfile && bun run build`, deploy `npx wrangler deploy`, production branch `main`, non-production builds disabled). Until then merging deploys nothing; manual fallback `npx wrangler deploy` after a build.
- Open: remove the Vercel deployment when the owner confirms.
