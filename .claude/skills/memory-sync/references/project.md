---
claude_line: "CLAUDE.md"
doc_type: llm
generated_by: "brewdoc:memory-sync-setup"
last_updated: "2026-12-26"
files_cksum: "writer.md:2068134966 checker.md:3712371119 docs-guide.md:2333789094 memory-guide.md:140935594 agent-audit.md:2171476681 prompting-guide.md:1497128404 hard-sync.md:1296415813 verify.sh:2827807113 SKILL.md:2379782963"
---
# What /memory-sync knows about this project

Documentation: context only
Language: English; other languages only as trigger words in descriptions
Emphasis: none

## Files

The first row that matches a file counts; a file without a row is edited by `general-purpose`.

| Files | Treatment | Owner | Why |
|---|---|---|---|

## Facts

| Claim | How to verify |
|---|---|
| Node.js version of the checks | `rg -n 'node-version' .github/workflows` |
| Check commands and their order | `rg -n 'npm (ci\|run\|test)' .github/workflows/ci.yml` |
| Meaning of each npm script | `jq .scripts package.json` |
| Pinned n8n image, the same in tests and both workflows | `rg -n 'n8nio/n8n:' tests .github/workflows` |
| Places that hold the package version | `rg -n -F "$(jq -r .version package.json)" README.md CHANGELOG.md nodes credentials tests package.json` |
| A pushed version tag publishes to npm | `rg -n -A1 'push:' .github/workflows/publish.yml` |
| Unit tests load the compiled `dist` | `rg -n 'dist' tests/publish.test.cjs` |
| The node and the credential import only `n8n-workflow` | `rg -n 'from "' nodes credentials` |
| Node version in the description | `rg -n '^ +version: ' nodes/BrewPage/BrewPage.node.ts` |
| A create request is never resent after a 401 | `rg -n 'preAuthenticationRetryStatusCode' nodes/BrewPage/BrewPage.node.ts` |
| Exit codes of the native run | `rg -n 'exitCode = ' tests/native-preload.cjs` |
| Tests that assert the exact number of cases | `rg -n 'cases\.length' tests` |
| Time limit of one native container run | `rg -n 'timeout: ' tests/native.test.cjs` |

## House rules

| What | Rule |
|---|---|
| Public repository | No private data, real token, management link or local path in any file |
| `AGENTS.md`, `CLAUDE.md` | Both stay nonempty regular files; CI checks it when only they change |
| After an edit | `git diff --check HEAD` |
| Convention documents | Their references have the form `path::symbol`; keep the frontmatter |
| Agents | `claude plugin validate .claude/agents` must pass |
