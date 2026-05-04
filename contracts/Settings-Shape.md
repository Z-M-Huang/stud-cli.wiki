# Settings Shape

The normative shape of `settings.json` — the user-facing configuration file that exists at each [configuration scope](Configuration-Scopes) layer (bundled, `~/.stud/`, `<cwd>/.stud/`). Scope-merge rules live in [Configuration Scopes](Configuration-Scopes); this page is the per-field shape.

> `contractVersion`: **1.1.0**

---

## Scope

`settings.json` is the central declarative configuration for a session. It declares:

- The session's resolved **security mode** (subject to CLI override).
- **Environment indirections** used by extensions that declared env names.
- **Per-extension configuration** for every loaded extension, keyed by category and extension name.
- **Active-selector** fields for categories that have a single selected member or current choice (Session Store, attached SM, current Provider).

This page lists every documented top-level field, its type, its default, and its merge semantics across scope layers. Specific per-extension fields live on the extension's own contract page and the extension's `configSchema`; this page does not redefine them.

---

## Top-level shape

```mermaid
classDiagram
    class Settings {
        env : Env
        securityMode : SecurityMode
        providers : ExtensionsByName
        tools : ExtensionsByName
        hooks : ExtensionsByName
        loggers : ExtensionsByName
        ui : ExtensionsByName
        stateMachines : ExtensionsByName
        commands : ExtensionsByName
        sessionStores : ExtensionsByName
        contextProviders : ExtensionsByName
        logging : Logging
        active : ActiveSelectors
        runtime : RuntimeSettings
    }
    class Env {
        "<name>" : EnvReference
    }
    class SecurityMode {
        mode : "ask" | "yolo" | "allowlist"
        allowlist : string[]
    }
    class ExtensionsByName {
        "<extName>" : ExtensionConfig
    }
    class ExtensionConfig {
        disable : bool
        "...extension-specific options"
    }
    class ActiveSelectors {
        provider : string
        model : string
        sessionStore : string
        attachedSM : string
    }
    class RuntimeSettings {
        continuation : ContinuationSettings
    }
    class ContinuationSettings {
        maxIterations : integer >= 1
    }
    Settings --> Env
    Settings --> SecurityMode
    Settings --> ExtensionsByName
    Settings --> ActiveSelectors
    Settings --> RuntimeSettings
```

Every top-level field is **optional**. A missing field takes its default from the next-lower layer, and ultimately from the bundled layer's defaults.

---

## Fields

### `env`

| | |
|---|---|
| **Type** | `object<string, string>` |
| **Required** | No |
| **Default** | `{}` |
| **Merge** | Deep merge; later-layer key wins; no additive union on the object. |

Maps env-names to references or literals per the [Env Provider](Env-Provider#settingsjson-env-section). Two forms:

| Form | Meaning |
|---|---|
| `"${NAME}"` | Indirection to an OS env var. Recommended. |
| `"literal-value"` | Literal. Commit footgun in project scope; see [Secrets Hygiene](Secrets-Hygiene). |

The value is never entered into the LLM request by default. See [LLM Context Isolation](LLM-Context-Isolation).

---

### `securityMode`

| | |
|---|---|
| **Type** | `"ask" \| "yolo" \| "allowlist"` (string form) **or** `{ mode, allowlist }` (object form). |
| **Required** | No |
| **Default** | `"ask"`. |
| **Merge** | Scalar fields (`mode`): later-layer wins. `allowlist` arrays: **additive union** (project extends global extends bundled). |

The resolved mode is session-fixed — there is no runtime switch. See [Security Modes](Security-Modes) for the mode semantics and the CLI `--mode` override precedence.

`allowlist` is the only array field in `settings.json` whose scope-layer behavior is additive rather than replace-on-later-layer. This is deliberate: a project extending global's allowlist should not be able to silently remove an inherited entry.

---

### `providers`

| | |
|---|---|
| **Type** | `object<string, ProviderConfig>` keyed by user-chosen provider `id`. |
| **Required** | No |
| **Default** | `{}` |
| **Merge** | Name-based override, later-layer wins. A layer may also set `disable: true`. |

The map key is the user-chosen identifier for one provider entry — typically the backend's name (e.g., `bailian`, `openai-prod`, `local-llama`). The key is **not** the protocol name, and core never uses the map key for adapter lookup; adapter selection goes through the `protocol` field inside each entry. Two entries may share a `protocol` (e.g., two `openai-compatible` backends), differ in `baseURL` / `apiKeyRef` / `models`, and remain independently selectable via `/provider` (and via `/model` within each entry's `models[]`).

`ProviderConfig` is defined by the Provider's `configSchema`; see [Providers](Providers#configuration-schema). Every `ProviderConfig` includes the standard `enabled` / `disable` fields plus the provider-specific options declared by its schema (`protocol`, `apiKeyRef`, `baseURL`, `models`, etc.).

