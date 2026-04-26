### Introduction
- [Home](Home)
- [Vision](overview/Vision)
- [High-Level Architecture](overview/High-Level-Architecture)
- [Extensibility Boundary](overview/Extensibility-Boundary)
- [Glossary](overview/Glossary)

### Reading
- [Reading Paths](meta/Reading-Paths)
- [LLM Authoring Guide](meta/LLM-Authoring-Guide)
- [Wiki-as-Spec](meta/Wiki-as-Spec)

### Core runtime
- [Execution Model](core/Execution-Model)
- [Message Loop](core/Message-Loop)
- [Concurrency and Cancellation](core/Concurrency-and-Cancellation)
- [Error Model](core/Error-Model)
- [Event and Command Ordering](core/Event-and-Command-Ordering)
- [Event Bus](core/Event-Bus)
- [Command Model](core/Command-Model)
- [Interaction Protocol](core/Interaction-Protocol)
- [Hook Taxonomy](core/Hook-Taxonomy)
- [Host API](core/Host-API)
- [Extension Lifecycle](core/Extension-Lifecycle)
- [Env Provider](core/Env-Provider)
- [Prompt Registry](core/Prompt-Registry)
- [Resource Registry](core/Resource-Registry)
- [Session Lifecycle](core/Session-Lifecycle)
- [Session Manifest](core/Session-Manifest)
- [Persistence and Recovery](core/Persistence-and-Recovery)
- [Stage Executions](core/Stage-Executions)

### Contracts
- [Contract Pattern](contracts/Contract-Pattern)
- [Versioning and Compatibility](contracts/Versioning-and-Compatibility)
- [Deprecation Policy](contracts/Deprecation-Policy)
- [Capability Negotiation](contracts/Capability-Negotiation)
- [Dependency Resolution](contracts/Dependency-Resolution)
- [Validation Pipeline](contracts/Validation-Pipeline)
- [Cardinality and Activation](contracts/Cardinality-and-Activation)
- [Extension State](contracts/Extension-State)
- [Conformance and Testing](contracts/Conformance-and-Testing)

### Category contracts
- [Providers](contracts/Providers)
- [Tools](contracts/Tools)
- [Hooks](contracts/Hooks)
- [UI](contracts/UI)
- [Loggers](contracts/Loggers)
- [State Machines](contracts/State-Machines)
- [SM Stage Lifecycle](contracts/SM-Stage-Lifecycle)
- [Stage Definitions](contracts/Stage-Definitions)
- [Commands](contracts/Commands)
- [Session Store](contracts/Session-Store)
- [Context Providers](contracts/Context-Providers)
- [Settings Shape](contracts/Settings-Shape)

### Context
- [Context Assembly](context/Context-Assembly)
- [Context Providers (overview)](context/Context-Providers)
- [Compaction and Memory](context/Compaction-and-Memory)

### Security
- [Trust Model](security/Trust-Model)
- [Project Trust](security/Project-Trust)
- [Extension Isolation](security/Extension-Isolation)
- [Extension Integrity](security/Extension-Integrity)
- [LLM Context Isolation](security/LLM-Context-Isolation)
- [Secrets Hygiene](security/Secrets-Hygiene)
- [Security Modes](security/Security-Modes)
- [Tool Approvals](security/Tool-Approvals)
- [MCP Trust](security/MCP-Trust)
- [Sandboxing](security/Sandboxing)

### Runtime behavior
- [Configuration Scopes](runtime/Configuration-Scopes)
- [Project Root](runtime/Project-Root)
- [Extension Discovery](runtime/Extension-Discovery)
- [Extension Installation](runtime/Extension-Installation)
- [Extension Reloading](runtime/Extension-Reloading)
- [Headless and Interactor](runtime/Headless-and-Interactor)
- [Determinism and Ordering](runtime/Determinism-and-Ordering)
- [Launch Arguments](runtime/Launch-Arguments)
- [Network Policy](runtime/Network-Policy)
- [Platform Integration](runtime/Platform-Integration)

### Operations
- [Observability](operations/Observability)
- [Audit Trail](operations/Audit-Trail)
- [Health and Diagnostics](operations/Health-and-Diagnostics)

### Providers (bundled)
- [Protocol Adapters](providers/Protocol-Adapters)
- [Model Capabilities](providers/Model-Capabilities)
- [OpenAI-Compatible](providers/OpenAI-Compatible)
- [Anthropic](providers/Anthropic)
- [Gemini](providers/Gemini)

### Integrations
- [MCP](integrations/MCP)

### Reference extensions
**Tools**
- [Catalog](reference-extensions/tools/Catalog)
- [Bash](reference-extensions/tools/Bash)
- [Edit](reference-extensions/tools/Edit)
- [Ask-User](reference-extensions/tools/Ask-User)
- [Context-Compaction](reference-extensions/tools/Context-Compaction)
- [Web-Fetch](reference-extensions/tools/Web-Fetch)
- [Simple-Tools](reference-extensions/tools/Simple-Tools)

**UI**
- [Default TUI](reference-extensions/ui/Default-TUI)

**Session Stores**
- [Filesystem](reference-extensions/session-stores/Filesystem)

**Loggers**
- [File](reference-extensions/loggers/File)

**Providers**
- [CLI-Wrapper](reference-extensions/providers/CLI-Wrapper)

**Hooks**
- [Guard Example](reference-extensions/hooks/Guard-Example)
- [Transform Example](reference-extensions/hooks/Transform-Example)
- [Observer Example](reference-extensions/hooks/Observer-Example)

**Context Providers**
- [System Prompt File](reference-extensions/context-providers/System-Prompt-File)

**Commands**
- [Bundled](reference-extensions/commands/Bundled)

### Case studies
- [Ralph](case-studies/Ralph)
- [LLM vs SM Orchestration](case-studies/LLM-vs-SM-Orchestration)

### Flows
- [First Run](flows/First-Run)
- [Default Chat](flows/Default-Chat)
- [Tool Call Cycle](flows/Tool-Call-Cycle)
- [Hook Interception](flows/Hook-Interception)
- [Guard Deny Reproposal](flows/Guard-Deny-Reproposal)
- [State Machine Workflow](flows/State-Machine-Workflow)
- [SM Stage Retry](flows/SM-Stage-Retry)
- [Hot Model Switch](flows/Hot-Model-Switch)
- [Capability Mismatch Switch](flows/Capability-Mismatch-Switch)
- [Session Resume](flows/Session-Resume)
- [Session Resume Drift](flows/Session-Resume-Drift)
- [Approval and Auth](flows/Approval-and-Auth)
- [Interaction Timeout](flows/Interaction-Timeout)
- [Headless Run](flows/Headless-Run)
- [Parallel Tool Approvals](flows/Parallel-Tool-Approvals)
- [Scope Layering](flows/Scope-Layering)
- [Project First-Run Trust](flows/Project-First-Run-Trust)
- [Reload Mid-Turn](flows/Reload-Mid-Turn)
- [Compaction Warning](flows/Compaction-Warning)
- [MCP Remote Tool Call](flows/MCP-Remote-Tool-Call)
- [MCP Prompt Consume](flows/MCP-Prompt-Consume)
- [MCP Resource Bind](flows/MCP-Resource-Bind)
- [MCP Reconnect](flows/MCP-Reconnect)

### Maintainers
- [CLAUDE.md](CLAUDE)
