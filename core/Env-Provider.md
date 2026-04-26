# Env Provider

> `contractVersion`: **1.0.0**

The single core surface through which extensions resolve **named credentials and environment values**. There is no alternate credential mechanism.

> **Env values never enter the LLM prompt.** This is invariant #2 — the hard ban on env / `settings.json` / credential / secret material reaching the model. The Env Provider returns resolved values to the **declaring extension only**; nothing in the resolution path composes them into a request body, system prompt, tool manifest, or any other LLM-facing surface. See [LLM Context Isolation](../security/LLM-Context-Isolation) for the full enforcement detail.

---

## Intent

Extensions need credentials: API keys for providers, tokens for MCP servers, webhook secrets for loggers. If every extension invented its own lookup convention, stud-cli would have no coherent secrets story. The Env Provider is the coherent story.

One surface. Per-extension scoped. No bulk read. Never inline content into events, manifests, or state slots.

---

## Lookup order

```mermaid
flowchart LR
    Call[host.env.get name] --> Scoped{name declared<br/>by calling<br/>extension?}
    Scoped -->|no| Deny["error: undeclared name"]
    Scoped -->|yes| OS{set in OS env?}
    OS -->|yes| Return1[return value]
    OS -->|no| Settings{set in<br/>settings.json env<br/>section?}
    Settings -->|yes| Return2[return value]
    Settings -->|no| Missing["error: not set"]
```

The resolution stages:

1. **OS environment.** The authoritative source; always checked first.
2. **`settings.json` `env` section.** Per-scope layered reads (project > global > bundled). This is a convenience for local development; documentation recommends OS env for production use.
3. **Nothing found.** The call errors with a typed, named error — no empty-string fallbacks.

---

## Scoping

Each extension declares the env names it uses in its config schema. The call `host.env.get(name)` errors if `name` is not in the calling extension's declared set. There is **no bulk-read API**.

```mermaid
flowchart TD
    subgraph Extension A declarations
        A1[OPENAI_API_KEY]
        A2[OPENAI_ORG_ID]
    end
    subgraph Extension B declarations
        B1[GITHUB_TOKEN]
    end
    A1 -. allowed .-> A[Extension A calls host.env.get OPENAI_API_KEY]
    A2 -. allowed .-> A
    B1 -. denied .-> A[Extension A cannot get GITHUB_TOKEN]
```

Declaration discipline is load-bearing for [LLM Context Isolation](../security/LLM-Context-Isolation). There is **no Context Provider escape hatch**: env values cannot reach the LLM via any capability flag, opt-in, or Context-Provider-mediated path. Q-6 removed that escape entirely. The only sanctioned path for env-derived material in the LLM prompt is **explicit user input** (the user types it themselves).

---

## `settings.json` `env` section

```json
{
  "env": {
    "OPENAI_API_KEY": "${OPENAI_API_KEY}",
    "LOCAL_ONLY_KEY": "dev-12345"
  }
}
```

| Form | Meaning |
|---|---|
| `"${NAME}"` | Indirection to an OS env var. Recommended. |
| `"literal-value"` | Literal. **Commit footgun** — a committed `settings.json` with a literal secret is a known incident pattern. See [Secrets Hygiene](../security/Secrets-Hygiene). |

Project-scope `settings.json` values are particularly dangerous because they are often checked into version control. The secrets-hygiene documentation warns on every occurrence.

---

## What the Env Provider does not do

- **No bulk read.** There is no `host.env.list()` or `host.env.all()`. An extension cannot enumerate keys.
- **No write.** Extensions cannot mutate the env. Workflow that requires setting an env var for a subprocess is the caller's responsibility in-process, outside this surface.
- **No redaction.** Redaction is the logger's / audit surface's responsibility (see [Secrets Hygiene](../security/Secrets-Hygiene)); the Env Provider returns raw values to the caller.
- **No caching at the Env Provider level.** Callers that need stable values within a turn should cache them locally; cross-turn caching is the caller's choice and its risk.

---

## Per-category Host-API scoping (the actual ban)