A minimal multi-provider example with two `openai-compatible` backends, plus an Anthropic entry showing the `defaultParams` and `stream` blocks:

```json
{
  "providers": {
    "bailian": {
      "protocol": "openai-compatible",
      "apiKeyRef": { "kind": "keyring", "name": "bailian-api-key" },
      "baseURL": "http://192.168.1.253:8317/v1",
      "models": ["qwen3.6-plus", "glm-5"]
    },
    "openai-prod": {
      "protocol": "openai-compatible",
      "apiKeyRef": { "kind": "env", "name": "OPENAI_API_KEY" },
      "baseURL": "https://api.openai.com/v1",
      "models": ["gpt-4o", "gpt-4o-mini"],
      "defaultParams": {
        "temperature": 0.7,
        "reasoningEffort": "high"
      }
    },
    "anthropic-prod": {
      "protocol": "anthropic",
      "apiKeyRef": { "kind": "env", "name": "ANTHROPIC_API_KEY" },
      "models": ["claude-opus-4-7"],
      "defaultParams": {
        "effort": "high",
        "sendReasoning": true
      },
      "stream": {
        "passReasoningToLoop": false,
        "emitStepMarkers": false
      }
    }
  },
  "active": { "provider": "bailian", "model": "qwen3.6-plus" }
}
```

Both `defaultParams` and `stream` are optional and default to `{}`. The shape of `defaultParams` is pinned by [Provider Params](Provider-Params); per-adapter native fields live on each adapter page. The two `stream` flags govern event-bus delivery only — manifest persistence of reasoning content is governed separately by adapter-specific options (Anthropic `defaultParams.sendReasoning`).

---

### `tools`, `hooks`, `loggers`, `ui`, `stateMachines`, `commands`, `sessionStores`, `contextProviders`

