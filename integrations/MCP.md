# MCP

Model Context Protocol day-1 integration. Core ships an MCP client; `mcp.json` files (global and project) declare servers. MCP surfaces route to **three** distinct core destinations — not one.

---

## Three surfaces, three destinations

```mermaid
flowchart LR
    MCPS[MCP server] --> Tools[tools]
    MCPS --> Prompts[prompts]
    MCPS --> Resources[resources]
    Tools --> TC["Tools contract<br/>executor: remote"]
    Prompts --> PR[Prompt Registry]
    Resources --> RR[Resource Registry]
```

| MCP surface | Core destination | Doc |
|---|---|---|
| Tools | [Tools (contract)](../contracts/Tools) with `executor: remote` | Tool approvals, sensitivity, allowlist — all apply. |
| Prompts | [Prompt Registry](../core/Prompt-Registry) | Consumed by Commands and Context Providers. |
| Resources | [Resource Registry](../core/Resource-Registry) | Consumed by Context Providers and context assembly. |

Treating these as three distinct surfaces is a deliberate architecture choice (see Risk F7 in Plan v3). They are **not** interchangeable: a resource is not a tool; a prompt is not a resource.

---

## `mcp.json` scope layering

Two layers:

- Global: `~/.stud/mcp.json`.
- Project: `<cwd>/.stud/mcp.json` (only when project trusted).

Merge per [Configuration Scopes](../runtime/Configuration-Scopes):

- Server `id` collisions → project wins.
- Project disabling a global server by id is supported via `disable: true` on the overriding entry.
- No walk-up for project root.

---

## `mcp.json` shape

`mcp.json` carries a single top-level field:

```mermaid
classDiagram
    class MCPFile {
        servers : MCPServerConfig[]
    }
    class MCPServerConfig {
        id : string
        transport : "stdio" | "network"
        command : string
        args : string[]
        url : string
        env : "map<string, EnvReference>"
        disable : bool
        trustRequired : bool
    }
    MCPFile --> MCPServerConfig
```

### Top-level

| Field | Type | Required | Default | Merge |
|---|---|---|---|---|
| `servers` | `MCPServerConfig[]` | No | `[]` | Unordered union across layers; dedup by `id` with project winning on collision. |

An `mcp.json` that contains no `servers` field contributes nothing but is not a shape error.

### `MCPServerConfig`

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `id` | string | Yes | — | Stable identifier; namespace for routed tools / prompts / resources. Unique within the merged set. |
| `transport` | `"stdio" \| "network"` | Yes | — | Determines which of `command`/`args` or `url` applies. |
| `command` | string | When `transport: "stdio"` | — | Absolute paths emit a warn diagnostic. Subject to the [secure-defaults](../security/Trust-Model) rules for executable-launching entries. |
| `args` | `string[]` | No | `[]` | Positional arguments for `stdio` transport. |
| `url` | string | When `transport: "network"` | — | TLS is enforced. Plaintext `http://` is rejected. |
| `env` | `map<string, EnvReference>` | No | `{}` | Per-server env injected through the [Env Provider](../core/Env-Provider). **References only, never resolved values.** See [Secrets Hygiene](../security/Secrets-Hygiene). |
| `disable` | bool | No | `false` | Disables an inherited server by `id` without replacement. |
| `trustRequired` | bool | No | `false` | Reserved for a future explicit-trust flag; v1 inherits project trust. |

### Merge semantics

| Scenario | Resolution |
|---|---|
| Same `id` in global and project | Project entry replaces the global entry wholesale — fields are not deep-merged. |
| Project sets `disable: true` on an inherited `id` | The server is removed from the merged set. |
| New `id` at any layer | Added to the merged set. |
| Duplicate `id` within the same layer | Shape error; the session refuses to start. See [Validation Pipeline](../contracts/Validation-Pipeline). |

### `EnvReference`

The `env` map values follow the same shape as `settings.json` `env` values — `"${NAME}"` for an OS env indirection, or a literal string. Literal strings are a project-scope commit footgun; see [Secrets Hygiene](../security/Secrets-Hygiene).

---

## Client lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant Core
    participant Client as MCP client
    participant Server
    Core->>Client: start session
    Client->>Server: spawn / connect
    Server-->>Client: handshake<br/>(capabilities)
    Client-->>Core: register tools / prompts / resources
    Core->>Core: HealthReady emitted
    Note over Core,Server: session runs
    Core->>Client: session close
    Client->>Server: goodbye / SIGTERM
