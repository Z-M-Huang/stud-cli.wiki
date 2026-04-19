# MCP Reconnect

An MCP server that disconnects during an active session. How stud-cli reacts, how the tools that server provided behave, and when the session attempts reconnection.

---

## Setup

- Session has an `mcp.json` declaring one server: `s1` (stdio transport or network transport — both arcs below).
- On session start, `s1` completed its handshake; its tools are in the tool registry; the LLM has seen them.
- Mid-session, the connection drops.

See [MCP](../integrations/MCP) for the contract.

---

## Sequence (stdio transport — subprocess died)

```mermaid
sequenceDiagram
    autonumber
    participant Core as message loop
    participant MCP as MCP host
    participant Srv as s1 subprocess
    participant LLM as provider
    participant Audit as audit

    Note over Srv: subprocess dies<br/>(OOM, crash, kill)
    MCP->>MCP: detect exit
    MCP->>Core: MCPServerDisconnected(s1)
    Core->>Audit: MCPServerDisconnected
    Core->>Core: tools from s1 marked<br/>unavailable in registry
    LLM-->>Core: ToolInvocationProposed (tool from s1)
    Core->>Core: tool unavailable
    Core-->>LLM: "follow-up turn<br/>tool-result: ToolUnavailable<br/>{ reason: mcpDisconnected }"
    Core->>MCP: schedule reconnect attempt
    MCP->>Srv: spawn subprocess
    Srv-->>MCP: handshake
    MCP->>Core: MCPServerConnected(s1)
    Core->>Audit: MCPServerConnected
    Core->>Core: s1 tools re-advertised
```

---

## Sequence (network transport — connection dropped)

```mermaid
sequenceDiagram
    autonumber
    participant MCP as MCP host
    participant Srv as s1 endpoint
    participant Core as message loop

    Note over MCP,Srv: connection drops mid-idle
    MCP->>MCP: detect (heartbeat / next send)
    MCP->>Core: MCPServerDisconnected(s1)
    MCP->>MCP: backoff + retry connect
    MCP->>Srv: reconnect attempt
    Srv-->>MCP: handshake OK
    MCP->>Core: MCPServerConnected(s1)
```

---

## Reconnect policy

| Condition | Behavior |
|---|---|
| First disconnect | Immediate reconnect attempt. |
| Subsequent disconnects | Exponential backoff: `2 → 4 → 8 → 16 → 32 → 60` seconds, cap 60s. |
| Persistent failure (>5 min) | Tools remain unavailable; session continues. User sees a diagnostic. No auto-remove of server. |
| User issues `/reload` | Reset backoff; immediate retry. |

A disconnect is **not** fatal to the session. The session continues; tools from that server are simply unavailable until reconnect. This matches the architectural framing: MCP servers are reference surfaces, not core.

---

## What the LLM sees

A tool from a disconnected server is **visible in context** as disabled. Attempts to call it return a typed tool-result:

| Field | Value |
|---|---|
| `status` | `unavailable`. |
| `reason` | `mcpDisconnected`. |
| `serverId` | `s1`. |
| `mayRetry` | `true` (reconnect may succeed). |

The LLM can propose an alternative tool, skip the step, or wait — it cannot force a reconnect.

Some sessions prefer to **remove** disconnected-server tools from the context entirely rather than showing them as unavailable. That is configurable per [MCP § Tool visibility policy](../integrations/MCP) (set `hideDisconnectedTools: true`).

---

## In-flight tool call at the moment of disconnect

If a call is mid-flight when the server disconnects, the call fails with:

| Field | Value |
|---|---|
| `status` | `failed`. |
| `reason` | `mcpTransportDropped`. |
| `partial` | Any result bytes received before the drop, if any. |

The LLM sees the failure on its next turn and may retry or work around.

---

## Prompt and resource surfaces

The same rules apply to MCP-contributed prompts (see [MCP-Prompt-Consume](MCP-Prompt-Consume)) and resources (see [MCP-Resource-Bind](MCP-Resource-Bind)):

- Prompts from a disconnected server are unavailable until reconnect.
- Bound resources that were fetched before the disconnect remain in the context; fresh binds fail until reconnect.

---

## Session close during a disconnect

If the user ends the session while a reconnect is pending, the pending attempt is cancelled. No "finish the reconnect first" behavior. The session snapshot records `MCPServerDisconnected` as the last state for that server.

---

## Audit

| Event | Fields |
|---|---|
| `MCPServerDisconnected` | `serverId`, `reason`, `attemptCount`. |
| `MCPServerReconnectScheduled` | `serverId`, `delayMs`. |
| `MCPServerConnected` | `serverId`, `afterAttempts`. |
| `MCPToolUnavailable` | Per tool invocation that hit the disconnect. |

---

## Related pages

- [MCP](../integrations/MCP)
- [MCP Trust](../security/MCP-Trust)
- [MCP Remote Tool Call](MCP-Remote-Tool-Call)
- [MCP-Prompt-Consume](MCP-Prompt-Consume)
- [MCP-Resource-Bind](MCP-Resource-Bind)
- [Error Model](../core/Error-Model)
- [Platform Integration § Subprocess invocation](../runtime/Platform-Integration#subprocess-invocation)
