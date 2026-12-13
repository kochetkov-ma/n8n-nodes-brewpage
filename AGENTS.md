# BrewPage for n8n

This is a community node, not the hosted service. Compare the [node](nodes/BrewPage/BrewPage.node.ts) and [credential type](credentials/BrewPageOwnerApi.credentials.ts) with the [usage guide](README.md) when changing inputs or output. Keep ordinary publishing credential-free; never expose tokens or management links in output or logs.

- Match [CI](.github/workflows/ci.yml) on Node 24: `npm ci --ignore-scripts && npm run format && npm run lint && npm run build && npm test`.
- For engine integration, use the Docker image pinned in CI and run `npm run test:native` after building. Use fixtures, not a live workflow or customer content.
- Check [release notes](CHANGELOG.md) for version history. Do not tag or publish during setup maintenance.
