# High-Level Architecture

One diagram of the whole system. Detail lives in the linked pages.

Terminology is from the [Glossary](Glossary). The boundary between extensible and core is in [Extensibility Boundary](Extensibility-Boundary).

---

## The big picture

```mermaid
flowchart LR
    User[User]:::actor
    LLM[LLM backend]:::actor
    FS[(Filesystem)]:::actor
    MCPsrv[MCP server]:::actor

    subgraph Core[stud-cli core]
        direction TB
        MLoop[Message loop<br/>+ stages]
        Intx[Interaction<br/>protocol]
        Bus[Event bus<br/>+ command bus]
        Ctx[Context<br/>assembly]
        Regs[Prompt +<br/>resource<br/>registries]
        Env[Env<br/>provider]
        HostAPI[Host API]
        Modes[Security<br/>modes]
        MCPc[MCP<br/>client]
        Disc[Discovery<br/>+ validation]
        Life[Extension<br/>lifecycle]
        Scopes[Config<br/>scopes]
        Proj[Project<br/>root]
        Obs[Observability]
        Sess[Session<br/>format]
    end

    Providers[/"Providers<br/>(extension)"/]:::ext
    Tools[/"Tools<br/>(extension)"/]:::ext
    Hooks[/"Hooks<br/>(extension)"/]:::ext
    UI[/"UI<br/>(extension)"/]:::ext
    Loggers[/"Loggers<br/>(extension)"/]:::ext
    SM[/"State Machines<br/>(extension)"/]:::ext
    Cmds[/"Commands<br/>(extension)"/]:::ext
    Stores[/"Session Stores<br/>(extension)"/]:::ext
    CtxP[/"Context Providers<br/>(extension)"/]:::ext

    User -->|"input, approvals"| Intx
    Intx -->|"prompts to interactor"| User
    UI -->|"subscribe events"| Bus
    UI -->|"answer interactions"| Intx
    Cmds -->|"dispatch"| Bus

    Hooks -- "stage interception" --- MLoop
    SM -- "authority + gating" --- MLoop
    Tools -- "invoke" --- MLoop
    Providers -- "send / stream" --- MLoop
    Providers -->|"ai-sdk request"| LLM
    LLM -->|"response stream"| Providers

    Ctx -- "fragments" --- CtxP
    Regs -- "prompts + resources" --- CtxP
    Regs -- "prompts" --- Cmds
    MCPc -- "JSON-RPC" --- MCPsrv
    MCPc -->|"remote tools"| Tools
    MCPc -->|"resources"| Regs
    MCPc -->|"prompts"| Regs

    Stores -->|"read + write"| FS
    Stores -- "serialize" --- Sess

    HostAPI -- "env reader" --- Env
    HostAPI -- "mode lookup" --- Modes
    HostAPI -- "lifecycle" --- Life
    Modes -- "gate tool calls" --- Tools
    Obs -- "emit spans + events" --- Loggers
    Disc -- "resolves layers" --- Scopes
    Scopes -- "reads" --- Proj

    classDef actor fill:#eef,stroke:#447,color:#112
    classDef ext fill:#fffbe0,stroke:#aa7,color:#331
```

**How to read it.** Core is the block in the middle. Nine extension categories are the trapezoidal plugs around it. Four external actors — the user, the LLM backend, the filesystem, and MCP servers — connect through specific extension categories or specific core surfaces.

No extension ever talks to core except through its contract. No extension ever talks to another extension except through contracts core mediates.

---

## The four external actors

| Actor | Reached through | Why that category |
|---|---|---|
| **User** | [UI](UI) via [Interaction Protocol](Interaction-Protocol); [Commands](Commands) via command bus | Core owns the protocol; the UI extension is the user's presence in that protocol |
| **LLM backend** | [Providers](Providers) | Protocol-keyed adapters; core never speaks an LLM wire format directly |
| **Filesystem** | [Session Stores](Session-Store) for session persistence; [Tools](Tools) for work-plane file edits | Session format is core; storage medium is pluggable |
| **MCP server** | [MCP client](MCP) (core) → [Tools](Tools) + [Prompt Registry](Prompt-Registry) + [Resource Registry](Resource-Registry) | MCP has three distinct surface types; each routes to its appropriate core destination |

---

## The two channels between core and UI

Events and interactions are different shapes. They travel on different rails.

```mermaid
flowchart LR
    subgraph core[Core]
        Loop[Message loop]
        Bus["Event bus<br/>pub/sub, projection"]
        Intx["Interaction protocol<br/>typed request/response"]
    end

    subgraph uiext[UI extension]
        Sub[Subscriber]
        Inter[Interactor]
    end

    Loop -->|"events: stage transitions,<br/>token streams, audit"| Bus
    Bus -->|"broadcast"| Sub
    Loop -->|"interaction request<br/>ask, approve, auth"| Intx
    Intx -->|"awaits response"| Inter
    Inter -->|"response"| Intx
    Intx -->|"resolved"| Loop
```

