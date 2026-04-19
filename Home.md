# stud-cli

A minimalist coding-assistant CLI built on Vercel's `ai-sdk`. Core is a small plugin-host runtime. Every capability — providers, tools, hooks, UI, loggers, state machines, commands, session stores, context providers — is an extension.

**Why it exists:** to make deterministic, state-machine-driven workflows first-class. The LLM is an executor; authority belongs to code the user wrote.

**This wiki** is the architecture source of truth. It documents concepts and boundaries. No source code lives here.

---

## Three tenets

| Tenet | What it means |
|---|---|
| **Small core, many extensions** | Core owns the message loop, the event bus, the session format, context assembly, the registries, the env provider, the host API, the extension lifecycle, the configuration scopes, the security modes, the MCP client, and the discovery pipeline. Everything else is replaceable. See [Extensibility Boundary](overview/Extensibility-Boundary). |
| **Deterministic over magical** | [State Machines](contracts/State-Machines) are a first-class extension category with authority over turn progression. The LLM does not drive the workflow; the SM does. See [State Machines](contracts/State-Machines) and the [State Machine Workflow flow](flows/State-Machine-Workflow). |
| **Trust is a real boundary** | Entering a new project triggers a [first-run trust prompt](security/Project-Trust). Env and settings values do not enter the LLM request by default. See [LLM Context Isolation](security/LLM-Context-Isolation). |

---

## Quick start, by why you are here

| You are… | Start here |
|---|---|
| Running stud-cli for the first time | [First Run flow](flows/First-Run) → [Vision](overview/Vision) → [Default Chat flow](flows/Default-Chat) |
| New to stud-cli | [Vision](overview/Vision) → [High-Level Architecture](overview/High-Level-Architecture) → [Default Chat flow](flows/Default-Chat) |
| Writing an extension | [Contract Pattern](contracts/Contract-Pattern) → your category's contract under [contracts/](contracts/Contract-Pattern) |
| Designing a state-machine workflow | [State Machines contract](contracts/State-Machines) → [State Machine Workflow flow](flows/State-Machine-Workflow) → [Ralph case study](case-studies/Ralph) |
| Reviewing for security / trust | [Trust Model](security/Trust-Model) → [Extension Isolation](security/Extension-Isolation) → [LLM Context Isolation](security/LLM-Context-Isolation) |
| Operating or deploying | [Project Root](runtime/Project-Root) → [Configuration Scopes](runtime/Configuration-Scopes) → [Session Resume flow](flows/Session-Resume) |
| Reading the whole thing in order | [Reading Paths § Path 6](meta/Reading-Paths#path-6--deeply-curious) |

Full tours by audience: **[Reading Paths](meta/Reading-Paths)**.

---

## The architecture in one diagram

```mermaid
flowchart LR
    User[User]:::actor
    LLM[LLM backend]:::actor
    FS[(Filesystem)]:::actor
    MCPsrv[MCP server]:::actor

    subgraph Core[stud-cli core]
        direction TB
        Kernel[Message loop<br/>Host API<br/>Interaction protocol<br/>Session format<br/>Context assembly<br/>Registries<br/>Env provider<br/>Security modes<br/>MCP client<br/>Observability<br/>Discovery + validation]
    end

    subgraph Ext[Nine extension categories]
        direction TB
        Providers[Providers]
        Tools[Tools]
        Hooks[Hooks]
        UI[UI]
        Loggers[Loggers]
        SM[State Machines]
        Cmds[Commands]
        Stores[Session Stores]
        CtxP[Context Providers]
    end

    User -- "input / output" --- UI
    UI -- "events + interaction" --- Core
    Cmds -- "dispatch" --- Core
    Providers -- "adapter" --- Core
    Providers -- "requests" --- LLM
    Tools -- "tool calls" --- Core
    Hooks -- "stage interception" --- Core
    Loggers -- "sink" --- Core
    SM -- "authority" --- Core
    Stores -- "persistence" --- Core
    Stores -- "read / write" --- FS
    CtxP -- "context fragments" --- Core
    Core -- "MCP client" --- MCPsrv

    classDef actor fill:#eef,stroke:#447,color:#112
```

Detail: **[High-Level Architecture](overview/High-Level-Architecture)**.

---

## Navigating

- The **[sidebar](_Sidebar)** is the authoritative index.
- The **[Glossary](overview/Glossary)** is the authoritative vocabulary.
- The **[Extensibility Boundary](overview/Extensibility-Boundary)** is the authoritative list of what is core vs. extensible.
- **[CLAUDE.md](CLAUDE)** governs how this wiki is maintained.

---

## Not here yet

stud-cli v1 is in-process with no extension sandbox. Registries for published extensions, signing, and pinning are future work. See [Extension Isolation](security/Extension-Isolation) and [Extension Integrity](security/Extension-Integrity) for the full posture.