```

See [Extension Lifecycle](../core/Extension-Lifecycle).

---

## Trust

Server startup inherits project trust for project-scope `mcp.json`. Global `mcp.json` is trusted once at setup; material edits prompt again.

See [MCP Trust](../security/MCP-Trust).

---

## Naming and routing

- Tools contributed by server `S` are registered with names namespaced internally (e.g., `mcp:S:name`) but may be **exposed** in the tool manifest by flat name per the [Tools](../contracts/Tools) flat-name rule. Shadowing applies uniformly.
- Prompts registered as `mcp:S:name` in [Prompt Registry](../core/Prompt-Registry).
- Resources registered as `mcp:S:name` in [Resource Registry](../core/Resource-Registry).

Prompt and resource IDs are always namespaced to avoid collision; tool names may shadow and conform to the flat-name rule.

---

## Tool calls via MCP

```mermaid
sequenceDiagram
    autonumber
    participant LLM
    participant Core
    participant SM as attached SM
    participant Mode as mode gate
    participant Client as MCP client
    participant Server
    LLM->>Core: propose MCP tool call
    Core->>SM: check stage allowedTools
    SM-->>Core: approve / deny / defer
    Core->>Mode: evaluate on defer
    Mode-->>Core: approve
    Core->>Client: invoke
    Client->>Server: request
    Server-->>Client: result / error
    Client-->>Core: ToolInvocationSucceeded / Failed
    Core-->>LLM: result
```

Approval flow is identical to local tools — [Tool Approvals](../security/Tool-Approvals) applies. Remote-ness does not change the gate.

---

## Prompt usage

Commands and Context Providers use the [Prompt Registry](../core/Prompt-Registry) host API to look up and render MCP prompts. The hard ban on env / `settings.json` / credentials / secrets applies to MCP-sourced prompts the same way it applies to Context Provider prompts — see [LLM Context Isolation](../security/LLM-Context-Isolation).

---

## Resource usage

Context Providers use the [Resource Registry](../core/Resource-Registry) host API to reference MCP resources in their contributions. Reads are lazy; network sensitivity audited.

---

## Untrusted content

Content from MCP (tool outputs, prompt text, resource payloads) is **untrusted**. It may contain prompt-injection attacks against the LLM:

- Tool outputs should be treated like any other external input.
- Prompts from MCP are data, not code; they still render deterministically.
- Resource content inlined via resource-binding contributions is subject to compaction / budgeting — and prompt injection risk.

See [LLM Context Isolation](../security/LLM-Context-Isolation).

---

## Reload and re-handshake

Reload triggers server re-handshake per the reload behavior of each category (Tools / Prompts / Resources all reload between turns). A server whose advertised capabilities change may:

- Add tools / prompts / resources → diagnostic + new registry entries.
- Remove tools / prompts / resources → `ResourceMissing` / `PromptMissing` errors if references dangled.
- Change tool semantics under the same name → shadowing outcomes per [Tools](../contracts/Tools).

---

## Observability

MCP lifecycle events:

- `MCPServerStarted` / `MCPServerStopped`.
- `MCPServerHandshakeFailed`.
- `MCPServerAddedTools` / `MCPServerRemovedTools` (same for prompts and resources).
- `MCPServerTrusted` / `MCPServerTrustRevoked` on trust changes.

See [Audit Trail](../operations/Audit-Trail).

---

## What MCP does not replace

- [Providers](../contracts/Providers) — MCP is not an LLM backend.
- [Session Store](../contracts/Session-Store) — MCP resources are not session persistence.
- [Hooks](../contracts/Hooks) — MCP does not run inside the session's stage pipeline.

MCP is an external content and tool-execution pipe. Its surfaces route **into** core destinations; core does not route the session through MCP.

---

## Related pages

- [Tools (contract)](../contracts/Tools)
- [Prompt Registry](../core/Prompt-Registry)
- [Resource Registry](../core/Resource-Registry)
- [MCP Trust](../security/MCP-Trust)
- [Configuration Scopes](../runtime/Configuration-Scopes)
- [Project Trust](../security/Project-Trust)
- [Tool Approvals](../security/Tool-Approvals)
- [LLM Context Isolation](../security/LLM-Context-Isolation)
- [Extension Lifecycle](../core/Extension-Lifecycle)
- [Audit Trail](../operations/Audit-Trail)
