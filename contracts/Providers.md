# Providers

Provider extensions are **LLM backend adapters**. Each provider speaks one `protocol` (OpenAI-compatible, Anthropic, Gemini, or a third-party protocol) and exposes one or more models to the session.

> `contractVersion`: **1.0.0**

---

## Intent

Every message the core sends to an LLM goes through a provider. Providers translate the core's internal request shape into the protocol the backend expects, stream the response back, and advertise the capabilities of each model they expose (see [Model Capabilities](../providers/Model-Capabilities)).

Providers are extensions because the set of protocols is open. Bundled providers cover common cases; third parties add their own. Core does not hard-code a list of vendors.

---

## Contract shape

```mermaid
classDiagram
    class ProviderContract {
        kind : "Provider"
        contractVersion : SemVer
        requiredCoreVersion : SemVerRange
        configSchema : JSONSchema
        loadedCardinality : unlimited
        activeCardinality : unlimited
        stateSlot : optional
        validationSeverity : conditional
        discoveryRules : DiscoveryRules
        reloadBehavior : between-turns
        capabilities : CapabilitySet
    }
    class CapabilitySet {
        streaming : bool
        toolCalling : bool
        structuredOutput : bool
        multimodal : bool
        reasoning : bool
        contextWindow : int
    }
    ProviderContract --> CapabilitySet
```

See [Contract Pattern](Contract-Pattern) for the meta-shape common to every category.

---

## Configuration schema

A provider config entry has this shape:

```json
{
  "id": "acme-openai",
  "protocol": "openai-compat",
  "api_url": "https://api.acme.ai/v1",
  "api_key": "<secret>",
  "models": ["acme-small", "acme-large"]
}
```

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | Unique identifier in this session. Appears in `/provider` and `/model`. |
| `protocol` | yes | Selects the protocol adapter. See [Protocol Adapters](../providers/Protocol-Adapters). |
| `api_url` | yes for remote protocols | Base URL the adapter targets. |
| `api_key` | as protocol requires | May be a literal value, an env reference, or omitted if the protocol handles auth differently. See [Secrets Hygiene](../security/Secrets-Hygiene). |
| `models` | yes | Models this provider exposes to the session. |

`api_key` may be a literal in `settings.json`. Core loudly warns and recommends OS env resolution through the [Env Provider](../core/Env-Provider). A literal `api_key` is never stored in the [session manifest](../core/Session-Manifest) — only a reference.

---

## Lifecycle

Provider lifecycle follows the common [Extension Lifecycle](../core/Extension-Lifecycle):

| Phase | Provider responsibilities |
|---|---|
| `init` | Validate the config, negotiate capabilities, prepare any client handles. |
| `activate` | Register models with the [model registry](../providers/Model-Capabilities); announce presence on the [event bus](../core/Event-Bus). |
| `deactivate` | Drain in-flight requests; stop accepting new ones. |
| `dispose` | Close connections, release file handles, clear caches. Idempotent. |

Providers that require interactive auth (device code, OAuth) drive the [Interaction Protocol](../core/Interaction-Protocol) from `init`. A provider that cannot complete `init` is validation-rejected with a clear diagnostic.

---

## Cardinality

Loaded: **unlimited**. Many providers can be loaded at once (different protocols, different accounts).

Active: **unlimited**. Every loaded provider is callable, but only one is the **current choice** for composing outgoing requests at any instant. `/model` and `/provider` switch the current choice; see [Cardinality and Activation](Cardinality-and-Activation) and [Capability Negotiation](Capability-Negotiation).

---

## State slot

Optional. A provider may persist:

- Auth refresh tokens (by **reference**, resolved through the env provider — never the literal token).
- Rate-limit pacing state, last observed server-reported quotas.
- Model-family telemetry the provider needs across resumes.

Slot version follows the provider's own shape. **Slots may never contain resolved secrets.** See [Extension State](Extension-State) and [Secrets Hygiene](../security/Secrets-Hygiene).

---

## Validation severity

**Critical if referenced.** If the session's current provider choice cannot load, the session does not start. If the provider is merely loaded (not the current choice), its failure is a warning.

Config can escalate an optional provider to critical but cannot relax a referenced provider to optional.

---

## Discovery path

Providers live in a `providers/` folder under each [configuration scope](../runtime/Configuration-Scopes) layer:

| Layer | Location |
|---|---|
| Bundled | Ships with the package. |
| Global | `~/.stud/providers/…` |
| Project | `<cwd>/.stud/providers/…` |

Scope layering applies — a project provider with the same `id` overrides a global or bundled one.

---

## Reload behavior

`reloadBehavior: between-turns`. A provider may be reloaded only when no turn is active. The in-flight guard in [Extension Reloading](../runtime/Extension-Reloading) holds reloads until the current turn completes or is cancelled.

A reload that would change the current provider's capabilities goes through [Capability Negotiation](Capability-Negotiation); if the session depends on a capability the new version drops, the reload is rejected.

---

## Interaction with core

A provider reads and writes only through the [Host API](../core/Host-API):

- Reads its own config via `host.config.readOwn()`.
- Resolves credentials via `host.env.get(name)` — never a bulk read.
- Emits typed events on the bus (`ProviderRequestStarted`, `ProviderTokensStreamed`, `ProviderRequestCompleted`, `ProviderRequestFailed`).
- Participates in [Capability Negotiation](Capability-Negotiation) on `/model` or `/provider` switch.
- Writes audit records for auth exchanges.

A provider never reads another extension's state slot or env values not declared in its config schema.

---

## Security notes

- **Never inline an API key into an emitted event.** Core redacts known secret-shaped fields as defense in depth, but the primary duty is on the provider.
- **Never log the full request body at info level.** Logs are assumed external; request bodies may contain user secrets. See [Secrets Hygiene](../security/Secrets-Hygiene).
- **Auth refresh is not user input.** A provider that silently refreshes tokens must surface the fact (audit event); one that requires user re-auth must drive the [Interaction Protocol](../core/Interaction-Protocol) instead of failing opaquely.
- **Provider-reported model metadata is untrusted input.** A provider that parrots the backend's claims about context window size or capability flags should check them against known values; core's [Capability Negotiation](Capability-Negotiation) relies on honest declarations.

---

## Related pages

- [Protocol Adapters](../providers/Protocol-Adapters)
- [Model Capabilities](../providers/Model-Capabilities)
- [Capability Negotiation](Capability-Negotiation)
- [Env Provider](../core/Env-Provider)
- [Secrets Hygiene](../security/Secrets-Hygiene)
- [Hot Model Switch flow](../flows/Hot-Model-Switch)
- [Capability Mismatch Switch flow](../flows/Capability-Mismatch-Switch)

---

## Changelog

### 1.0.0 — initial
- Contract shape, config schema, cardinality, state-slot semantics, reload behavior as documented above.