**Events are projection.** They describe what happened; no control flow rides them.

**Interactions are authoritative.** Core blocks until an active interactor answers when the interaction protocol demands one (for example, a tool-call approval prompt). If multiple interactors are active, the first response wins. See [Event Bus](Event-Bus) and [Interaction Protocol](Interaction-Protocol).

The same UI extension may play multiple UI roles, but the roles are different contract slots:

- **Many UI subscribers** can coexist.
- **Many UI interactors** can be active concurrently; each request fans out and the first answer wins.
- **Many UI region contributors** can target a renderer-local ABI such as the bundled TUI's status line.

See [UI contract](UI) and [Headless and Interactor](Headless-and-Interactor).

---

## The three configuration layers

Every extension comes from one of three layers. The layers form the load order and the override order.

```mermaid
flowchart LR
    B[bundled<br/>ships with stud-cli<br/>immutable] --> G[global<br/>~/.stud/<br/>user-wide] --> P[project<br/>cwd/.stud/<br/>per-project]

    B -.->|overridden by name| G
    G -.->|overridden by name| P

    P ==>|requires| Trust[first-run<br/>project trust prompt]
```

- Later layers **override or disable** earlier ones by name.
- Unordered categories resolve by later-layer-wins.
- Ordered categories concatenate with an [ordering manifest](Extension-Discovery) that can rewrite the full order and emit a warning event.
- The [session manifest](Session-Manifest) records the origin layer of every loaded extension.

See [Configuration Scopes](Configuration-Scopes), [Project Trust](Project-Trust), and [Project Root](Project-Root).

---

## The authority stack for a tool call

When the LLM asks to run a tool, the decision walks through a fixed precedence. Nothing bypasses it.

```mermaid
flowchart TD
    LLMReq[LLM emits tool call] --> SMgate{SM attached?}
    SMgate -->|yes| SMask[SM decides]
    SMask -->|approve| Run[Run tool]
    SMask -->|deny| Block[Block tool]
    SMask -->|defer| ModeGate
    SMgate -->|no| ModeGate{security mode}
    ModeGate -->|yolo| Run
    ModeGate -->|allowlist match| Run
    ModeGate -->|ask / allowlist miss| Intx[Interaction protocol<br/>approval request]
    Intx -->|approve| Run
    Intx -->|deny| Block
```

Key invariants visible here:

- SM precedence is **before** the mode gate.
- `yolo` skips interaction prompts but **never** skips the SM.
- Parallel tool-call approvals are serialized by core; each approval prompt then fans out to active interactors.
- Mode is **session-fixed** — no runtime switch.

See [Security Modes](Security-Modes), [Tool Approvals](Tool-Approvals), and [State Machines contract](State-Machines).

---

## The four shapes of "what" an extension contributes

Extensions are not all the same shape. Grouping them by the axis they change:

| Axis of change | Categories |
|---|---|
| **What the session talks to** | Providers, Session Stores, MCP (via core client) |
| **What runs on the work plane** | Tools (local + remote), Commands |
| **What sees or shapes traffic / output** | Hooks, Loggers, Context Providers, UI subscribers, UI region contributors |
| **What governs the turn** | State Machines, UI interactors |

Every extension belongs to one of these axes and one category. A new extension that doesn't fit is a signal either to add a category (rare, goes through the [Extensibility Boundary](Extensibility-Boundary) change process) or to rethink the extension's shape.

---

## What happens in a plain turn, at altitude

A turn with no SM attached, security mode `ask`, one provider, default UI:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI
    participant Core
    participant Prov as Provider
    participant LLM
    participant Tool

    User->>UI: types message
    UI->>Core: event: RECEIVE_INPUT
    Core->>Core: stage hooks, context assembly
    Core->>Prov: composed request
    Prov->>LLM: ai-sdk request
    LLM-->>Prov: streamed response + tool call
    Prov-->>Core: tool call emitted
    Core->>UI: interaction request: approve tool?
    UI->>User: prompt
    User-->>UI: approve
    UI-->>Core: approval response
    Core->>Tool: execute
    Tool-->>Core: result
    Core->>Prov: continuation
    Prov->>LLM: continued request
    LLM-->>Prov: final response
    Core->>UI: event: RENDER
    UI->>User: renders output
```

This sequence is the skeleton. Hooks attach at every stage; an SM would gate stages and the tool call; a Context Provider would feed the assembled request; a Session Store would persist at well-defined points. Those variations are covered in [flows/](Default-Chat).

---

## Where to go next

- Readers new to stud-cli: **[Reading Paths](Reading-Paths)**.
- Readers writing an extension: **[Contract Pattern](Contract-Pattern)** and the category's contract.
- Readers reviewing for security: **[Trust Model](Trust-Model)** and the `security/` directory.
- Readers wiring deterministic workflows: **[State Machines contract](State-Machines)** and **[State Machine Workflow flow](State-Machine-Workflow)**.
