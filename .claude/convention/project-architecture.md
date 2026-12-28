---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-26"
code_read: "2026-12-26"
update_every: 7d
---
# Project architecture

## Build, generated code, migrations

| What | Path | Trap |
|---|---|---|
| Package version | `package.json` | No copy is derived from it. Change with it: `package-lock.json`, `nodes/BrewPage/BrewPage.node.ts::USER_AGENT`, `credentials/BrewPageOwnerApi.credentials.ts` (no test checks this one), `tests/publish.test.cjs` twice, `tests/native-preload.cjs`, `README.md` twice, `CHANGELOG.md` |
| Tested n8n version | `tests/native.test.cjs` | Same version in `.github/workflows/ci.yml`, `.github/workflows/publish.yml` and `README.md`; `tests/native-preload.cjs` and `tests/native-prepare.cjs` use n8n internal paths that a new image can move |
| Release | `.github/workflows/publish.yml` | A pushed `vX.Y.Z` tag equal to the package version publishes to npm. `npm run release` on a developer machine bumps, commits, tags and pushes, which starts that publish |

## Deliberate deviations

| Path | Why it stays |
|---|---|
| `nodes/BrewPage/BrewPage.node.ts` | All node code in one file: a unit test accepts only the `n8n-workflow` import in the compiled node. The import lint rule allows a relative helper file or `lodash`, that test fails on both |
| `nodes/BrewPage/BrewPage.node.ts::execute` | No continue-on-fail branch: every failure stops with the fixed error. No retry: a timed-out publish may already exist |