| | |
|---|---|
| **Type** | `object<string, ExtensionConfig>` keyed by extension name. |
| **Required** | No |
| **Default** | `{}` |
| **Merge** | Per-category rules: unordered categories use name-based override, later-layer wins; hooks use concatenation + optional ordering-manifest rewrite. See [Configuration Scopes § Per-category merge rules](Configuration-Scopes#per-category-merge-rules). |

Each `ExtensionConfig`:

| Field | Type | Default | Purpose |
|---|---|---|---|
| `disable` | bool | `false` | Remove an inherited entry by name. See [Extension Discovery § Enable / disable](Extension-Discovery#enable--disable). |
| `...options` | per `configSchema` | — | Fields declared by the extension's own `configSchema`. |

Every extension's `configSchema` also declares the env names the extension uses (see [Env Provider § Scoping](Env-Provider#scoping)). The extension resolves those names via `host.env.get(…)`; settings stores references, never resolved values.

---

### `logging`

| | |
|---|---|
| **Type** | `object`; shape delegated to [Loggers](Loggers). |
| **Required** | No |
| **Default** | `{}` |
| **Merge** | Deep merge. Per-logger entries live under `loggers.<name>` (see above); `logging` carries cross-logger defaults (levels, redaction-policy overrides). |

Logging must route debug output through the same redaction pipeline as default output; see [Secrets Hygiene](Secrets-Hygiene) and [Loggers](Loggers).

---

### `active`

| | |
|---|---|
| **Type** | `object` with string selectors. |
| **Required** | No |
| **Default** | `{}` — selection falls back to bundled defaults per [Cardinality and Activation](Cardinality-and-Activation#interaction-with-config-scopes). |
| **Merge** | Scalar fields: later-layer wins. |

Sub-fields:

| Field | Selects | Notes |
|---|---|---|
| `active.provider` | The current [Provider](Providers) used for composition. | `/provider` may swap mid-session. |
| `active.model` | The current model name within `active.provider`'s `models[]`. | Optional. When omitted, the active model is the **first entry** of the active provider's `models[]`. `/model` may swap mid-session, restricted to the active provider's `models[]`. |
| `active.sessionStore` | The single active [Session Store](Session-Store). | Single active per session. Resume uses the same store. |
| `active.attachedSM` | The attached [State Machine](State-Machines). | Only one SM may be attached at a time; `/sm attach` can change it between turns. |

There is no `active.interactor` selector. UI participation is controlled by the `ui.<name>.disable` / `enabled` configuration for each UI extension. Every enabled UI whose `roles` array includes `interactor` participates in Interaction Protocol fan-out; enabled `region` contributors are composed by their target UI. See [UI](UI) and [Cardinality and Activation](Cardinality-and-Activation).

---

### `runtime`

| | |
|---|---|
| **Type** | `object` |
| **Required** | No |
| **Default** | `{ continuation: { maxIterations: 50 } }` |
| **Merge** | Scalar fields: later-layer wins. |

Runtime execution-policy settings that are not selectors and do not identify extensions.

Sub-fields:

| Field | Meaning |
|---|---|
| `runtime.continuation.maxIterations` | Maximum default-chat continuation rounds (`TOOL_CALL -> COMPOSE_REQUEST`) one assistant turn may consume before core halts the turn with a safety error. Shared by the top-level session loop and subagent child-session loops. |

This bound counts **continuation rounds**, not individual tool invocations. If one assistant response emits three tool calls, that still counts as **one** round. The next round begins only if core sends those tool results back to the provider and the provider asks for more tools.

---

## Merge semantics summary

The merge rule per field kind:

| Field kind | Rule | Applies to |
|---|---|---|
| Object field (non-leaf) | Deep merge, later-layer wins per scalar leaf | `env`, `providers`, `tools`, `hooks`, `loggers`, `ui`, `stateMachines`, `commands`, `sessionStores`, `contextProviders`, `logging`, `active` |
| Scalar leaf | Later-layer wins | `active.*`, `securityMode.mode`, logging levels |
| Array (default) | Later-layer replaces | e.g., an array inside a Provider-specific config |
| Array (explicitly additive per schema) | Later-layer extends | `securityMode.allowlist` is the documented case; category-specific schemas may also declare additivity |
| `disable: true` on an inherited name | Remove without replacement | All named category entries |

See [Configuration Scopes § Settings layering](Configuration-Scopes#settings-layering) for the canonical merge rule.

---

## What `settings.json` does not store

- **Resolved secrets.** Only references (`"${NAME}"`). See [Secrets Hygiene](Secrets-Hygiene).
- **Session-bound state.** Runtime state lives in the [Session Manifest](Session-Manifest) and per-extension [state slots](Extension-State).
- **Trust decisions.** The [trust list](Project-Trust) is a separate file under `~/.stud/`.
- **MCP server lists.** `mcp.json` is a separate file; see [MCP](MCP).
- **Ordering-manifest rewrites.** Live in a category-folder manifest (shape documented at [Extension Discovery § Ordering manifest](Extension-Discovery#ordering-manifest)); the wiki does not name the file.

---

## Validation

Every field is validated at [Extension Discovery](Extension-Discovery) time via the [Validation Pipeline](Validation-Pipeline). Shape errors fail the session for critical categories and warn-and-skip for optional ones. See [Validation Pipeline § Severity](Validation-Pipeline).

A literal-secret value under `env` is not a shape error — it is a known anti-pattern. Core emits a `SettingsLiteralEnvValue` diagnostic warning when a value does not match the `"${NAME}"` form; the warning is louder for project scope.

---

## Origin tracking

Every effective setting's origin layer is reported by [Extension Discovery](Extension-Discovery) and surfaced via `/tools`, `/providers`, and `/health` — not persisted in the slim [session manifest](Session-Manifest). Users can inspect which layer set each field.

---

## Related pages

- [Configuration Scopes](Configuration-Scopes) — merge rules across bundled / global / project.
- [Extension Discovery](Extension-Discovery) — where settings are read.
- [Env Provider](Env-Provider) — the `env` section's consumer.
- [Secrets Hygiene](Secrets-Hygiene) — why `settings.json` holds references, not values.
- [Security Modes](Security-Modes) — `securityMode` semantics.
- [Session Manifest](Session-Manifest) — where resolved state lives.
- [Project Trust](Project-Trust) — trust-list shape lives with its owner.
- [MCP](MCP) — MCP server-list shape lives with its owner.

---

## Changelog

### 1.0.0 — initial
- Documented the `settings.json` shape: `env`, `securityMode`, per-category extension maps, `logging`, `active` selectors. Merge semantics summarized in a table; delegated per-extension field shapes to category contracts.

### 1.0.1 — pre-release in-place clarifications

- `### providers` documents that the map key is the user-chosen provider id (typically the backend name), not the protocol; multi-provider example shows two same-protocol entries differing in `baseURL` / `apiKeyRef` / `models`.
- `### active` adds the optional `active.model` selector with a "first `models[]` entry wins" default; documents that `/model` is restricted to the active provider's `models[]`.

### 1.1.0 — `defaultParams` and `stream` worked example

- `### providers` example expanded to include a worked `defaultParams` (with both common-bucket and adapter-native fields) and a `stream` sibling block on an Anthropic entry. Both fields are optional with default `{}`.
- The shape of `defaultParams` and the semantics of `stream` are pinned by the new [Provider Params](Provider-Params) contract; this page documents only the position of the two fields within a provider entry and their defaulting behavior. Per-adapter native field tables live on each adapter page.
- Minor user-facing config surface added — bumped to a minor version.
