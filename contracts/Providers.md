# Providers

Provider extensions are the LLM-backend boundary. Each Provider speaks one `protocol` (OpenAI-compatible, Anthropic, Gemini, or a third-party protocol) via a [Protocol Adapter](Protocol-Adapters) sub-component, and exposes one or more models to the session. **Provider** is the user-facing extension category; **Protocol Adapter** is the wire-shape translation that lives inside it. The two are not interchangeable.

> `contractVersion`: **1.1.0**

---

## Intent

Every message the core sends to an LLM goes through a Provider. Providers translate the core's internal request shape into the protocol the backend expects (via the Protocol Adapter), stream the response back as `ProviderStreamEvent`s, and advertise the capabilities of each model they expose (see [Model Capabilities](Model-Capabilities)).

Providers are extensions because the set of protocols is open. Bundled providers cover common cases; third parties add their own. Core does not hard-code a list of vendors.

At startup, core may work from a **provider descriptor** rather than a fully materialized provider runtime. A descriptor is the startup-safe subset: label, default models, config schema, capability claims, and discovery metadata. The executable contract and protocol adapter may load lazily on first real provider use.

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
        discoveryRules : DiscoveryRules
        reloadBehavior : between-turns
        protocol : ProviderProtocol
        capabilities : ProviderCapabilityClaims
        surface : ProviderRequestSurface
    }
    class ProviderCapabilityClaims {
        streaming : CapabilityLevel
        toolCalling : CapabilityLevel
        structuredOutput : CapabilityLevel
        multimodal : CapabilityLevel
        reasoning : CapabilityLevel
        contextWindow : int | "probed"
        promptCaching : CapabilityLevel
    }
    class ProviderRequestSurface {
        request(args, host, signal) AsyncIterable~ProviderStreamEvent~
    }
    ProviderContract --> ProviderCapabilityClaims
    ProviderContract --> ProviderRequestSurface
