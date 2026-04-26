# Resource Registry

The core registry of **resource surfaces** — named, addressable content sources (a file, a URL, a structured object) that Context Providers and the context subsystem can reference and fetch on demand.

The Resource Registry is a core-only surface. Extensions contribute resources **through their contracts** (MCP clients, Context Providers), not by writing the registry directly.

---

## Intent

A "resource" is data — a file, a URL payload, a structured object — exposed behind a stable identifier. Examples:

- An MCP server exposes `resource:tree` for the repository tree view.
- A Context Provider registers `cp:repo-index:files` as an indexable file list.
- A bundled resource exposes `bundled:workspace-summary`.

Extensions reference resources by **registry ID**. Content assembly fetches only what is referenced, not everything registered — the registry is a lookup table, not a preload cache.

---

## Shape

```mermaid
classDiagram
    class ResourceRegistry {
        resources : Map~ResourceId, ResourceEntry~
    }
    class ResourceEntry {
        id : ResourceId
        source : bundled | mcp | contextProvider
        ownerExtId : ExtId
        mime : string
        description : string
        read : ReadFn
        streamable : bool
        sensitivity : read | network
    }
    ResourceRegistry --> ResourceEntry
```

| Field | Meaning |
|---|---|
| `id` | Unique within the session. |
| `source` | Where the resource came from. |
| `ownerExtId` | For `mcp` or `contextProvider`, the owning extension. |
| `mime` | Content type hint. |
| `read` | Lazy read; may be synchronous or streamed. |
| `streamable` | Whether the resource supports streamed reads. |
| `sensitivity` | `read` (local only) or `network` (reaches the network). |

---

## Sources

```mermaid
flowchart LR
    B[bundled resources] --> Reg[Resource Registry]
    MCPClient[core MCP client] --> Reg
    CP[Context Providers] --> Reg
    Reg --> CtxAsm[context assembly]
    Reg --> CP2[Context Providers<br/>composing requests]
```

- **Bundled.** Ship with the package (e.g., a generic workspace summary).
- **MCP.** The core MCP client registers every resource exposed by a trusted MCP server. See [MCP](../integrations/MCP).
- **Context Providers.** A Context Provider may register resources for context assembly or other providers to fetch.

---

## Who reads the registry

| Reader | Purpose |
|---|---|
| Context Providers contributing `resource-binding` | Refer to a resource by ID in their contribution. |
| Core context assembly | Resolve resource bindings into content at request time. |
| Commands (rare) | A `/resources list` command enumerates without fetching. |

An extension **outside** these readers cannot consume the registry directly — Tools, Hooks, UIs, and Loggers have no `host.resource.read` call.

---

## Identity

Resource IDs follow the same namespacing scheme as prompts (`bundled:<name>`, `mcp:<serverId>:<name>`, `cp:<extId>:<name>`). The canonical description lives in [Prompt Registry § Identity](Prompt-Registry#identity).

Rename is a breaking change for the source. Scope layering may disable but not rename.

---

## Lazy reads

Resources are read **on demand**, not on registration:

1. A Context Provider contributes a `resource-binding` entry with `resourceId` and optional params.
2. Core context assembly looks the ID up in the registry.
3. Core calls `read(params)` through the appropriate surface.
4. The content is assembled into the request (subject to the provider's budget).

This matters for `network`-sensitive resources — registration is cheap; fetching is what incurs network cost and latency.

---

## Streaming

`streamable: true` lets the resource stream content into assembly. Useful for large repository trees or multi-file summaries. Streamed resources participate in the Context Provider's token budget; exceeding the budget truncates mid-stream.

v1 supports streaming only for `MCP` and `Context Provider` sources; bundled resources are whole reads.

---

## Sensitivity

| Level | Meaning | Default posture |
|---|---|---|
| `read` | Local file/data. | Available in every context. |
| `network` | Reaches the network. | Labeled for provenance and budget accounting. |

Sensitivity is advisory metadata used by Context Providers and context assembly — it is **not** a runtime gate. [Security Modes](../security/Security-Modes) gate tool calls only, not context assembly. Workflows that must block network-sensitive resources do so via a custom Context Provider or SM policy.

---

## Host API

```
host.resource.list(filter?) -> List<ResourceEntry summary>
host.resource.read(id, params?) -> Content | Stream
```

- `list` returns **summaries** (id, source, description, sensitivity) — never content.
- `read` returns content; `network`-sensitivity is visible to the caller.

See [Host API](Host-API).

---

## Audit

Every `network`-sensitivity read audits with `{ resourceId, extId, paramsReferences }`. Content is never audit-inlined. Local reads are observable on the event bus (`ResourceRead`) but not durably audited by default; loggers may elevate as needed.

---

## Lifecycle and reload

A reload that removes a resource (MCP server disappeared; Context Provider unloaded) produces a `ResourceRegistryRevised` event. Bindings that reference the missing resource surface a `ResourceMissing` typed error at read time; the Context Provider's contribution fails gracefully (empty or partial, per its contract).

A reload that introduces a conflicting ID is rejected at registry registration time (two sources claiming the same ID). Registration runs after the [Validation Pipeline](../contracts/Validation-Pipeline) accepts the extension and before it is announced as active. See [Extension Lifecycle](Extension-Lifecycle).

---

## Security notes

- **Resource content is untrusted.** Content from MCP or Context Providers may include LLM prompt injection. Callers must treat it like any other external input; [LLM Context Isolation](../security/LLM-Context-Isolation) documents the defenses.
- **The registry does not cache content.** Stale content is the resource's problem; callers that want a cache do so locally.
- **Secret leakage via registration is forbidden.** A resource registered by a Context Provider must not contain env values, `settings.json` content, credentials, or secrets — see [Context Providers § Hard ban](../contracts/Context-Providers#hard-ban-env--settings--credentials--secrets-q-6) and [LLM Context Isolation](../security/LLM-Context-Isolation). Context Providers do not have `host.env.get()` access at all, so the failure mode is structurally impossible.

---

## Related pages

- [Host API](Host-API)
- [Context Providers (contract)](../contracts/Context-Providers)
- [Context Providers (concept)](../context/Context-Providers)
- [Context Assembly](../context/Context-Assembly)
- [MCP](../integrations/MCP)
- [Prompt Registry](Prompt-Registry)
- [LLM Context Isolation](../security/LLM-Context-Isolation)
- [Audit Trail](../operations/Audit-Trail)