The hard ban on env material reaching the LLM (invariant #2) is enforced by which extension categories *have* `host.env.get()` in their Host API at all. Context Providers don't — they physically cannot fetch env values, so they cannot accidentally or maliciously include them in a fragment. That is the primary ban. Categories that *do* have access use it for non-LLM-bound purposes (HTTP headers, subprocess env, sink credentials).

| Extension category | Has `host.env.get()`? | Allowed use of the value | Forbidden |
|---|---|---|---|
| Provider | yes | HTTP `Authorization` / `x-api-key` headers to the LLM backend. | Including the value in any emitted `ProviderStreamEvent`, error string, or audit payload. |
| Tool | yes | Talking to a sub-system (DB, cloud API, subprocess env) on the LLM's behalf. | Returning raw env values as part of `result`, `stdout`, error messages, or any field the assembler can reach. |
| MCP | yes | Passing credentials to the MCP server out of band. | Same as Tool. |
| Logger | yes | Webhook secrets for the logger's own sink. | Writing env values into the audit / event sink. |
| Context Provider | **no** | — (no env access at all) | — (the failure mode is structurally impossible). |
| Hook | no on `COMPOSE_REQUEST` transform; yes for guards / observers that don't author content | Observe / guard on requests. | Inject env values into the composed request body. |

**Result: exactly one sanctioned env-in-prompt path — the user types the value into the input box.** No automated channel exists. A Tool that surfaces env values into its output (so the LLM sees them in a tool-result message) is a non-conformant emission per [LLM Context Isolation § Worked examples](../security/LLM-Context-Isolation#worked-examples), regardless of approval state. Tool approval is permission to *invoke* the tool; it is not permission to leak env into output.

---

## Interaction with the session manifest

The [session manifest](Session-Manifest) **never** stores resolved env values. Provider config that references `api_key` by `${ENV}` is stored as the reference. Slot metadata stores references to env-provider entries, never content. See [Secrets Hygiene](../security/Secrets-Hygiene).

---

## Error shapes

| Error | Cause | Caller reaction |
|---|---|---|
| `EnvNameUndeclared` | The calling extension did not declare `name` in its config schema. | Bug in the extension — add to schema. |
| `EnvNameNotSet` | Neither OS nor settings.json provides `name`. | Surface a clear message; require configuration. |
| `EnvNameRedacted` | Rare — the scope layering disabled a name (e.g., bundled default set, project explicitly removed). | Mirror `NotSet`. |

Errors are typed; callers must not convert them to empty strings silently. See [Error Model](Error-Model).

---

## Audit

Every env resolution is observable:

- `EnvResolved` event on the bus (projection; not normally logged) — `{ extId, name, source: os | settings, scopeLayer }`.
- **Content is never emitted.** The event carries metadata, not the value.

There is no capability-declared surfacing path. The Q-6 hard ban means there is no audit event recording "env value reached the LLM" because no path exists for it to do so.

---

## Why this is a core surface

Per the [Extensibility Boundary](../overview/Extensibility-Boundary), the Env Provider is not pluggable. A swap-in credential system would defeat the single-source principle and give extensions a surface to hide behind. Adding a backing source (e.g., a secrets manager) would be a core extension point implemented through the existing Env Provider, not an alternate provider.

---

## Related pages

- [Host API](Host-API)
- [Secrets Hygiene](../security/Secrets-Hygiene)
- [LLM Context Isolation](../security/LLM-Context-Isolation)
- [Context Providers](../contracts/Context-Providers)
- [Providers](../contracts/Providers)
- [Session Manifest](Session-Manifest)

---

## Changelog

### 1.0.0 — initial

- Single core surface for resolving named credentials and environment values. OS env first, then `settings.json` `env` section; per-extension declaration discipline; typed errors `EnvNameUndeclared` and `EnvNameNotSet`.
- **Env values never enter the LLM prompt.** No Context Provider escape hatch, no capability flag — the only sanctioned env-in-prompt path is user-typed input.
- Per-extension-scoped `host.env.get(name)`. No bulk-read API (`host.env.list()` / `host.env.all()` do not exist).
- `EnvResolved` audit event with shape `{ extId, name, source, scopeLayer }` — never the value.
