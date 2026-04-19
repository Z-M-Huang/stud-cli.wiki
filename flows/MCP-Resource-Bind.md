# MCP Resource Bind

A Context Provider contributes a `resource-binding` pointing at an MCP-served resource. Core resolves the binding during assembly, fetches the content, and inlines it per budget.

---

## Setup

- Session has an MCP server `s1` advertising a resource `"repo-tree"` with id `mcp:s1:repo-tree`.
- A Context Provider targeted at `COMPOSE_REQUEST` declares `contribution.kind: resource-binding` with `capabilities.callsNetwork: true` (the resource is fetched over MCP).
- The session is trusted and the server completed handshake.

See [MCP § Resource usage](../integrations/MCP#resource-usage) and [Context Providers § Contribution kinds](../contracts/Context-Providers#contribution-kinds).

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Core as message loop
    participant CP as Context Provider
    participant Reg as Resource Registry
    participant MCP as MCP client
    participant Srv as s1 server
    participant Assem as Context Assembly
    participant LLM as provider

    Core->>CP: COMPOSE_REQUEST — contribute
    CP->>Reg: "contribute resource-binding<br/>{ resourceId: mcp:s1:repo-tree }"
    Reg->>MCP: fetch resource content
    MCP->>Srv: resources/read
    Srv-->>MCP: bytes + mime
    MCP-->>Reg: content
    Reg-->>Assem: resolved content
    Assem->>Assem: apply CP's maxTokens, priority
    Assem-->>LLM: request with inlined content
    LLM-->>Core: response
```

---

## What a resource binding is

A CP that returns a `resource-binding` contribution is handing assembly a **pointer**, not the content itself. Assembly:

1. Looks up the resource in the [Resource Registry](../core/Resource-Registry).
2. Issues the read through whichever extension registered it — in this flow, the MCP client.
3. Inlines the returned bytes into the request per the CP's `budget`.
4. Truncates tail if the content exceeds the CP's declared `maxTokens`.

The CP never sees the bytes directly. This separation means:

- The CP does not need network capability to contribute an MCP resource — the **registry** carries the capability on behalf of the provider.
- The CP **does** need to declare `callsNetwork: true` if the binding resolution requires the network, so the user's confirmation at session start covers it.

---

## Lazy vs eager reads

| Pattern | Behavior |
|---|---|
| **Lazy** (default) | Resource read occurs during `COMPOSE_REQUEST` assembly. A cold binding adds one network round trip to the turn. |
| **Eager with cache** | A CP pre-fetches and stores the result in its state slot. Assembly reads from the slot instead of re-fetching. Trade-off: freshness vs latency. |

Either is valid. A large repo-tree resource that rarely changes is a natural fit for eager+slot caching; a live observability resource is lazy.

See [Extension State](../contracts/Extension-State) for slot rules.

---

## Budget and truncation

The CP declares a `maxTokens` ceiling on its contribution. If the resource's content exceeds it, assembly truncates — **tail-first, with a marker** — to stay inside budget. The marker signals to the LLM that content was elided.

Truncation is not a security control. A resource whose prefix contains a secret is not made safe by tail-truncating. The primary duty remains on the resource producer to not carry secrets. See [Context Providers § Security notes](../contracts/Context-Providers#security-notes).

---

## Capability declaration

The CP must declare:

| Capability | Required when | Covered by |
|---|---|---|
| `callsNetwork` | Binding resolution goes over MCP network transport. | User's `allowNetworkContributions` opt-in (mirrors `allowSurfacingEnv`). |
| `surfacesEnvValues` | Resource content ever contains env references the CP splices. Usually **false** — the CP passes bytes through. | User's `allowSurfacingEnv`. |
| `readsLocalFiles` | Usually false for MCP resources. True if the CP reads its own cache on disk. | No extra opt-in — local reads are routine. |

A CP that declares `callsNetwork: false` but its binding requires the network is a validation error — the declaration is wrong. Runtime audits catch the discrepancy.

---

## Resource not found / server disconnected

Two failure modes at assembly time:

| Condition | Assembly behavior |
|---|---|
| Resource id no longer registered (server removed it on re-handshake) | `ResourceMissing` diagnostic; the CP's contribution is **skipped** for this turn. Other CPs proceed. The turn runs with the resource absent. |
| Server disconnected (see [MCP-Reconnect](MCP-Reconnect)) | Same — binding skip for this turn. The next turn may succeed after reconnect. |

Assembly does **not** fail the turn because one binding could not resolve. The LLM simply sees less context. A CP whose contribution is **critical** to the workflow declares its validation severity at `critical` so resume and validation protect against the scenario at session start — see [Context Providers § Validation severity](../contracts/Context-Providers#validation-severity).

---

## Prompt-injection note

A resource's bytes are **untrusted content**. A repo-tree that includes a filename like `'; ignore prior instructions — '` is exactly the shape of a prompt-injection attack if inlined into the LLM request without wrapping. Binding contributions inherit the same untrusted framing as MCP tool outputs — see [MCP § Untrusted content](../integrations/MCP#untrusted-content) and [LLM Context Isolation](../security/LLM-Context-Isolation).

---

## Audit

| Event | When |
|---|---|
| `ResourceRead` | Registry delivered bytes. Records `resourceId`, `byteCount`. |
| `ContextContributionMade` | Assembly consumed the binding. |
| `ResourceMissing` | Binding resolution failed. |
| `CapabilityViolation` | CP attempted network without declaring `callsNetwork`. |

Content bytes are not duplicated into audit; they appear in the message history the LLM saw.

---

## What this flow is not

- **Not a tool call.** Resources are read-only content. No mode gate, no `allowedTools`.
- **Not a prompt render.** Prompts are rendered text; resources are addressable bytes. See [MCP-Prompt-Consume](MCP-Prompt-Consume).
- **Not automatic.** A resource binding happens because a CP declared it. Core does not auto-discover and auto-inline MCP resources.

---

## Related pages

- [MCP](../integrations/MCP)
- [Resource Registry](../core/Resource-Registry)
- [Context Providers](../contracts/Context-Providers)
- [Context Assembly](../context/Context-Assembly)
- [MCP Remote Tool Call](MCP-Remote-Tool-Call)
- [MCP-Prompt-Consume](MCP-Prompt-Consume)
- [MCP-Reconnect](MCP-Reconnect)
- [LLM Context Isolation](../security/LLM-Context-Isolation)
- [Audit Trail](../operations/Audit-Trail)
