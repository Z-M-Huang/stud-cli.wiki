# Host API

The services core exposes to every extension. Stable, versioned, not replaceable.

Every extension receives a Host API context at `init` and retains it for its lifetime. An extension never talks to another extension directly — it talks to core through the Host API, and core routes through contracts.

---

## Services

The Host API is a set of services. Each service is small, scoped, and has a precise interaction model.

```mermaid
classDiagram
    class HostAPI {
        +env : EnvReader
        +config : ConfigReader
        +events : EventPublisher
        +audit : AuditLogger
        +interaction : InteractionRequester
        +cancellation : CancellationFactory
        +session : SessionAccessor
        +workspace : WorkspaceInfo
        +prompt : PromptReader
        +resource : ResourceReader
        +context : ContextContributor
    }
    class EnvReader {
        +get(name) : value | undefined
        +require(name) : value
    }
    class ConfigReader {
        +readOwn() : object
        +readGlobal(key) : value
    }
    class EventPublisher {
        +publish(event)
    }
    class AuditLogger {
        +record(event)
    }
    class InteractionRequester {
        +request(kind, payload) : response
    }
    class CancellationFactory {
        +token(scope)
    }
    class SessionAccessor {
        +read()
        +append(record)
        +stateSlot(extId)
    }
    class WorkspaceInfo {
        +projectRoot
        +globalRoot
        +correlationId
        +sessionId
    }
    class PromptReader {
        +list(filter) : PromptRef[]
        +read(id) : Prompt
    }
    class ResourceReader {
        +list(filter) : ResourceRef[]
        +read(id) : Resource
    }
    class ContextContributor {
        +contribute(fragment)
    }
    HostAPI --> EnvReader
    HostAPI --> ConfigReader
    HostAPI --> EventPublisher
    HostAPI --> AuditLogger
    HostAPI --> InteractionRequester
    HostAPI --> CancellationFactory
    HostAPI --> SessionAccessor
    HostAPI --> WorkspaceInfo
    HostAPI --> PromptReader
    HostAPI --> ResourceReader
    HostAPI --> ContextContributor
```

---

## `env` — EnvReader

Access to environment values routed through the core [env provider](Env-Provider).

| Call | Semantics |
|---|---|
| `get(name)` | Returns the value or `undefined`. |
| `require(name)` | Returns the value or throws a load-time error if missing. |

There is **no bulk-read API**. Listing all env names is not exposed. See [LLM Context Isolation](../security/LLM-Context-Isolation) and Risk F6 in the plan.

Values resolved through EnvReader may be used inside the extension. They may **not** enter the LLM request except via a [Context Provider](../contracts/Context-Providers) that has declared the capability.

---

## `config` — ConfigReader

Access to the extension's own configuration and a restricted subset of global settings.

| Call | Semantics |
|---|---|
| `readOwn()` | The validated config block for this extension. |
| `readGlobal(key)` | Read-only access to whitelisted global keys (security mode, project root, …). |

An extension cannot read another extension's configuration. Extensions cannot enumerate the keyspace.

---

## `events` — EventPublisher

Publishes events on the [event bus](Event-Bus). Projection only — not authoritative.

An extension publishing a custom event must declare the event's schema in its contract. Subscribers discover event shapes through the [Prompt Registry](Prompt-Registry) / [Resource Registry](Resource-Registry) when appropriate, or through the event type registry maintained by core.

---

## `audit` — AuditLogger

Records a durable audit event. Audit is distinct from logs: audit is a structured record of authoritative actions (approvals, forced prompts, compaction fires, model/provider switches, extension-set revisions, trust decisions, SM transitions). See [Audit Trail](../operations/Audit-Trail).

Audit records:
- Never contain resolved secrets (see [Secrets Hygiene](../security/Secrets-Hygiene)).
- Always carry the correlation ID.
- Are immutable after write.

---

## `interaction` — InteractionRequester

Issues a typed request through the [Interaction Protocol](Interaction-Protocol).

Only certain contexts are allowed to request interactions:
- Tools asking for user input (`Ask`).
- Core asking for approval (tool calls, destructive commands).
- Providers asking for auth (`Auth.DeviceCode`, `Auth.Password`).
- Commands asking to confirm a destructive action.
- SMs asking to `Confirm`, `Select`, or `Ask` from the orchestrator's interactor at stage boundaries.

