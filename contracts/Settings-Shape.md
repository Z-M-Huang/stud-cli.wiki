# Settings Shape

The normative shape of `settings.json` — the user-facing configuration file that exists at each [configuration scope](../runtime/Configuration-Scopes) layer (bundled, `~/.stud/`, `<cwd>/.stud/`). Scope-merge rules live in [Configuration Scopes](../runtime/Configuration-Scopes); this page is the per-field shape.

> `contractVersion`: **1.0.0**

---

## Scope

`settings.json` is the central declarative configuration for a session. It declares:

- The session's resolved **security mode** (subject to CLI override).
- **Environment indirections** used by extensions that declared env names.
- **Per-extension configuration** for every loaded extension, keyed by category and extension name.
- **Active-selector** fields for categories that have a single active member (interactor, Session Store, attached SM, current Provider).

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
        sessionStore : string
        interactor : string
        attachedSM : string
    }
    Settings --> Env
    Settings --> SecurityMode
    Settings --> ExtensionsByName
    Settings --> ActiveSelectors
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

Maps env-names to references or literals per the [Env Provider](../core/Env-Provider#settingsjson-env-section). Two forms:

| Form | Meaning |
|---|---|
| `"${NAME}"` | Indirection to an OS env var. Recommended. |
| `"literal-value"` | Literal. Commit footgun in project scope; see [Secrets Hygiene](../security/Secrets-Hygiene). |

The value is never entered into the LLM request by default. See [LLM Context Isolation](../security/LLM-Context-Isolation).

---

### `securityMode`

| | |
|---|---|
| **Type** | `"ask" \| "yolo" \| "allowlist"` (string form) **or** `{ mode, allowlist }` (object form). |
| **Required** | No |
| **Default** | `"ask"`. |
| **Merge** | Scalar fields (`mode`): later-layer wins. `allowlist` arrays: **additive union** (project extends global extends bundled). |

The resolved mode is session-fixed — there is no runtime switch. See [Security Modes](../security/Security-Modes) for the mode semantics and the CLI `--mode` override precedence.

`allowlist` is the only array field in `settings.json` whose scope-layer behavior is additive rather than replace-on-later-layer. This is deliberate: a project extending global's allowlist should not be able to silently remove an inherited entry.

---

### `providers`

| | |
|---|---|
| **Type** | `object<string, ProviderConfig>` keyed by provider `id`. |
| **Required** | No |
| **Default** | `{}` |
| **Merge** | Name-based override, later-layer wins. A layer may also set `disable: true`. |

`ProviderConfig` is defined by the Provider's `configSchema`; see [Providers](Providers#configuration-schema). Every `ProviderConfig` includes the standard `enabled` / `disable` fields plus provider-specific options (`api_key`, `baseURL`, etc.).

---

### `tools`, `hooks`, `loggers`, `ui`, `stateMachines`, `commands`, `sessionStores`, `contextProviders`

| | |
|---|---|
| **Type** | `object<string, ExtensionConfig>` keyed by extension name. |
| **Required** | No |
| **Default** | `{}` |
| **Merge** | Per-category rules: unordered categories use name-based override, later-layer wins; hooks use concatenation + optional ordering-manifest rewrite. See [Configuration Scopes § Per-category merge rules](../runtime/Configuration-Scopes#per-category-merge-rules). |

Each `ExtensionConfig`:

| Field | Type | Default | Purpose |
|---|---|---|---|
| `disable` | bool | `false` | Remove an inherited entry by name. See [Extension Discovery § Enable / disable](../runtime/Extension-Discovery#enable--disable). |
| `...options` | per `configSchema` | — | Fields declared by the extension's own `configSchema`. |

Every extension's `configSchema` also declares the env names the extension uses (see [Env Provider § Scoping](../core/Env-Provider#scoping)). The extension resolves those names via `host.env.get(…)`; settings stores references, never resolved values.

---

### `logging`

| | |
|---|---|
| **Type** | `object`; shape delegated to [Loggers](Loggers). |
| **Required** | No |
| **Default** | `{}` |
| **Merge** | Deep merge. Per-logger entries live under `loggers.<name>` (see above); `logging` carries cross-logger defaults (levels, redaction-policy overrides). |

Logging must route debug output through the same redaction pipeline as default output; see [Secrets Hygiene](../security/Secrets-Hygiene) and [Loggers](Loggers).

---

### `active`

| | |
|---|---|
| **Type** | `object` with string selectors. |
| **Required** | No |
| **Default** | `{}` — selection falls back to bundled defaults per [Cardinality and Activation](Cardinality-and-Activation#active-selection). |
| **Merge** | Scalar fields: later-layer wins. |

Sub-fields:

| Field | Selects | Notes |
|---|---|---|
| `active.provider` | The current [Provider](Providers) used for composition. | `/provider` may swap mid-session; `/model` may re-resolve. |
| `active.sessionStore` | The single active [Session Store](Session-Store). | Single active per session. Resume uses the same store. |
| `active.interactor` | The single active interactor among loaded UI extensions. | See [UI](UI). |
| `active.attachedSM` | The attached [State Machine](State-Machines). | Only one SM may be attached at a time; `/sm attach` can change it between turns. |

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

See [Configuration Scopes § Settings layering](../runtime/Configuration-Scopes#settings-layering) for the canonical merge rule.

---

## What `settings.json` does not store

- **Resolved secrets.** Only references (`"${NAME}"`). See [Secrets Hygiene](../security/Secrets-Hygiene).
- **Session-bound state.** Runtime state lives in the [Session Manifest](../core/Session-Manifest) and per-extension [state slots](Extension-State).
- **Trust decisions.** The [trust list](../security/Project-Trust) is a separate file under `~/.stud/`.
- **MCP server lists.** `mcp.json` is a separate file; see [MCP](../integrations/MCP).
- **Ordering-manifest rewrites.** Live in a category-folder manifest (shape documented at [Extension Discovery § Ordering manifest](../runtime/Extension-Discovery#ordering-manifest)); the wiki does not name the file.

---

## Validation

Every field is validated at [Extension Discovery](../runtime/Extension-Discovery) time via the [Validation Pipeline](Validation-Pipeline). Shape errors fail the session for critical categories and warn-and-skip for optional ones. See [Validation Pipeline § Severity](Validation-Pipeline).

A literal-secret value under `env` is not a shape error — it is a known anti-pattern. Core emits a `SettingsLiteralEnvValue` diagnostic warning when a value does not match the `"${NAME}"` form; the warning is louder for project scope.

---

## Origin tracking

Every effective setting's origin layer is reported by [Extension Discovery](../runtime/Extension-Discovery) and surfaced via `/tools`, `/providers`, and `/health` — not persisted in the slim [session manifest](../core/Session-Manifest). Users can inspect which layer set each field.

---

## Related pages

- [Configuration Scopes](../runtime/Configuration-Scopes) — merge rules across bundled / global / project.
- [Extension Discovery](../runtime/Extension-Discovery) — where settings are read.
- [Env Provider](../core/Env-Provider) — the `env` section's consumer.
- [Secrets Hygiene](../security/Secrets-Hygiene) — why `settings.json` holds references, not values.
- [Security Modes](../security/Security-Modes) — `securityMode` semantics.
- [Session Manifest](../core/Session-Manifest) — where resolved state lives.
- [Project Trust](../security/Project-Trust) — trust-list shape lives with its owner.
- [MCP](../integrations/MCP) — MCP server-list shape lives with its owner.

---

## Changelog

### 1.0.0 — initial
- Documented the `settings.json` shape: `env`, `securityMode`, per-category extension maps, `logging`, `active` selectors. Merge semantics summarized in a table; delegated per-extension field shapes to category contracts.
