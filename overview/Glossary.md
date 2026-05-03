# Glossary

Authoritative terminology for the stud-cli wiki. If a term is load-bearing anywhere in the architecture, it is defined here. All other pages link to this page rather than redefining terms.

When you coin a new term while editing the wiki, add it here **first**, then use it.

---

## Load-bearing vocabulary

These terms are confused most often. They are defined in one sentence each and then elaborated.

### bundled
Ships inside the stud-cli package. Immutable at runtime. The **bundled layer** is the innermost of the three [configuration scopes](Configuration-Scopes) and records its origin in the [session manifest](Session-Manifest) as `bundled`. Example: the default filesystem [Session Store](Session-Store) is a bundled extension.

### built-in
Colloquial umbrella for "comes with stud-cli out of the box." **Do not use this term in normative pages.** Say either `bundled` (an extension we ship) or `core` (a surface that is not an extension).

### first-party
Maintained by the stud-cli project. Orthogonal to `bundled` — a first-party extension may ship `bundled`, or be available via a registry, or be an example in `reference-extensions/`. First-party is about authorship; bundled is about packaging.

### reference
Non-normative example intended to illustrate a contract. Lives under `reference-extensions/`. A reference extension is never the source of truth for a contract — the `contracts/` page is.

### default
The extension selected when the user has not picked another. "Filesystem Session Store is the default" means: if no `active` Session Store is chosen, the filesystem Session Store is activated. Defaults can change per session; `bundled` cannot.

### immutable
A bundled item cannot be modified in place. Global or project scope can **override** (same name, later layer wins) or **disable** (same name, marked disabled), but the bundled source is never edited.

### attached
The extension selected to exercise authority this session. Used for categories with cardinality "one active at a time" — especially [State Machines](State-Machines). An SM is **attached** when it has been chosen to gate the session's turns. An attached SM is also `loaded` and `active`.

### loaded
Successfully passed the [validation pipeline](Validation-Pipeline) and is resident in memory. Loaded ≠ active. Many SMs may be loaded; at most one is attached. Loaded ≠ activated — an extension can be loaded but not yet activated (see [Extension Lifecycle](Extension-Lifecycle)).

### active
Currently participating in session work. For unordered categories (Providers, Tools, Loggers, Commands, Context Providers, UI subscribers, UI interactors) all loaded enabled items can be active. For categories with single-selection semantics, Session Store has exactly one active member and State Machines have at most one attached member.

---

## Core architecture

### stud-cli
A minimalist coding-assistant CLI built on Vercel's `ai-sdk`. Core is a small plugin-host runtime; every capability is an extension.

### agentool
A sibling package by the stud-cli authors that ships AI-agent tools (and a `compactMessages` summarization function) as standalone Vercel AI SDK modules. stud-cli imports agentool's non-`task-*` tools at boot and registers them as bundled — see [Bundled Tools](Bundled-Tools). Compaction is wired through agentool's `compactMessages` function, called by the message loop on threshold and by the in-tree [Context-Compaction](Context-Compaction) tool on explicit trigger.

### core
The stud-cli kernel. Owns the message loop, event bus, interaction protocol, session format, context assembly, prompt/resource registries, env provider, host API, extension lifecycle, configuration scopes, security modes, MCP client, observability primitives, and the discovery/validation pipeline. Not pluggable. See [Extensibility Boundary](Extensibility-Boundary).

### extension
A pluggable unit loaded through the [discovery](Extension-Discovery) and [validation](Validation-Pipeline) pipeline. Every extension declares its `kind`, `contractVersion`, `requiredCoreVersion`, [lifecycle](Extension-Lifecycle), [config schema](Validation-Pipeline), [cardinality](Cardinality-and-Activation), and an optional [state slot](Extension-State).

### extension category
One of the nine pluggable shapes: [Providers](Providers), [Tools](Tools), [Hooks](Hooks), [UI](UI), [Loggers](Loggers), [State Machines](State-Machines), [Commands](Commands), [Session Stores](Session-Store), [Context Providers](Context-Providers).

