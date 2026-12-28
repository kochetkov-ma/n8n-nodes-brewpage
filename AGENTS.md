---
last_updated: "2026-12-14"
update_every: 10d
---

# BrewPage for n8n

This is a community node, not the hosted service. Compare the [node](nodes/BrewPage/BrewPage.node.ts) and [credential type](credentials/BrewPageOwnerApi.credentials.ts) with the [usage guide](README.md) when changing inputs or output. Keep ordinary publishing credential-free; never expose tokens or management links in output or logs.

- Only editing the root AGENTS.md or CLAUDE.md? Keep both nonempty text files and run `git diff --check HEAD` before committing. No Node or Docker needed.
- Otherwise match [CI](.github/workflows/ci.yml) on Node 24.15.0: `npm ci --ignore-scripts && npm run format && npm run lint && npm run build && npm test`. Then run `npm run test:native` with Docker. The fixtures pin the n8n image; never use live workflows or customer content.
- Check [release notes](CHANGELOG.md) for version history. Do not tag or publish during setup maintenance.
