---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-26"
code_read: "2026-12-26"
update_every: 7d
---
# Reference patterns

## Node behaviour

| Work | Copy from | Keep / trap |
|---|---|---|
| New input check | `nodes/BrewPage/BrewPage.node.ts::publishItem` | Return `undefined` before `getCredentials` and before the request; `execute` turns it into the one fixed error. No per-field message, no cause: transport errors can carry tokens or content |
| New optional setting | `nodes/BrewPage/BrewPage.node.ts::settings` | Goes into the `options` collection; an option that the user did not add is absent, so the default lives in code too (`DEFAULT_TTL`). Add it to request and output only when set: ordinary runs keep their exact request and six output fields, node `version` stays 1 |
| New response field in the output | `nodes/BrewPage/BrewPage.node.ts::featureDetails` | Pass through `safeText` or a fixed value list, never the raw value. The page already exists here: on bad data return the partial output, with `nextStep` if a domain was asked; a throw would report a successful publish as failed |
| Call with the owner credential | `nodes/BrewPage/BrewPage.node.ts::requestOptions` | Keep `preAuthenticationRetryStatusCode: []` and pass `credentialsDecrypted`: a 401 must not resend the create. Never fall back to the anonymous call |
