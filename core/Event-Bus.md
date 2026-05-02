# Event Bus

> `contractVersion`: **1.2.0**

Core's outbound event transport. A typed stream of records that describe what happened, surfaced to subscribers in deterministic order. **Projection only** — the bus carries observations, never control.

---

## What the bus is for

The bus lets extensions (mainly UI and Loggers) **observe** the session: turns starting and ending, tool calls proposed and completed, hooks firing, extension-set reloads (`revisionId` bumps), capability negotiations, trust decisions, SM transitions. It is the runtime surface that makes the session visible.

What the bus is **not** for:

- **Not authoritative.** A decision that mutates session state (approve a tool call, attach an SM, switch a provider) flows through [Interaction Protocol](Interaction-Protocol), [Command Model](Command-Model), or SM authority — **never** through the bus.
- **Not reliable.** A subscriber with a full queue **drops** events; overflow is not backpressure on core.
- **Not synchronous control.** A subscriber cannot block a stage by refusing to accept an event.

---

## Event shape

```mermaid
classDiagram
    class Event {
        eventId : UUID
        correlationId : UUID
        sessionId : UUID
        revisionId : int
        turnId : UUID?
        emittedAt : Instant
        kind : string
        payload : Opaque
    }
```

| Field | Meaning |
|---|---|
| `eventId` | Unique per event. |
| `correlationId` | Threads events belonging to the same logical operation (turn, tool call, approval). |
| `sessionId` / `revisionId` / `turnId` | Locators. `sessionId` and `turnId` resolve against the [session manifest](Session-Manifest); `revisionId` is a session-internal monotonic counter — bumped on reload to thread events to the configuration in force, but **not persisted in the manifest**. See [Session Manifest](Session-Manifest). |
| `kind` | Typed discriminator (e.g., `ToolInvocationStarted`, `HookFired`, `StageEntered`). |
| `payload` | Kind-specific shape. |

---

## Ordering

Events are ordered:

- **Total order per session.** Every event has a monotonically increasing sequence within a session.
- **Causality preserved across stages.** A tool's `Started` event precedes its `Succeeded` event for the same `correlationId`.
- **Hook firing order matches the ordering manifest** for its stage × position.

This order is visible to subscribers. It is the lens through which replay tooling, audit queries, and UI rendering all work.

---

## Delivery model

```mermaid
flowchart LR
    Core[core emits event] --> Dist[bus dispatches]
    Dist --> Sub1[subscriber A queue]
    Dist --> Sub2[subscriber B queue]
    Dist --> Sub3[subscriber C queue]
    Sub1 --> A[subscriber A processes]
    Sub2 --> B[subscriber B processes]
    Sub3 --> C[subscriber C processes]
```

Each subscriber has a **bounded queue**:

- Overflow drops the event at the tail with a `SubscriberOverflow` event so the drop is itself observable.
- Subscribers process independently — one slow subscriber does not slow others or core.
- Core does not wait on acks; events are fire-and-forget relative to each subscriber.

---

## Subscription filters

A subscriber declares a filter in its contract / registration:

| Filter | Meaning |
|---|---|
| `kinds` | Specific event kinds (or `*`). |
| `minSeverity` | Diagnostic severity floor (informational, warn, error). |
| `correlationId` | Scope to a correlation — useful for debug subscribers. |
| `parentSessionId` | Restrict to events from a specific orchestrator session. `null` matches the orchestrator session itself; a session id matches its [child sessions](Subagent-Sessions). Useful for UIs that render a per-orchestrator subagent panel. |
| `subagentId` | Restrict to events from a specific [child session](Subagent-Sessions). `null` matches non-subagent events. |

Filters are advisory — core still delivers; the subscriber discards what does not match. This keeps filtering semantics simple and debuggable.

---

## The projection rule

"Projection only" means: **events describe. They do not decide.**

A UI that uses an event arrival to trigger a tool cancel is a bug. A hook that subscribes to its own `HookFired` event to observe a different hook's state is misusing the bus.