### contract
The typed, versioned shape a category exposes to its extensions. Normative. Lives in `contracts/`. Must specify: shape, `contractVersion`, `requiredCoreVersion` range, lifecycle, config schema, loaded cardinality, active cardinality, state-slot behavior, validation severity, discovery path, registration rules, ordering rules, reload behavior, and interaction with core.

### contract version
Semver on a single category's contract. Breaking changes bump major. See [Versioning and Compatibility](Versioning-and-Compatibility).

### cardinality
How many of a kind may exist. Split into:
- **loaded cardinality** — how many may pass validation and be held in memory.
- **active cardinality** — how many may participate in session work at one time.
See [Cardinality and Activation](Cardinality-and-Activation).

### state slot
Per-extension storage persisted by the active [Session Store](Session-Store) alongside the [session manifest](Session-Manifest). The manifest records only slot metadata; the payload lives in a separate persistence surface owned by the store. An extension declares a state slot in its contract; core serialises it on session save and restores it on resume. See [Extension State](Extension-State).

---

## Execution model

### session
A single run of stud-cli from start to close. Has a [lifecycle](Session-Lifecycle) (idle → active → persisted → resumed → closed), a [manifest](Session-Manifest), and one [Session Store](Session-Store).

### turn
One user-visible pass of the [message loop](Message-Loop): the core walks input, composes a request, streams the response, executes tool calls, renders. Turns are the unit gated by [SM precedence](#sm-precedence).

### turn stage
A named point inside a single turn: `RECEIVE_INPUT`, `COMPOSE_REQUEST`, `SEND_REQUEST`, `STREAM_RESPONSE`, `TOOL_CALL`, `RENDER`, and others documented in [Message Loop](Message-Loop). Turn stages are core-owned and not extensible; [Hooks](Hooks) attach to them. **Distinct from an [SM stage](#stage).** Turn stages are core-owned turn-internal phases; SM stages are workflow units owned by an attached [state machine](#state-machine-sm). When both coexist, each SM stage execution runs its own pass of the turn stages internally — see [Message Loop § Stage sequence](Message-Loop#stage-sequence). When normative prose writes only `stage`, it refers to the SM stage unless the surrounding heading scopes it to `turn stage`.

### hook
A turn-stage-scoped interception point. Three sub-kinds:
- **transform** — rewrites the stage's payload.
- **observer** — fires and returns; does not change payload.
- **guard** — may block the stage (vote).
See [Hooks contract](Hooks).

### state machine (SM)
An authoritative workflow engine. The attached SM drives workflow as a **Stage pipeline** (see below) inside the orchestrator session and takes [SM precedence](#sm-precedence) on gated tool calls. **One attached per session; many may be loaded.** SMs are orthogonal to hooks (the SM owns coarse workflow flow; guard hooks own per-call argument-sensitive deny) and to commands (commands act on the orchestrator session and are never gated by the SM). See [State Machines contract](State-Machines).

### stage
Short for **SM stage** — a named unit of the SM workflow (e.g., `Plan`, `Build`, `Review`). A stage runs as a fresh LLM transcript block — a [stage execution](#stage-execution) — inside the [orchestrator session](#orchestrator-session), following the stage lifecycle `Setup → Init → CheckGate → Act → Assert → Exit → Next`. **Distinct from a [turn stage](#turn-stage).** Turn stages are core-owned turn-internal phases (`RECEIVE_INPUT`, `COMPOSE_REQUEST`, …); SM stages are workflow units an attached SM owns. Prose names the kind explicitly (`SM stage` / `turn stage`) whenever the distinction could be ambiguous. See [SM Stage Lifecycle](SM-Stage-Lifecycle).

### stage definition
The declared shape of a stage: a markdown body (the system-prompt template) plus frontmatter: `id`, `name`, `allowedTools`, `completionTool`, `completionSchema`, `retryPolicy`, `turnCap`, `resolutionPolicy`. All eight frontmatter fields are required. See [Stage Definitions](Stage-Definitions).

### stage execution
A single running instance of a [stage](#stage) — a fresh LLM transcript block inside the [orchestrator session](#orchestrator-session). Inherits the orchestrator's extension set, consent posture, active interactor set, and provider/model. Has no independent manifest. See [Stage Executions](Stage-Executions).

### orchestrator session
The outer [session](#session) that owns the manifest and runs the attached SM. Every stage execution runs **inside** this session — same session manifest, same `revisionId`, same store, same active interactor set. The SM contract does not forbid an extension script from creating additional sessions via the [Host API](#host-api) for its own purposes; those are not stages and are not governed by the SM contract. The bundled [`delegate` tool](Delegate-Tool) uses that allowance to open a [subagent](#subagent) child session. See [Stage Executions](Stage-Executions) and [Subagent Sessions](Subagent-Sessions).

### subagent
An LLM agent running in a [child session](#child-session) opened on behalf of an [orchestrator session](#orchestrator-session). A subagent has its own LLM transcript and turn loop, but is linked to the parent for shared interactor set, audit chain, cancellation cascade, and inheritance of mode, provider/model **(by default — optionally overridden at spawn via the [`delegate` tool](Delegate-Tool)'s `model` arg, see [Subagent Sessions § Model selection](Subagent-Sessions#model-selection))**, and project trust. Spawned by the bundled [`delegate` tool](Delegate-Tool); never a [stage execution](#stage-execution). Distinct from the orchestrator's own LLM exchange — a subagent runs in a separate session, not as a turn-internal block. See [Subagent Sessions](Subagent-Sessions).

### subagent session
The [session](#session) a [subagent](#subagent) runs inside. Aliased as **child session** in prose. Has its own ephemeral [session manifest](#session-manifest)-shaped record (not persisted in v1) and its own turn loop, and inherits the parent session's mode, provider/model **(by default — overridable at spawn via [`delegate.model`](Subagent-Sessions#model-selection))**, interactor set, project trust, and `--yolo` posture at spawn. Its IP requests fan out through the parent's active interactor set with a `subagentId` field for attribution. See [Subagent Sessions](Subagent-Sessions).

### child session
Synonym for [subagent session](#subagent-session). Used in prose where the parent-child relationship is the salient framing. See [Subagent Sessions](Subagent-Sessions).

### delegation
The act of an [orchestrator session](#orchestrator-session) opening a [subagent session](#subagent-session) by calling the bundled [`delegate` tool](Delegate-Tool). The orchestrator's tool call blocks until the subagent's turn ends naturally (first text-only assistant response), errors, or halts under headless mode. See [Subagent Sessions](Subagent-Sessions) and [Subagent Delegation flow](Subagent-Delegation).

### subagent envelope
The set of tool calls a [subagent session](#subagent-session) may invoke without per-call mode-gate prompting. Distinct from the SM-stage [envelope](#envelope): a subagent envelope is **proposed by the orchestrator's LLM and approved by the user** at spawn through the [`approveSubagentEnvelope`](Interaction-Protocol#approvesubagentenvelope) interaction; once approved, in-envelope tools bypass the child session's mode gate for that child session's lifetime. Out-of-envelope proposals follow the inherited mode gate normally. Under `--yolo`, the envelope auto-approves with no prompt. See [Subagent Sessions § Envelope](Subagent-Sessions#envelope) and [Tool Approvals § Subagent envelope](Tool-Approvals#subagent-envelope-and-child-session-approvals).

### escalation
Generic term for a tool call or question raised by a [subagent](#subagent) (or [SM stage](#stage)) that requires a fresh authoritative decision: an [Interaction Protocol](Interaction-Protocol) prompt to an interactor, or — when none is active — the headless emit-and-halt rule. The wiki prefers naming the specific interaction kind (`Approve`, `Ask`, `grantStageTool`, `approveSubagentEnvelope`) over the umbrella term in normative prose. See [Tool Approvals](Tool-Approvals) and [Headless and Interactor](Headless-and-Interactor).

### NextResult
The return value of a stage's `Next()` step: `{ stages, execution: "sequential" | "parallel", join? }`. The optional `join` stage runs once after all siblings reach `Exit` successfully and receives their aggregated outputs. See [SM Stage Lifecycle](SM-Stage-Lifecycle).

### CheckGate resolution policy
The per-stage declaration of how the stage responds when its `CheckGate` step returns `defer` or `block`. Enumerated in [SM Stage Lifecycle](SM-Stage-Lifecycle).

### completionTool
The tool name declared in a [stage definition](#stage-definition)'s frontmatter. A stage's LLM loop ends only when the LLM calls this tool, or when [turnCap](#turncap) fires — whichever comes first.

### completionSchema
The schema declared in a [stage definition](#stage-definition)'s frontmatter. When the LLM calls `completionTool`, the payload is parsed against this schema. `Assert` receives the parsed payload, the raw transcript, and any parse error. The schema is a **parse gate, not a truth gate** — semantic correctness is `Assert`'s job.

### turnCap
The declared maximum LLM turn count for a stage execution. If reached before `completionTool` fires, the stage exits with a cap outcome and `Assert` runs with the raw transcript. Required in every [stage definition](#stage-definition).

### envelope
The set of tool calls the attached SM has SM-approved for the current stage attempt: the stage definition's `allowedTools` **plus** any currently-active `grantStageTool` tokens minted for this attempt. A proposal **in-envelope** is SM-approved (mode gate bypassed, guard hooks still run); a proposal **out-of-envelope** triggers a core-auto-issued `grantStageTool` interaction that may approve (adding a token to the envelope), deny, or defer. Envelope scope is per attempt — tokens do not carry across `Assert → retry` re-entries and are discarded on a `retry-later` new stage execution. Distinct from `allowedTools` (the static contract field) and `grantStageTool` (the interaction kind that expands the envelope one call at a time). See [SM precedence](#sm-precedence), [SM Stage Lifecycle § Act](SM-Stage-Lifecycle#act), and [Interaction Protocol § grantStageTool](Interaction-Protocol#grantstagetool).

### event bus
Core → consumer pub/sub channel for projection. **Events are non-authoritative** — control flow does not ride the bus. UIs subscribe to reflect state; they do not gate state via events. See [Event Bus](Event-Bus).

### command bus
Core's UI-agnostic dispatch path for [Commands](Commands). Commands act on the main session and are orthogonal to SM.

### interaction protocol
Typed request/response between core and active UI interactors for ask-user, approval, and auth/device-code flows. Distinct from the event bus because control flow rides the protocol. See [Interaction Protocol](Interaction-Protocol).

### interactor
The UI role that answers [interaction protocol](Interaction-Protocol) requests. **Multiple interactors may be active concurrently** (race-to-answer; first response wins, late responses receive `Session/InteractionAlreadyAnswered`). Distinct from the **subscriber** and **region** roles — all UI roles are expressed via the UI contract's `roles` array under one `UI` extension category. See [UI contract](UI).

### region contributor
A UI role that contributes a renderer-local component to a target UI's sub-region, such as the bundled TUI's `statusLine` or `composer`. Region contributors customize projection and input chrome; they do not create a new core extension category or a new authority path. See [UI contract](UI) and [Default TUI](Default-TUI).

### host API
The services core exposes to every extension: env reader, config reader, event publisher, audit logger, interaction requester, cancellation tokens, session accessor, workspace info. Not pluggable. See [Host API](Host-API).

### extension lifecycle
The sequence every extension passes through: init → activate → (active) → deactivate → dispose. Core's [Extension Lifecycle manager](Extension-Lifecycle) orchestrates it, handles reload safety, and drains on shutdown.

---

## Context and memory

### context assembly
Core subsystem that builds the LLM request: system prompt + history + tool definitions + Context Provider output. Not extensible. Context Providers are the sanctioned inputs. See [Context Assembly](Context-Assembly).

### context provider
An extension that contributes prompt fragments, context snippets, resource references, or system messages to [context assembly](Context-Assembly). Returns zero or more [context fragments](#prompt-fragment) from a `provide(host)` call; each fragment declares its own kind, token budget, and priority. **No capability flags exist** — env / `settings.json` / credential / secret material is hard-banned from any fragment (see [LLM context isolation](#llm-context-isolation)). See [Context Providers contract](Context-Providers).

### prompt-fragment
A [Context Provider contribution kind](Context-Providers#contribution-kinds). A text chunk inlined into the message history or user-context section. Budget- and priority-bounded by the contract; see [Context Assembly](Context-Assembly).

### system-message
A [Context Provider contribution kind](Context-Providers#contribution-kinds). A string injected into the system-prompt layer of the assembled request. **Distinct from the wire `system` field** ([Protocol Adapters](Protocol-Adapters)) — `system-message` is the contribution-kind name; `system` is the adapter's argument-record field. Multiple `system-message` contributions merge into the single `system` field on the way to the provider.

### default system prompt
The bundled bytes written to the user's `system.md` ([SystemPromptFile](System-Prompt-File)) the first time stud-cli creates the global config directory. Not a runtime extension; not regenerated on subsequent launches. After first-run setup the file is the user's. See [SystemPromptFile § First-run scaffold](System-Prompt-File#first-run-scaffold).

### resource-binding
A [Context Provider contribution kind](Context-Providers#contribution-kinds). A pointer to an entry in the [Resource Registry](Resource-Registry); core fetches and **inlines** the referenced content during assembly. Also called a **binding** in prose.

### tool-hint
A [Context Provider contribution kind](Context-Providers#contribution-kinds). A structured hint steering the model toward or away from particular tools. Does **not** register new tools — that is the [Tools contract](Tools).

### snippet
Colloquial for a prompt-fragment-sized chunk of context. Normative pages prefer `prompt-fragment`; `snippet` appears in informal prose where brevity matters.

### inlining
The assembly-time act of fetching referenced content — for example, a [`resource-binding`](#resource-binding)'s target from the [Resource Registry](Resource-Registry) — and embedding it into the composed LLM request. Contrast with a **reference**, which points at content without embedding it.

### prompt registry
Core registry of prompt surfaces (including MCP prompts). Exposed to Commands and Context Providers. See [Prompt Registry](Prompt-Registry).

### resource registry
Core registry of resource surfaces (including MCP resources). Exposed to Context Providers and the context subsystem. See [Resource Registry](Resource-Registry).

### compaction
Summarization that runs when history pushes against context budget. Non-deterministic (the model summarizes). See [Compaction and Memory](Compaction-and-Memory) and [Determinism and Ordering](Determinism-and-Ordering).

### cache prefix
The leading slice of the assembled request a provider can serve from its prompt cache. The static layer is `system + tools`; the rolling layer is conversation history extended forward by each provider's native caching. See [Prompt Caching](Prompt-Caching).

### cache breakpoint
A protocol-level marker locking a [cache prefix](#cache-prefix). Anthropic uses explicit `cache_control: { type: "ephemeral" }` on the last system content block; OpenAI uses byte-stable serialization plus optional `prompt_cache_key`; Gemini 2.5+ relies on implicit caching with no breakpoint marker. See [Prompt Caching](Prompt-Caching).

---

## Providers and models

### provider
An extension that adapts an LLM backend. Each entry in `settings.json.providers` is keyed by a user-chosen id (typically the backend's name, e.g., `bailian`, `openai-prod`); the body declares `{ protocol, baseURL, apiKeyRef, models[] }` plus protocol-specific options. The map key is the provider id; `protocol` is a separate field that selects the adapter. See [Providers contract](Providers).

### protocol (adapter)
The wire shape a provider speaks (`openai-compatible`, `anthropic`, `gemini`, …). Resolved by the `protocol` field inside each provider entry — never by the `settings.json.providers` map key. See [Protocol Adapters](Protocol-Adapters).

### model
A named model identifier listed in a provider entry's `models[]` array. The active selection is the `(providerId, modelId)` pair; both `/provider` and `/model` adjust this pair. Models carry [capabilities](Model-Capabilities).

### capability
A runtime-discoverable feature of a model: streaming, tool-calling, structured output, multimodal, context size, reasoning, … A `/model` or `/provider` switch that would drop a capability the session depends on **fails fast**. See [Capability Negotiation](Capability-Negotiation).

### provider params
The bag of model-tunable knobs assembled at request time from `providers.<id>.defaultParams` (the static layer in `settings.json`) and any session/runtime overrides (`--param`, `/params`). Two zones: a **common bucket** (universal knobs every adapter forwards) and a **provider-native bucket** (fields per the adapter's own `configSchema`). Distinct from request-state structure (`system`, `messages`, `tools`) and from [stream gates](#stream-gates). See [Provider Params](Provider-Params).

### provider-native params
The per-adapter shape inside [provider params](#provider-params), mirroring the Vercel AI SDK's `providerOptions.<vendor>` shape verbatim. Each bundled adapter's contract page enumerates its accepted fields and value sets. The canonical wire shape is the AI SDK's camelCase form; provider wire snake_case (e.g., `output_config.effort`, `thinking_config.thinking_budget`) is documented as a translation note only.

### stream gates
The two inbound-stream filters declared per provider entry under a sibling `stream` block: `passReasoningToLoop` (whether reasoning deltas reach the message loop and event-bus subscribers) and `emitStepMarkers` (whether step-start/step-finish events are emitted). Locked at provider config — no runtime mutation. Govern event-bus delivery only; manifest persistence of reasoning content is governed separately by the Anthropic `sendReasoning` field.

---

## Persistence

### session manifest
The slim persisted record of a session: `messages`, `smState`, `mode`, and `projectRoot`, plus Session Store framing metadata (`sessionId`, `storeId`, `createdAt`, `updatedAt`). **Never stores resolved secrets** — only references. Does **not** persist the extension set, config hashes, capability probes, per-revision history, or origin layers — those are reconstructed at session start, not replayed from the manifest. See [Session Manifest](Session-Manifest).

### session store
The extension category for session persistence. Owns both read and write. **Exactly one active per session.** Filesystem store ships bundled as default. Resume must use the same store that wrote the session; cross-store resume is not supported. See [Session Store contract](Session-Store).

### resume
Reopening a persisted session. Core replays the manifest, restores state slots, and checks drift. Critical drift (missing provider, SM, Session Store) fails fast; optional drift warns. See [Session Resume flow](Session-Resume).

### serialization
Writing the [session manifest](#session-manifest) and per-extension [state slots](#state-slot) through the active [Session Store](Session-Store). Core owns the manifest shape; the store owns the on-disk or remote representation. The manifest records **references, never resolved secrets** (see [Secrets Hygiene](Secrets-Hygiene)). See [Persistence and Recovery](Persistence-and-Recovery).

---

## Configuration and discovery

### configuration scope
One of three layers: **bundled → global → project**. Applied in that order; later layers override earlier ones by name; new names extend. See [Configuration Scopes](Configuration-Scopes).

### global scope
Lives under `~/.stud/`. User-wide. Overrides bundled.

### project scope
Lives under `<cwd>/.stud/`. Overrides global. Entering a new project triggers a [project trust](Project-Trust) prompt.

### project root
Always `<cwd>/.stud/`. **No walk-up.** See [Project Root](Project-Root).

### ordering manifest
An abstract name for the declaration that determines load order inside an ordered category (e.g., [Hooks](Hooks)). The wiki deliberately does not name an on-disk file — implementation chooses. A project-scope ordering manifest that rewrites the full order emits a warning event. See [Extension Discovery](Extension-Discovery).

### discovery
The folder-scan process that finds candidate extensions across scopes. See [Extension Discovery](Extension-Discovery).

### validation pipeline
Load-time checks: shape → contract-version → core-version → config-schema → register. Severity per category. See [Validation Pipeline](Validation-Pipeline).

---

## Security

### project trust
A user-global decision to execute the `.stud/` of a project. Recorded in a trust list keyed by path. On first discovery of a new project, core prompts once. See [Project Trust](Project-Trust).

### trust list
The user-global record of trusted project paths. Stored in global scope. Clearing it re-arms the first-run prompt.

### security mode
The core-level gate for tool calls: **ask** (per-call prompt), **yolo** (no prompts), **allowlist** (named tools run freely; others prompt). Default: `ask`. **Mode is fixed for the session lifetime — no runtime switch.** See [Security Modes](Security-Modes).

### SM precedence
The rule that the attached SM's decision runs before the security mode gate for a tool call. **SM runs first on gated tool calls.** SM-approve (in `allowedTools` or matching `grantStageTool` token) → tool runs in any mode (mode gate bypassed, guard hooks still run). SM-deny (out-of-envelope proposal whose `grantStageTool` returned `deny`/`defer` or was headless auto-denied) → tool blocked in any mode. No SM attached → mode gate applies. The SM has no per-call "defer" verdict; its only levers are `allowedTools` at definition time and the winning interactor response to the core-auto-issued `grantStageTool`. See [Tool Approvals](Tool-Approvals).

### allowlist
Approval-key pattern list under security mode `allowlist`. Entries are **approval keys** (the `(toolName, approvalKey)` patterns produced by each tool's `deriveApprovalKey(args)`), not tool flat names. A pattern match approves the call without prompting; non-matching calls fall back to `ask`-style prompting. See [Tool Approvals](Tool-Approvals).

### headless
Running without an active interactor. Headless behavior is defined by SM-attachment and security mode. See [Headless and Interactor](Headless-and-Interactor).

### LLM context isolation
The invariant that env / `settings.json` / credentials / secrets never enter the LLM request. **Hard ban with exactly one sanctioned path: the user types the value directly into the input.** No capability flag, no Context Provider escape, no consent-gated opt-in. No bulk-read-env API. Session manifest never stores resolved secrets — only references. See [LLM Context Isolation](LLM-Context-Isolation).

### extension isolation (v1)
v1 runs all extensions **in-process with no sandbox**. Trust is enforced by project-trust prompts and extension review, not by a sandbox. Documented explicitly with enumerated future models. See [Extension Isolation](Extension-Isolation).

### redaction
The masking or removal of sensitive substrings — resolved secret values, env-reference contents, tokens — before a value leaves core into any sink: loggers, audit records, event-bus payloads, debug output. Redaction is the boundary control. Budget truncation is **not** redaction; a truncated payload may still contain the tail of a secret. See [Secrets Hygiene](Secrets-Hygiene).

---

## Observability

### correlation ID
An identifier attached to every stage event belonging to one turn (and propagated through tool calls). See [Observability](Observability).

### audit event
A durable record of an authoritative action: approvals, forced prompts, compaction fires, model/provider switches, extension-set revisions, trust decisions, SM transitions. See [Audit Trail](Audit-Trail).

### logger
The extension category for log sinks. Fan-out. Observers — not gates. See [Loggers contract](Loggers).

### sink
A downstream consumer of projection — a [Logger](Loggers), an observer [Hook](Hooks), or a UI subscriber. Sinks **observe** state; they never gate it. See [Event Bus § non-authoritative rule](Event-Bus).

---

## Integrations

### MCP
Model Context Protocol. Day-1 integration. `mcp.json` lists servers under scope rules. MCP surfaces route to **three distinct core destinations**: tools → [Tools contract](Tools), resources → [Resource Registry](Resource-Registry), prompts → [Prompt Registry](Prompt-Registry). See [MCP integration](MCP).

### MCP trust
MCP server startup inherits project-scope trust — a project's first-run prompt covers its `mcp.json`. Global `mcp.json` is trusted once at setup. See [MCP Trust](MCP-Trust).

---

## Meta

### wiki spine
The minimal reading path from Home → a reading path → a flow that delivers a complete mental model. Named in [Reading Paths](Reading-Paths).

### determinism
The property that the same inputs produce the same outputs. stud-cli is deterministic where it can be (context assembly, event ordering, stage scheduling, tool dispatch order) and non-deterministic where it must be (LLM sampling, compaction summarization, user input timing, the clock). Deterministic workflows keep their Context Provider inputs deterministic and their SM assertions independent of sampling noise. See [Determinism and Ordering](Determinism-and-Ordering).

### ai-sdk
Vercel's TypeScript SDK for LLM interaction. stud-cli builds on it; core speaks `ai-sdk` `tool()` shapes through the [Tools contract](Tools).
