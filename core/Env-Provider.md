# Env Provider

The single core surface through which extensions resolve **named credentials and environment values**. There is no alternate credential mechanism.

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

Declaration discipline is load-bearing for [LLM Context Isolation](../security/LLM-Context-Isolation). A Context Provider that wants to surface env values to the LLM also declares the `surfacesEnvValues` capability (see [Context Providers](../contracts/Context-Providers)); mere declaration in the config schema does not authorize surfacing to the LLM.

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

Capability-declared surfacing by a Context Provider (per [LLM Context Isolation](../security/LLM-Context-Isolation)) produces an additional audit record via `host.audit` with the value's reference.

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