The rule forbidding control-flow smuggling exists because the bus is **lossy** (drops on overflow) and **asynchronous** (subscribers see events some time after emission). Authority must flow through synchronous, durable surfaces:

- User approval → [Interaction Protocol](Interaction-Protocol).
- Workflow decision → [State Machines](State-Machines).
- Session action → [Commands](Commands).

Extensions that require event timing for decisions are non-conformant.

---

## Event kinds (sketch)

| Domain | Example kinds |
|---|---|
| Session | `SessionStarted`, `SessionPersisted`, `SessionResumed`, `SessionClosed`, `RuntimeParamsNotResumed`, `ManifestSizeBudgetExceeded` |
| Turn | `SessionTurnStart`, `SessionTurnEnd`, `StagePreFired`, `StagePostFired` |
| Tools | `ToolInvocationProposed`, `ToolInvocationStarted`, `ToolInvocationSucceeded`, `ToolInvocationFailed`, `ToolInvocationCancelled` |
| Provider | `ProviderRequestStarted`, `ProviderTokensStreamed`, `ProviderReasoningStreamed`, `ProviderRequestCompleted`, `ProviderRequestFailed`, `ReasoningProviderPortabilityWarning` |
| Params | `ParamsChanged{paramPath, sourceLayer, redactedDelta, correlationId}` (emitted by `/params` and `--param` mutations; payload is a redacted delta, never raw values; see [Command Model § Mutation events](Command-Model#mutation-events) and [Provider Params](Provider-Params)) |
| SM | `SMAttached`, `SMDetached`, `StageEntered`, `StageInitFailed`, `StageCheckGateResult`, `StageAssertOutcome`, `StageExited`, `StageCancelled`, `StageGranted`, `WorkflowExit` |
| Subagent | `SubagentSpawned`, `SubagentEnvelopeApproved`, `SubagentEnvelopeDenied`, `SubagentEscalated`, `SubagentCompleted`, `SubagentHalted`, `SubagentAborted`. Payloads carry `parentSessionId`, `subagentId`, `depth`. See [Subagent Sessions](Subagent-Sessions) |
| Hooks | `HookFired` (includes guard decisions) |
| Manifest | `ManifestRevised` |
| Capability | `CapabilityNegotiated`, `CapabilityMismatch` (the `paramsAffected` field on `CapabilityMismatch` enumerates session params that won't apply after the switch — see [Capability Negotiation § Diagnostic shape](Capability-Negotiation#diagnostic-shape)) |
| Trust | `ProjectTrusted`, `MCPServerTrusted` |
| Compaction | `CompactionThresholdHit`, `CompactionStarted`, `CompactionCompleted`, `CompactionFailed`, `CompactionReasoningDowngraded`, `CompactionDoubleRan`, `DoubleCompactionConfigured` |
| Diagnostics | `ValidationDiagnostic`, `DeprecationWarning`, `SubscriberOverflow`, `ParamUnsupportedOnActive`, `ParamForbiddenKey`, `ParamSecretValue`, `ParamWireShape`, `ParamUnknown`, `ParamReserved`, `ParamCrossFieldInvalid` |
| Env | `EnvResolved` (metadata only) |

### Events from inside a child session

Every event emitted from the turn loop of a [child session](Subagent-Sessions) — `SessionTurnStart`, `ToolInvocationProposed`, `ProviderTokensStreamed`, etc. — carries the child's `subagentId` and the `parentSessionId` in the event payload alongside the existing locator fields. Subscribers that already subscribe to these kinds receive child-session events without changes; subscribers that want to filter to *only* the orchestrator session use the `parentSessionId` filter (subscribe with `parentSessionId == null`) or the `subagentId == null` filter for the same effect.

UIs that render the running subagent set MUST reconcile against an audit-backed snapshot — the canonical "which subagents are running" view exposed through the [Host API audit service](Host-API#audit--auditlogger) — rather than rely on event projection alone. The bus drops on subscriber overflow ([§ Delivery model](#delivery-model)); a UI that misses a `SubagentSpawned` would otherwise show a phantom-state panel until the next event reconciliation. Events are the fast path; the audit query is the source of truth.

Per-domain pages document the full set.

---

## Relation to the Audit Trail

The bus is the **projection** side. The [Audit Trail](Audit-Trail) is the **durable** side. Many events produce an audit record; the audit trail is what operators query later. Audit records never drop; events may.

Extensions that need durability subscribe as [Loggers](Loggers) or query the audit trail.

---

## Security notes

- **Events may carry references to secrets, never content.** A provider's `ProviderRequestStarted` may include `apiKeyRef`, never `apiKeyValue`.
- **Redaction is defense in depth.** Loggers with `redactSecrets: true` apply default redaction; the primary duty is on the emitter.
- **Drops are observable.** A `SubscriberOverflow` event from a security-relevant subscriber may itself be a signal — operators should alert on it.

See [Secrets Hygiene](Secrets-Hygiene).

---

## Related pages

- [Execution Model](Execution-Model)
- [Interaction Protocol](Interaction-Protocol)
- [Command Model](Command-Model)
- [State Machines](State-Machines)
- [Audit Trail](Audit-Trail)
- [Event and Command Ordering](Event-and-Command-Ordering)
- [Loggers](Loggers)
- [Provider Params](Provider-Params) — `ParamsChanged` event payload shape.

---

## Changelog

### 1.0.0 — initial

- Typed event stream with `eventId`, `correlationId`, `sessionId`, `revisionId`, `turnId`, `emittedAt`, `kind`, `payload`. Total order per session; causality preserved across stages; bounded subscriber queues with `SubscriberOverflow` events on drop.
- Projection-only invariant: control flow does not ride the bus. Authority flows through Interaction Protocol, Command Model, and SM authority surfaces.
- Subscription filters: `kinds`, `minSeverity`, `correlationId`. Filters are advisory; core delivers; the subscriber discards what does not match.

### 1.1.0 — Params domain; new diagnostic kinds

- New `Params` domain row with `ParamsChanged{paramPath, sourceLayer, redactedDelta, correlationId}` event payload. Emitted by `/params` and `--param` mutations; payload is a redacted delta. See [Provider Params](Provider-Params) and [Command Model § Mutation events](Command-Model#mutation-events).
- Existing rows extended with new diagnostic kinds: `RuntimeParamsNotResumed`, `ManifestSizeBudgetExceeded` (Session domain); `ReasoningProviderPortabilityWarning` (Provider domain); `paramsAffected` enrichment on `CapabilityMismatch` (Capability domain); `CompactionThresholdHit`, `CompactionStarted`, `CompactionCompleted`, `CompactionFailed`, `CompactionReasoningDowngraded`, `CompactionDoubleRan`, `DoubleCompactionConfigured` (new Compaction domain row); `ParamUnsupportedOnActive`, `ParamForbiddenKey`, `ParamSecretValue`, `ParamWireShape`, `ParamUnknown`, `ParamReserved`, `ParamCrossFieldInvalid` (Diagnostics domain).
- No changes to delivery semantics, ordering guarantees, or projection-only invariant.

### 1.2.0 — Subagent domain; child-session attribution on existing kinds

- New `Subagent` domain row with kinds `SubagentSpawned`, `SubagentEnvelopeApproved`, `SubagentEnvelopeDenied`, `SubagentEscalated`, `SubagentCompleted`, `SubagentHalted`, `SubagentAborted`. Payloads carry `parentSessionId`, `subagentId`, `depth`.
- New "Events from inside a child session" subsection: every existing event kind (turn, tool, provider, hooks, etc.) emitted from a child session's turn loop carries `parentSessionId` and `subagentId` alongside its existing locator fields. New filter shapes (`parentSessionId`, `subagentId`) are accepted in subscriber registration.
- Reconciliation guidance: UIs rendering the running subagent set MUST reconcile against an audit-backed snapshot, not pure event projection — events drop on subscriber overflow.
- No removal or shape change for pre-existing kinds; additive on top of 1.1.0.
