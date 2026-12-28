---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-26"
code_read: "2026-12-26"
update_every: 7d
---
# Testing conventions

## Bases and helpers

| Need | Copy from | Trap |
|---|---|---|
| Form of every test | `tests/publish.test.cjs` | Sentence as name, a `cases` table, `// GIVEN`, `// WHEN`, `// THEN` lines; most tests also assert the exact `cases.length`, so a new row changes that number |
| Run unit tests | `tests/publish.test.cjs` | They load the compiled `dist`, not the TypeScript: run `npm run build` after every source edit, else old code is tested |
| New native case | `tests/native.test.cjs::cases` | Name prefix is logic: `invalid-` expects 0 requests, `configured` adds the credential, all others expect 1 anonymous request. Parameters go to `expressionCases` in `tests/native-prepare.cjs`, checks and reply to `tests/native-preload.cjs` |
| Native run ends with 42, 43 or 44 | `tests/native-preload.cjs::exitCode` | 42 = wrong request count, 43 = credential row missing or token stored unencrypted, 44 = `configured` domain output not confirmed; 44 overrides the other two |
| Fake secret in a fixture | `tests/publish.test.cjs::reply` | Use `OWNER_SENTINEL`, `MANAGE_SENTINEL` or `PRIVATE_SENTINEL`: every leak check searches for these. 32 letters `A` or `P` are searched only in some tests |
| Stub the network in native tests | `tests/native-preload.cjs::OutboundHttp` | Stub only this transport; credential decryption and header injection stay real |