```

`CapabilityLevel` is the four-state enum `"hard" | "preferred" | "probed" | "absent"`:

| Level | Meaning |
|---|---|
| `hard` | Capability is always present; the provider guarantees it for this model. |
| `preferred` | Available but may degrade gracefully if the backend opts out. |
| `probed` | Existence established at first use; treat as absent until confirmed. |
| `absent` | Not available for this model/protocol combination. |

`ProviderRequestSurface.request()` returns an `AsyncIterable<ProviderStreamEvent>`. See [Protocol Adapters](Protocol-Adapters) for the ai-sdk v6 wire-shape → `STREAM_RESPONSE` mapping.

See [Contract Pattern](Contract-Pattern) for the meta-shape common to every category.

---

## Configuration schema

A provider config entry lives at `settings.json.providers.<id>`, where `<id>` is the user-chosen map key (typically the backend's name). The entry's body has this shape:

```json
{
  "protocol": "openai-compatible",
  "baseURL": "https://api.acme.ai/v1",
  "apiKeyRef": { "kind": "env", "name": "ACME_API_KEY" },
  "models": ["acme-small", "acme-large"]
}
```

| Field | Required | Meaning |
|---|---|---|
| `protocol` | yes | Selects the protocol adapter. See [Protocol Adapters](Protocol-Adapters). The map key is **not** used for adapter lookup. |
| `baseURL` | yes for remote protocols | Base URL the adapter targets. Forwarded without mutation. |
| `apiKeyRef` | as protocol requires | Credential reference. May be `{ kind: "env", name }`, `{ kind: "keyring", name }`, or omitted if the protocol handles auth differently. See [Secrets Hygiene](Secrets-Hygiene). |
| `models` | yes | The list of model names this provider entry serves from one backend. Each entry is selectable via `/model` while this provider is active. |
| `defaultParams` | no | Adapter-tunable knobs assembled at request time as the request's `params` argument. Two-zone shape: a curated common bucket plus an adapter-native bucket. Single canonical AI SDK camelCase form. See [Provider Params](Provider-Params) for the contract; see each adapter page for the per-vendor native fields. |
| `stream` | no | Sibling block carrying the inbound-stream filters `passReasoningToLoop` and `emitStepMarkers`. Locked at provider config; no runtime mutation. Govern event-bus delivery only — manifest persistence of reasoning content is governed separately by adapter-specific options (Anthropic `sendReasoning`). See [Provider Params § Stream gates](Provider-Params#stream-gates-separate-sibling-block). |

The provider id (the map key) is never persisted as a field inside the entry; reading and writing the id goes through `settings.json.providers.<id>` directly. Two entries may share `protocol` (e.g., `bailian` and `openai-prod` both at `protocol: "openai-compatible"`) and remain independently selectable.

`apiKeyRef` resolves the credential at request time through the [Env Provider](Env-Provider) (for `kind: "env"`) or the host secrets surface (for `kind: "keyring"`). A literal API key in `settings.json` is a known anti-pattern — core warns loudly and recommends `apiKeyRef`. The [session manifest](Session-Manifest) never stores the resolved value, only the reference.

---

## Request args shape

`ProviderRequestSurface.request()` receives a single argument record assembled by [Context Assembly](Context-Assembly):

| Field | Meaning |
|---|---|
| `system` | The merged system-prompt layer — the bundled `SystemPromptFile` content plus any other `system-message` Context Provider contributions. A single string regardless of how many providers contributed. |
| `messages` | The conversation history for this turn (user, assistant, and tool messages). |
| `tools` | The active tool manifest, filtered by security mode and any SM gating. Includes MCP-discovered tools — see [MCP](MCP). |
| `params` | Adapter-tunable knobs assembled from the provider entry's `defaultParams` plus any session/runtime overrides. Two-zone shape: common bucket (universal knobs every adapter forwards) plus adapter-native bucket (per the active adapter's `configSchema`, mirroring the AI SDK's `providerOptions.<vendor>` shape). See [Provider Params](Provider-Params). |
| `signal` | The turn-scoped `AbortSignal`. The provider must stop streaming promptly on abort. |

How each field reaches the wire is the protocol adapter's job — see [Protocol Adapters § Outbound request translation](Protocol-Adapters#outbound-request-translation). The cache-prefix discipline that locks `system + tools` is described in [Prompt Caching](Prompt-Caching).

The `system` field is **additive** — provider extensions written before this addition continue to load and run; they receive the field and ignore it. No version bump accompanies the addition (see Changelog below).

---

## Lifecycle

Provider lifecycle follows the common [Extension Lifecycle](Extension-Lifecycle):

| Phase | Provider responsibilities |
|---|---|
| Descriptor registration | Expose startup-safe metadata (`configSchema`, defaults, capability claims, labels) without loading the protocol adapter's SDK stack. |
| `init` | Materialize the executable contract, validate the selected config, negotiate capabilities, prepare any client handles. |
| `activate` | Register every entry of `models[]` with the [model registry](Model-Capabilities) as a `(providerId, modelId)` pair; announce presence on the [event bus](Event-Bus). |
| `deactivate` | Drain in-flight requests; stop accepting new ones. |
| `dispose` | Close connections, release file handles, clear caches. Idempotent. |

Providers that require interactive auth (device code, OAuth) drive the [Interaction Protocol](Interaction-Protocol) from `init`. A provider that cannot complete `init` is validation-rejected with a clear diagnostic.

Bundled protocol adapters should also be lazy at request time where possible. A provider may materialize its contract during activation while still deferring heavyweight SDK client construction until the first `request(...)` call.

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

Slot version follows the provider's own shape. **Slots may never contain resolved secrets.** See [Extension State](Extension-State) and [Secrets Hygiene](Secrets-Hygiene).

---

## Validation severity

**Critical if referenced.** If the session's current provider choice cannot load, the session does not start. If the provider is merely loaded (not the current choice), its failure is a warning.

Config can escalate an optional provider to critical but cannot relax a referenced provider to optional.

---

## Discovery path

Providers live in a `providers/` folder under each [configuration scope](Configuration-Scopes) layer:

| Layer | Location |
|---|---|
| Bundled | Ships with the package. |
| Global | `~/.stud/providers/…` |
| Project | `<cwd>/.stud/providers/…` |

Scope layering applies — a project provider with the same `id` overrides a global or bundled one.

---

## Reload behavior

`reloadBehavior: between-turns`. A provider may be reloaded only when no turn is active. The in-flight guard in [Extension Reloading](Extension-Reloading) holds reloads until the current turn completes or is cancelled.

A reload that would change the current provider's capabilities goes through [Capability Negotiation](Capability-Negotiation); if the session depends on a capability the new version drops, the reload is rejected.

---

## Interaction with core

A provider reads and writes only through the [Host API](Host-API):

- Reads its own config via `host.config.readOwn()`.
- Resolves credentials via `host.env.get(name)` — never a bulk read.
- Emits typed events on the bus (`ProviderRequestStarted`, `ProviderTokensStreamed`, `ProviderRequestCompleted`, `ProviderRequestFailed`).
- Participates in [Capability Negotiation](Capability-Negotiation) on `/model` or `/provider` switch.
- Writes audit records for auth exchanges.

A provider never reads another extension's state slot or env values not declared in its config schema.

---

## Security notes

- **Never inline an API key into an emitted event.** Core redacts known secret-shaped fields as defense in depth, but the primary duty is on the provider.
- **Never log the full request body at info level.** Logs are assumed external; request bodies may contain user secrets. See [Secrets Hygiene](Secrets-Hygiene).
- **Auth refresh is not user input.** A provider that silently refreshes tokens must surface the fact (audit event); one that requires user re-auth must drive the [Interaction Protocol](Interaction-Protocol) instead of failing opaquely.
- **Provider-reported model metadata is untrusted input.** A provider that parrots the backend's claims about context window size or capability flags should check them against known values; core's [Capability Negotiation](Capability-Negotiation) relies on honest declarations.

---

## Bringing a new vendor

Two paths, picked by the vendor's wire shape:

1. **The vendor speaks an existing bundled protocol** (most modern endpoints follow OpenAI's chat-completions or responses shape; some follow Anthropic's; some Gemini's). Configure the matching bundled Provider in `settings.json` — point its `baseURL` at the vendor's endpoint and list the vendor's model IDs. **No code, no custom extension** — the bundled `OpenAI-Compatible`, `Anthropic`, or `Gemini` Provider plus its built-in [Protocol Adapter](Protocol-Adapters) handles everything.

2. **The vendor has a unique protocol that doesn't map cleanly to one of the three bundled families.** Write a custom Provider extension at the project or global scope:
   - Implement this contract — declare `kind: "Provider"`, a unique `protocol` key, the capability claims, and the `request(args, host, signal)` surface.
   - Bundle a [Protocol Adapter](Protocol-Adapters) that translates the vendor's wire format to core's `ProviderStreamEvent` types (`text-delta`, `tool-call-delta`, `tool-call`, `reasoning`, `source-citation`, `step-start`, `step-finish`, `finish`, `error`).
   - Register through [Extension Discovery](Extension-Discovery) — drop the extension under the appropriate scope's `providers/` folder.
   - The bundled three are reference implementations of this same pattern; their pages document the per-vendor specialisations.

Either way, capability claims feed [Capability Negotiation](Capability-Negotiation) at session start and on every `/model` / `/provider` switch, and credentials live as `apiKeyRef` (resolved at request time through the [Env Provider](Env-Provider)) — never on the command line, never inlined.

---

## Related pages

- [Protocol Adapters](Protocol-Adapters)
- [Model Capabilities](Model-Capabilities)
- [Capability Negotiation](Capability-Negotiation)
- [Env Provider](Env-Provider)
- [Secrets Hygiene](Secrets-Hygiene)
- [Hot Model Switch flow](Hot-Model-Switch)
- [Capability Mismatch Switch flow](Capability-Mismatch-Switch)

---

## Changelog

### 1.0.0 — initial
- Contract shape, config schema, cardinality, state-slot semantics, reload behavior as documented above.
- Added `protocol: ProviderProtocol` field (opaque string key selecting the protocol adapter).
- `capabilities: ProviderCapabilityClaims` — four-state `CapabilityLevel` enum replaces the earlier boolean sketch; adds `promptCaching` and `contextWindow: number | "probed"`.
- `surface: ProviderRequestSurface` — ai-sdk v6 compatible `request()` method returning `AsyncIterable<ProviderStreamEvent>`; mapping documented in [Protocol Adapters](Protocol-Adapters).
- `providerConfigSchema` exported as a compilable const — validates `apiKeyRef` (credential reference), `models`, optional `baseURL`, optional `maxTokens`.
- Request args shape adds `system: string` alongside `messages, tools, params, signal`; carries the merged system-prompt layer to the adapter so the provider can render it per its wire shape and place a cache breakpoint at the system seam (see [Prompt Caching](Prompt-Caching)). Additive change — pre-existing providers ignore the field harmlessly; no version bump per [Contract-Pattern](Contract-Pattern)'s pre-release iteration practice.

### 1.0.1 — wiki drift fix

- Configuration-schema example and field table corrected to match the schema named in the `1.0.0` changelog (`apiKeyRef`, `baseURL`, `models`). Removed the legacy `api_url` / `api_key` / nested `id` fields from the page body — `api_url`/`api_key` were never the canonical names, and the provider entry's id is the `settings.json.providers` map key, not a field inside the entry.
- Protocol example normalized from `openai-compat` to `openai-compatible` to match the bundled reference provider page and the actual `protocol` key emitted by the OpenAI-Compatible adapter.
- Lifecycle table clarifies that every entry of `models[]` registers a `(providerId, modelId)` pair in the [model registry](Model-Capabilities) at `activate` — the unit of capability negotiation is the pair, not the provider alone.

### 1.1.0 — `defaultParams` and `stream` block formalized

- Configuration schema gains two optional rows: `defaultParams` (adapter-tunable knobs; shape pinned by [Provider Params](Provider-Params)) and `stream` (sibling block with `passReasoningToLoop` and `emitStepMarkers` gates).
- Request-args `params` row now references [Provider Params](Provider-Params) instead of the freeform "Temperature, top-p, max-tokens, vendor-specific extras" wording. The shape of `params` is the same two-zone shape declared on the contract page; the request-args description points there for the canonical enumeration.
- No removal of pre-existing fields; pre-existing provider extensions continue to load. Providers that ignore `defaultParams` or omit a `stream` block remain valid; defaults are `{}` for both.