`grantStageTool` is **core-only**. It is auto-issued when an LLM proposal inside a driving SM stage falls outside `allowedTools`; no extension category — SM included — may invoke it through `interaction.request(...)`. See [Interaction Protocol § grantStageTool](Interaction-Protocol#grantstagetool).

Hooks and Context Providers may **not** drive the Interaction Protocol — see [Hooks contract § a hook may not](../contracts/Hooks) and [Context Providers contract](../contracts/Context-Providers). An extension that calls `interaction.request(...)` when it should not fails at the contract level — the validation pipeline disallows interaction requests from categories that do not own the kind.

---

## `cancellation` — CancellationFactory

Creates cancellation tokens scoped to session, turn, or tool. Extensions pass tokens into long-running work; tokens fire when the enclosing scope cancels. See [Execution Model § Cancellation](Execution-Model#cancellation) and [Concurrency and Cancellation](Concurrency-and-Cancellation).

Extensions must **observe** tokens. A tool that ignores cancellation blocks the turn; a guard that ignores cancellation delays session close. This is a v1 reality (no sandbox) — misbehaving extensions cannot be preempted.

---

## `session` — SessionAccessor

Read/append to the session. The session's **shape** is core-owned (see [Session Manifest](Session-Manifest)); extensions append records they own.

| Call | Semantics |
|---|---|
| `read()` | Read the current session view (respects scope). |
| `append(record)` | Append a record attributed to the caller. |
| `stateSlot(extId)` | Read/write the caller's own [state slot](../contracts/Extension-State). |

An extension cannot read another extension's state slot. Cross-extension communication rides events, commands, or contracts.

SessionAccessor serializes mutations — two commands racing to append do so in a defined order. See [Command Model](Command-Model) and [Event and Command Ordering](Event-and-Command-Ordering).

---

## `workspace` — WorkspaceInfo

Read-only surface for paths and IDs.

| Field | Meaning |
|---|---|
| `projectRoot` | Always `<cwd>/.stud/` — no walk-up. See [Project Root](../runtime/Project-Root). |
| `globalRoot` | `~/.stud/`. |
| `correlationId` | Current turn's correlation ID, if inside a turn. |
| `sessionId` | Current session ID. |

---

## `prompt` — PromptReader

Read-only access to the [Prompt Registry](Prompt-Registry).

| Call | Semantics |
|---|---|
| `list(filter)` | Enumerate prompt references the caller is allowed to see (scope + namespace filtered). |
| `read(id)` | Fetch a prompt by namespaced ID (`bundled:`, `mcp:<server>:`, `cp:<ext>:`). |

Commands and Context Providers are the primary consumers. Extensions cannot mutate the Prompt Registry through this service — contribution happens via contract-declared sources at load time.

---

## `resource` — ResourceReader

Read-only access to the [Resource Registry](Resource-Registry).

| Call | Semantics |
|---|---|
| `list(filter)` | Enumerate resource references the caller is allowed to see. |
| `read(id)` | Fetch a resource by namespaced ID. |

Context Providers are the primary consumers. Resources are reference-only — an extension cannot mutate another extension's resource.

---

## `context` — ContextContributor

Available to [Context Providers](../contracts/Context-Providers) only. The contributor hands a fragment to the core context-assembly subsystem at the declared target stage.

| Call | Semantics |
|---|---|
| `contribute(fragment)` | Submit a context fragment (prompt text, reference pointer, or system message) for this turn. |

Fragments are subject to per-provider budget, capability-flag enforcement, and provenance labeling. See [Context Assembly](../context/Context-Assembly).

---

## What the Host API is not

- **Not a replacement for contracts.** A UI extension does not call the Host API to become a Tool. Category identity is fixed at load.
- **Not a bulk data API.** There is no `env.listAll`, no `session.readEverything`, no `config.readAll`. Scoped access is a security property.
- **Not a way to reach another extension.** There is no `host.callExtension(name)`. Inter-extension behavior rides core-mediated contracts (events, commands, registries).
- **Not replaceable.** Host API is core-only per [Extensibility Boundary](../overview/Extensibility-Boundary).

---

## Versioning

Host API is versioned alongside core. An extension declares its `requiredCoreVersion` range in its [contract](../contracts/Contract-Pattern); core refuses to load extensions that need a newer Host API than it ships. Host API deprecations follow the [Deprecation Policy](../contracts/Deprecation-Policy).

---

## Extension lifecycle and Host API

The Host API becomes available at `init`. Some services — session accessor, interaction requester, cancellation tokens for turn scope — are only meaningful once the session is active. The [Extension Lifecycle](Extension-Lifecycle) manager guarantees the service is present, even if it is not yet usable (calls return a typed "not-ready" error outside their valid scope). Extensions gate expensive initialization on `activate`, not `init`.
