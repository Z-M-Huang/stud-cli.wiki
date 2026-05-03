### Introduction
- [Home](Home)
- [Vision](Vision)
- [High-Level Architecture](High-Level-Architecture)
- [Extensibility Boundary](Extensibility-Boundary)
- [Glossary](Glossary)

### Reading
- [Reading Paths](Reading-Paths)
- [LLM Authoring Guide](LLM-Authoring-Guide)
- [Wiki-as-Spec](Wiki-as-Spec)

### Core runtime
- [Execution Model](Execution-Model)
- [Message Loop](Message-Loop)
- [Concurrency and Cancellation](Concurrency-and-Cancellation)
- [Error Model](Error-Model)
- [Event and Command Ordering](Event-and-Command-Ordering)
- [Event Bus](Event-Bus)
- [Command Model](Command-Model)
- [Interaction Protocol](Interaction-Protocol)
- [Hook Taxonomy](Hook-Taxonomy)
- [Host API](Host-API)
- [Extension Lifecycle](Extension-Lifecycle)
- [Env Provider](Env-Provider)
- [Prompt Registry](Prompt-Registry)
- [Resource Registry](Resource-Registry)
- [Session Lifecycle](Session-Lifecycle)
- [Session Manifest](Session-Manifest)
- [Persistence and Recovery](Persistence-and-Recovery)
- [Stage Executions](Stage-Executions)
- [Subagent Sessions](Subagent-Sessions)

### Contracts
- [Contract Pattern](Contract-Pattern)
- [Versioning and Compatibility](Versioning-and-Compatibility)
- [Deprecation Policy](Deprecation-Policy)
- [Capability Negotiation](Capability-Negotiation)
- [Dependency Resolution](Dependency-Resolution)
- [Validation Pipeline](Validation-Pipeline)
- [Cardinality and Activation](Cardinality-and-Activation)
- [Extension State](Extension-State)
- [Conformance and Testing](Conformance-and-Testing)

### Category contracts
- [Providers](Providers)
- [Provider Params](Provider-Params)
- [Tools](Tools)
- [Hooks](Hooks)
- [UI](UI)
- [Loggers](Loggers)
- [State Machines](State-Machines)
- [SM Stage Lifecycle](SM-Stage-Lifecycle)
- [Stage Definitions](Stage-Definitions)
- [Commands](Commands)
- [Session Store](Session-Store)
- [Context Providers](Context-Providers)
- [Settings Shape](Settings-Shape)

### Context
- [Context Assembly](Context-Assembly)
- [Context Providers (overview)](Context-Providers-Overview)
- [Prompt Caching](Prompt-Caching)
- [Compaction and Memory](Compaction-and-Memory)

### Security
- [Trust Model](Trust-Model)
- [Project Trust](Project-Trust)
- [Extension Isolation](Extension-Isolation)
- [Extension Integrity](Extension-Integrity)
- [LLM Context Isolation](LLM-Context-Isolation)
- [Secrets Hygiene](Secrets-Hygiene)
- [Security Modes](Security-Modes)
- [Tool Approvals](Tool-Approvals)
- [MCP Trust](MCP-Trust)
- [Sandboxing](Sandboxing)

### Runtime behavior
- [Configuration Scopes](Configuration-Scopes)
- [Project Root](Project-Root)
- [Extension Discovery](Extension-Discovery)
- [Extension Installation](Extension-Installation)
- [Extension Reloading](Extension-Reloading)
- [Headless and Interactor](Headless-and-Interactor)
- [Determinism and Ordering](Determinism-and-Ordering)
- [Launch Arguments](Launch-Arguments)
- [Network Policy](Network-Policy)
- [Platform Integration](Platform-Integration)

### Operations
- [Observability](Observability)
- [Audit Trail](Audit-Trail)
- [Health and Diagnostics](Health-and-Diagnostics)

### Providers (bundled)
- [Protocol Adapters](Protocol-Adapters)
- [Model Capabilities](Model-Capabilities)
- [OpenAI-Compatible](OpenAI-Compatible)
- [Anthropic](Anthropic)
- [Gemini](Gemini)

### Integrations
- [MCP](MCP)

### Reference extensions
**Tools**
- [Bundled Tools](Bundled-Tools)
- [Context-Compaction](Context-Compaction)
- [Delegate Tool](Delegate-Tool)

**UI**
- [Default TUI](Default-TUI)
- [Default TUI — Fullscreen rendering mode](Default-TUI-Fullscreen-Mode)

**Session Stores**
- [Filesystem](Filesystem)

**Loggers**
- [File](File)

**Providers**
- [CLI-Wrapper](CLI-Wrapper)

**Hooks**
- [Guard Example](Guard-Example)
- [Transform Example](Transform-Example)
- [Observer Example](Observer-Example)

**Context Providers**
- [System Prompt File](System-Prompt-File)

**Commands**
- [Bundled](Bundled)

### Case studies
- [Ralph](Ralph)
- [LLM vs SM Orchestration](LLM-vs-SM-Orchestration)

### Flows
- [First Run](First-Run)
- [Default Chat](Default-Chat)
- [Tool Call Cycle](Tool-Call-Cycle)
- [Hook Interception](Hook-Interception)
- [Guard Deny Reproposal](Guard-Deny-Reproposal)
- [State Machine Workflow](State-Machine-Workflow)
- [SM Stage Retry](SM-Stage-Retry)
- [Hot Model Switch](Hot-Model-Switch)
- [Capability Mismatch Switch](Capability-Mismatch-Switch)
- [Session Resume](Session-Resume)
- [Session Resume Drift](Session-Resume-Drift)
- [Approval and Auth](Approval-and-Auth)
- [Interaction Timeout](Interaction-Timeout)
- [Headless Run](Headless-Run)
- [Parallel Tool Approvals](Parallel-Tool-Approvals)
- [Subagent Delegation](Subagent-Delegation)
- [Scope Layering](Scope-Layering)
- [Project First-Run Trust](Project-First-Run-Trust)
- [Reload Mid-Turn](Reload-Mid-Turn)
- [Compaction Warning](Compaction-Warning)
- [MCP Remote Tool Call](MCP-Remote-Tool-Call)
- [MCP Prompt Consume](MCP-Prompt-Consume)
- [MCP Resource Bind](MCP-Resource-Bind)
- [MCP Reconnect](MCP-Reconnect)

### Maintainers
- [CLAUDE.md](CLAUDE)
