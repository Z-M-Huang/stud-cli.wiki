# Extensibility Boundary

This page is **the authoritative list** of what is extensible and what is core-only in stud-cli. The boundary is absolute: nothing in this wiki may imply a core-only surface can be replaced, and nothing may imply an extensible category is baked in.

When a page contradicts this one, this page is correct and the other page is a bug.

Terminology comes from the [Glossary](Glossary). The rule-of-thumb that drew the line appears at the bottom of this page and is restated in [CLAUDE.md](CLAUDE).

---

## Extensible (nine categories)

Every category below is pluggable via the normal [discovery](Extension-Discovery) and [validation pipeline](Validation-Pipeline). Each has a typed, versioned contract under `contracts/`.

| # | Category | What it plugs in | Cardinality | Contract home |
|---|---|---|---|---|
| 1 | **Providers** | LLM backend adapters. Each entry in `settings.json.providers` is keyed by a user-chosen id (the backend name); `protocol` is a field inside the entry that selects the [Protocol Adapter](Protocol-Adapters). | many loaded, many active | [contracts/Providers](Providers) |
| 2 | **Tools** | `ai-sdk` `tool()`-shaped units. Executor local or remote (MCP) | many loaded, many active | [contracts/Tools](Tools) |
| 3 | **Hooks** | Stage-scoped interception points; sub-kinds: transform / observer / guard | many loaded, many active; ordered | [contracts/Hooks](Hooks) |
| 4 | **UI** | Event subscriber, typed request/response interactor, and renderer-local region contributor; expressed via the contract's `roles` array | many loaded, many active (multiple subscribers, interactors, and region contributors may run concurrently; first-interactor-wins fan-out) | [contracts/UI](UI) |
| 5 | **Loggers** | Fan-out log sinks (file, stdout, remote) | many loaded, many active | [contracts/Loggers](Loggers) |
| 6 | **State Machines** | Authoritative workflow engines with turn/tool gating | many loaded, **one attached** | [contracts/State-Machines](State-Machines) |
| 7 | **Commands** | UI-agnostic slash-commands acting on the main session | many loaded, many active | [contracts/Commands](Commands) |
| 8 | **Session Stores** | Session persistence backends (write+read) | many loaded, **one active** | [contracts/Session-Store](Session-Store) |
| 9 | **Context Providers** | Structured contributors of prompt fragments, snippets, resources, system messages into the LLM request | many loaded, many active | [contracts/Context-Providers](Context-Providers) |

See [Cardinality and Activation](Cardinality-and-Activation) for the precise meaning of "loaded" vs "active" vs "attached" per category.

---

## Core-only (not extensible in v1)

Every surface below ships with the runtime and **cannot be replaced by an extension**. Extensions interoperate with these surfaces through the contracts above — they do not redefine them.

| Surface | Why core | Documented at |
|---|---|---|
| **Message loop stages** | Stage shape is the kernel ABI. Extensions attach via Hooks; they do not redefine stages | [core/Execution-Model](Execution-Model), [core/Message-Loop](Message-Loop) |
| **Event bus & command bus** | Transport primitives between core and UI. Extensions publish/subscribe; they do not replace the bus | [core/Event-Bus](Event-Bus), [core/Command-Model](Command-Model) |
| **Interaction protocol** | Typed request/response shape between core and UI interactor. Fixed schema | [core/Interaction-Protocol](Interaction-Protocol) |
| **Session format and lifecycle** | Serialization shape is fixed. Only the *store* is pluggable | [core/Session-Lifecycle](Session-Lifecycle), [core/Session-Manifest](Session-Manifest), [core/Persistence-and-Recovery](Persistence-and-Recovery) |
| **Context assembly & compaction** | Core subsystem. Context Providers feed inputs; compaction runs in core | [context/Context-Assembly](Context-Assembly), [context/Compaction-and-Memory](Compaction-and-Memory) |
| **Prompt Registry** | Core registry of prompt surfaces (including those contributed by MCP). Exposed to Commands and Context Providers | [core/Prompt-Registry](Prompt-Registry) |
| **Resource Registry** | Core registry of resource surfaces (including those contributed by MCP). Exposed to Context Providers and the context subsystem | [core/Resource-Registry](Resource-Registry) |
| **Env provider** | Central credential resolution. Extensions read env values through it; they do not replace it | [core/Env-Provider](Env-Provider) |
| **Host API surface** | What every extension can request from core: env reader, config reader, event publisher, audit logger, interaction requester, cancellation tokens, session accessor, workspace info | [core/Host-API](Host-API) |
| **Extension lifecycle manager** | init / activate / deactivate / dispose orchestration; reload safety; shutdown draining | [core/Extension-Lifecycle](Extension-Lifecycle) |
| **Configuration scopes** | Bundled + global + project layering rules are fixed by core | [runtime/Configuration-Scopes](Configuration-Scopes) |
| **Project root resolution** | Project is always `<cwd>/.stud/`; no walk-up | [runtime/Project-Root](Project-Root) |
| **Security modes** | `ask` / `yolo` / `allowlist` are bundled into core. Mode is session-fixed; policy-like gating goes through SM instead | [security/Security-Modes](Security-Modes) |
| **MCP client** | Core integration. Reads `mcp.json` under scope rules; surfaces tools via Tools contract, resources via Resource Registry, prompts via Prompt Registry | [integrations/MCP](MCP) |
| **Observability primitives** | Correlation IDs, spans, audit events. Loggers are extensions; the instrumentation itself is not | [operations/Observability](Observability) |
| **Audit record projection store** | Core-owned in-memory projection over audit records used by runtime diagnostics and child-session recovery. Extensions may emit audit events; they do not replace the projection store | [operations/Observability](Observability), [Subagent Sessions](Subagent-Sessions) |
| **Discovery and validation pipeline** | The loader is kernel. Extensions declare themselves; they do not redefine how declaration is processed | [runtime/Extension-Discovery](Extension-Discovery), [contracts/Validation-Pipeline](Validation-Pipeline) |

