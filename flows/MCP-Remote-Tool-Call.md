# MCP Remote Tool Call

A tool call whose executor lives behind an MCP server. The call shape looks identical to a bundled tool's from the LLM's perspective — the routing lives in the Tools contract's `remote` executor variant.

---

## Setup

- `<cwd>/.stud/mcp.json` declares one MCP server: `figma` (remote HTTPS endpoint).
- Project trust granted; MCP trust inherited.
- MCP client connected at session start; surfaced tools registered under the flat Tool name `figma.get_design_context` (or whatever name the server advertises — name collision with bundled tools is handled by the [Tool Shadowing](../security/Tool-Approvals) rules).
- Mode: `ask`. No SM attached.

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant TUI
    participant Core
    participant MCP as MCP client
    participant Server as figma MCP server
    participant LLM
    User->>TUI: 'get this figma context'
    TUI->>Core: input
    Core->>LLM: request (tools include figma.get_design_context)
    LLM-->>Core: "tool_call { name: 'figma.get_design_context', args }"
    Core->>TUI: InteractionRequest (approval)
    TUI-->>Core: approved
    Core->>Core: "resolve tool — executor = remote (mcp: figma)"
    Core->>MCP: invokeTool(figma, get_design_context, args)
    MCP->>Server: JSON-RPC tool call
    Server-->>MCP: result
    MCP-->>Core: result (content + metadata)
    Core->>Core: post-TOOL_CALL hooks (transform/observer)
    Core->>LLM: follow-up with tool result
    LLM-->>Core: assistant response
    Core-->>TUI: render
```

From the LLM, hooks, and SM's view, this is **an ordinary tool call**. The remote dispatch is a detail of the executor. See [Tools (contract)](../contracts/Tools), [MCP](../integrations/MCP).

---

## What core does differently for MCP-remote

- **Routing.** The tool's executor field names the MCP server. Core dispatches through the MCP client rather than calling a local handler.
- **Timeouts.** MCP calls carry a timeout; on expiry, a typed `RemoteTimeout` error is returned (the LLM sees it like any other tool error).
- **Trust.** The MCP server was trusted at project-scope time; no per-call trust prompt. See [MCP Trust](../security/MCP-Trust).
- **Content marking.** Tool results from MCP are treated as **untrusted content**. They may contain adversarial text. Hooks or Context Providers that surface them should mark the provenance so downstream (and the user) see "from MCP server `figma`." See [LLM Context Isolation](../security/LLM-Context-Isolation).

---

## Failure paths

```mermaid
flowchart TD
    start((tool call to MCP))
    start --> unreachable{server reachable?}
    unreachable -- "no" --> rerr[RemoteUnavailable]
    unreachable -- "yes" --> auth{server auth ok?}
    auth -- "no" --> authErr[RemoteAuthFailed]
    auth -- "yes" --> run[execute call]
    run --> timeout{timed out?}
    timeout -- "yes" --> terr[RemoteTimeout]
    timeout -- "no" --> result{server error?}
    result -- "yes" --> serr[RemoteError with code]
    result -- "no" --> ok[tool result]
```

Every error variant is a typed `ToolTerminal` returned to the LLM in the follow-up. The LLM decides how to react (give up, retry with different args, ask the user). See [Error Model](../core/Error-Model).

---

## Resources and prompts from the same server

MCP exposes three kinds of surface: tools, resources, prompts. This flow covers **tools** only.

- **Resources** from `figma` land in the core [Resource Registry](../core/Resource-Registry) and are available to Context Providers that request them.
- **Prompts** from `figma` land in the core [Prompt Registry](../core/Prompt-Registry) and are available to Commands and Context Providers.

The three destinations are distinct. A Context Provider that wants to include a Figma screenshot in context would pull from the Resource Registry by reference, not invoke the tool. See [MCP](../integrations/MCP).

---

## Audit

- `ToolInvocationStarted` with `executor.kind = "mcp"` and `executor.server = "figma"`.
- `ToolInvocationSucceeded` or `ToolInvocationFailed` with the MCP-specific error code where applicable.
- Correlation ID threads the approval, the MCP JSON-RPC call, and the follow-up request.

See [Audit Trail](../operations/Audit-Trail).

---

## Related pages

- [MCP](../integrations/MCP)
- [Tools (contract)](../contracts/Tools)
- [MCP Trust](../security/MCP-Trust)
- [Resource Registry](../core/Resource-Registry)
- [Prompt Registry](../core/Prompt-Registry)
- [Tool-Call-Cycle](Tool-Call-Cycle)