---

## Subagent sessions are core, not a new category

[Subagent sessions](Subagent-Sessions) are a core surface — they extend the existing session machinery rather than introducing a new extension category. The bundled [`delegate` tool](Delegate-Tool) is the only sanctioned entry point; it is a [Tools](Tools) extension (category 2 above), bundled in-tree because it integrates with the core child-session machinery and the [`approveSubagentEnvelope`](Interaction-Protocol#approvesubagentenvelope) interaction kind. No new extension category is added; nothing in the table above moves. The child-session runtime itself, including spawn validation, envelope enforcement, resume-scan recovery, and the in-memory subagent registry, remains core-owned.

The trust principal for subagent envelope authorization is the **user**, via the `approveSubagentEnvelope` Interaction Protocol kind. Letting an extension type pre-authorize subagent envelopes (an extensible "subagent policy" surface) was considered and rejected on the same grounds as security modes — a self-reported capability flag would let any project ship one that approves everything. If richer per-project subagent governance is needed, it goes through a State Machine: the SM can refuse to call `delegate` from its stages, or guard hooks can deny the `delegate` tool call before it spawns.

---

## Why some surfaces are core that might look extensible

A few choices surprise readers. They are documented here so the rationale is collocated with the boundary.

**Message loop stages.** Extensions need a stable set of attachment points. Letting an extension redefine stages would break every hook and every SM written against the old set. Stages are the kernel ABI.

**Event bus and command bus.** Both are transport, not content. Extensions can publish events and handle commands; swapping the bus itself is not a product capability a user would ever ask for.

**Session format.** The *shape* of a persisted session is fixed so that any [Session Store](Session-Store) can read any session — and so [resume](Session-Resume) can validate drift. The *storage medium* is the pluggable part.

**Context assembly.** Extensibility here happens one layer up: [Context Providers](Context-Providers) contribute inputs; core composes the request. Letting an extension replace assembly itself would let any extension silently reshape what the model sees.

**Prompt Registry and Resource Registry.** MCP prompts, MCP resources, and contextual artefacts need a single canonical place to live so Commands and Context Providers can discover them. Extensions publish into the registry; they do not run it.

**Env provider.** Every extension reading env its own way makes secrets hygiene impossible to audit. Core owns this surface so that `LLM Context Isolation` has a single enforcement point. See [Env Provider](Env-Provider) and [LLM Context Isolation](LLM-Context-Isolation).

**Host API.** A stable, versioned set of services every extension can rely on. Extensions cannot re-implement, wrap, or intercept Host API calls for other extensions.

**Extension Lifecycle manager.** Orchestration order and reload safety are cross-cutting invariants. One manager, one set of rules.

**Configuration scopes, project root, discovery, validation pipeline.** The loader is kernel. If extensions could change how extensions are discovered or validated, trust and reproducibility both go out the window.

**Security modes.** Three bundled values; mode is session-fixed. A pluggable security-mode extension category would let any project ship a mode that approves everything. If richer gating is needed, use a [State Machine](State-Machines).

**MCP client.** Day-1 integration, core-owned so the three MCP surface types (tools / resources / prompts) route to their distinct core destinations and so server trust inherits project trust cleanly.

**Observability primitives.** Instrumentation is kernel; sinks are extensions (see [Loggers contract](Loggers)).

---

## Rule of thumb

> **If an extension could replace it, declare it as an extension category. If an extension must interoperate with it, document it in `core/` and expose it only through the extension's contract.**

This is restated in [CLAUDE.md](CLAUDE) as rule 9.

Applied correctly, the rule has two visible effects:

1. An extension author never needs to patch core to add a new provider, tool, hook, UI, logger, SM, command, Session Store, or Context Provider.
2. An extension author never *can* patch core to change stages, the event bus, the session format, context assembly, the registries, the env provider, the host API, the extension lifecycle manager, configuration scopes, the project root, security modes, the MCP client, observability primitives, or the discovery/validation pipeline.

---

## Changing the boundary

This boundary can move over time. Promoting a core surface to an extensible category, or demoting a category to core, is a breaking change and is governed by [Versioning and Compatibility](Versioning-and-Compatibility) and the [Deprecation Policy](Deprecation-Policy). A boundary change requires:

1. A contract for the promoted category (or a core surface page for the demoted category) written first.
2. A migration path documented in the deprecation record.
3. Updates to this page, the [Glossary](Glossary), the [Reading Paths](Reading-Paths), and every page that referenced the old boundary.
