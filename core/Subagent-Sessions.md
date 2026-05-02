# Subagent Sessions

> `contractVersion`: **1.0.0**

A **subagent** is an LLM agent running in a child [session](Session-Lifecycle) opened by the bundled [`delegate` tool](Delegate-Tool). The child session has its own LLM transcript and turn loop, but is linked to the parent for: shared interactor set, audit chain, cancellation cascade, and inheritance of mode, provider/model, project trust, and `--yolo` posture. This page is the source of truth for subagent identity, lifecycle, inheritance, the envelope mechanism, IP routing, audit, cancellation, headless behavior, and v1 limitations.

---

## Why subagents are not stages

Two architectural shapes could host a child agent loop:

- **A new SM stage execution** spawned by a tool. Rejected: stages run *inside* the orchestrator session ([Stage Executions](Stage-Executions)), inherit the orchestrator's provider and model with no override, treat each sequential execution as its own non-overlapping session turn, and require a `completionTool`. The bundled `delegate` tool would have to violate every one of those invariants.
- **A child session opened via Host API.** Accepted. The wiki anticipates this exact pattern at [Stage Executions](Stage-Executions#what-extensions-may-still-do-on-their-own): "An extension's implementation may, on its own responsibility, call the Host API to open additional stud-cli sessions for its own purposes — for example, **a script that orchestrates a sub-agent in a separate session**. Those are not stage executions and are not governed by the SM contract." `delegate` is the bundled tool that takes that allowance and gives it a contracted shape.

A subagent is **never** a stage execution and is **never** governed by the [State Machines contract](State-Machines). The [SM precedence](Glossary#sm-precedence) rules do not apply to subagents.

---

## Identity and lifecycle

```mermaid
stateDiagram-v2
    [*] --> Requested : orchestrator LLM calls delegate
    Requested --> EnvelopeApproval : core opens child session draft
    EnvelopeApproval --> Spawned : envelope approved (or auto-approved under --yolo)
    EnvelopeApproval --> Rejected : envelope denied
    Spawned --> Running : child session enters first turn
    Running --> Completed : first text-only assistant response
    Running --> Halted : IP request raised under headless without --yolo
    Running --> Aborted : cancellation cascade or crash
    Completed --> [*] : delegate returns result text
    Halted --> [*] : delegate returns haltStatus
    Aborted --> [*] : delegate returns aborted
    Rejected --> [*] : delegate returns Subagent/EnvelopeDenied
```

| State | Meaning |
|---|---|
| `Requested` | Orchestrator's LLM proposed a `delegate` tool call; the tool's input has been validated against the depth cap and the envelope-subset rule. |
| `EnvelopeApproval` | Core has computed the child-session identity (`subagentId`, `parentSessionId`) but the envelope has not yet been authorized. The interactor sees an `approveSubagentEnvelope` request. |
| `Spawned` | Envelope is approved; the child session is constructed with inherited posture and seeded envelope. |
| `Running` | Child session is in its turn loop ([Message Loop](Message-Loop)). |
| `Completed` | Child session's turn ends with an assistant message that contains text and zero tool calls. The text is the `delegate` tool's return value. |
| `Halted` | Child session raised an [Interaction Protocol](Interaction-Protocol) request under headless without `--yolo`; the child's turn halted per [Headless and Interactor § Headless emit-and-halt](Headless-and-Interactor#headless-behavior-emit-and-halt-q-7), and the `delegate` tool returns a typed `haltStatus` to the orchestrator. |
| `Aborted` | Cancellation cascaded from the parent session, or a crash occurred mid-turn. The `delegate` tool returns a typed `Subagent/Aborted` result. |
| `Rejected` | The envelope was denied (or the depth cap was exceeded, or the envelope contained unknown tool names). The `delegate` tool returns a typed denial to the orchestrator's LLM. |

A subagent always reaches a terminal state (`Completed`, `Halted`, `Aborted`, or `Rejected`); the parent's `delegate` tool call always returns or surfaces a typed error.

---

## Inheritance from the parent session

A child session inherits the following from the orchestrator session at the moment of spawn. Inheritance is **read-only** from the child's perspective for v1 — the child cannot mutate any of these.

| Surface | Inherited | Mutation in child? |
|---|---|---|
| Security mode (`ask` / `yolo` / `allowlist`) | Yes — same value | No (mode is session-fixed; the parent rule binds the child) |
| Provider and model | Yes — same `(providerId, modelId)` | No in v1 — per-subagent provider/model selection is out of scope |
| Active interactor set | Yes — child's IP requests fan out through the parent's interactors | No |
| Project trust | Yes — same trust posture for the same project root | No |
| `--yolo` launch flag | Yes — propagates to the child session | No |
| `projectRoot` | Yes — child session shares the parent's project root | No |
| Tool manifest | Inherited as the candidate set the child can call; further narrowed by the [envelope](#envelope) and the inherited mode gate | No |
| Attached SM | **Not** inherited. The child session has no attached SM. The parent's SM (if any) keeps owning its own pipeline; subagents are orthogonal to SM authority |

The inheritance rule mirrors [Stage Executions § Scope](Stage-Executions#scope-stage-local-inherited-ambient) at the session boundary: same provider/model/interactors/trust/mode for the same reasons (deterministic context for the child; no privilege amplification; no in-flight surface to drift).

---

## Envelope

The **subagent envelope** is the set of tools a subagent may call without invoking the inherited mode gate per call.

### Construction

The orchestrator's LLM **proposes** a `requestedEnvelope` in the `delegate` tool's arguments. Validation rules:

- Each tool name in `requestedEnvelope` must resolve to a tool in the **parent session's currently-active tool manifest** at the moment of the `delegate` call. An unknown name fails the call with `Subagent/EnvelopeInvalid` before the child session is opened. This is a strict-subset rule.
- An empty envelope is permitted. The child session falls back to the inherited mode gate for every tool call.

### Approval

Core auto-issues an `approveSubagentEnvelope` [Interaction Protocol](Interaction-Protocol#approvesubagentenvelope) request immediately after envelope validation. The request payload carries `subagentId`, `parentSessionId`, the requested envelope (tool names), the orchestrator-supplied `prompt` summary, and a redacted `argsSummary` so the user can see *what* the subagent is being asked to do, not just *which tools* it is being trusted with.

| Mode at parent | Behavior |
|---|---|
| Interactive (any security mode), no `--yolo` | The interactor prompts; user `approve` or `deny`. |
| Interactive with `--yolo` | Auto-approves the envelope. `approveSubagentEnvelope` is a tool-trust prompt and is part of the interactive-`--yolo` skip set per [Headless and Interactor § --yolo escape](Headless-and-Interactor#--yolo-escape). |
| Headless without `--yolo` | Emit-and-halt. The parent's `delegate` tool returns a typed halt status; no child session is opened. |
| Headless with `--yolo` | Auto-approves the envelope (the uniform headless `--yolo` rule). |

`approveSubagentEnvelope` is a single request, evaluated **once** at spawn. There is no per-call re-prompt for in-envelope tools and no re-evaluation if the user later disables a tool — the envelope's authorization is bound to the lifetime of this child session.

**Behavior on mid-run tool changes.** If a tool listed in the approved envelope is reloaded, disabled, shadowed by a higher-scope override, or removed from the parent's manifest while the child session is still running, the envelope's authorization remains valid for whatever **resolved tool identity** the child captured at spawn. Tools resolve their flat-name once at orchestrator session start (the same rule [Stage Executions § Scope](Stage-Executions#scope-stage-local-inherited-ambient) imposes on stage `allowedTools`); the child captures the same resolution and does not re-resolve. A tool that disappears mid-run still has its envelope grant — but a call to it will fail downstream because the tool no longer exists, not because the grant was revoked. The user has no in-run revocation lever in v1; cancelling the parent session is the only way to terminate a running subagent.

### Consumption

Once approved:

- An in-envelope tool call inside the child session **bypasses the child's mode gate**. Guard hooks still run (a guard-deny still wins). This mirrors the SM-stage [envelope](Glossary#envelope) consumption rule: an SM-approve bypasses the mode gate but never bypasses guard hooks.
- An out-of-envelope tool call inside the child session **follows the child's inherited mode gate** unchanged ([Tool Approvals](Tool-Approvals)). In `mode: ask` the user is prompted per call (with the prompt attributed to the subagent); in `mode: yolo` the call runs; in `mode: allowlist` the standard allowlist match applies. There is no separate `grantSubagentTool` interaction — out-of-envelope is a normal mode-gate path, not a stage-style envelope-widening operation.

### Why the user, not the LLM, approves

Letting the orchestrator's LLM unilaterally pick a mode-bypassing envelope would be a prompt-injection laundering channel: a compromised orchestrator could call `delegate(requestedEnvelope: ["bash"])` and run arbitrary shell without user awareness. The envelope-approval IP kind closes this channel — the user is the trust principal who decides whether the subagent gets a free hand for the listed tools. `--yolo` is the documented escape valve: in interactive mode it auto-approves tool-trust prompts (including `approveSubagentEnvelope`); in headless mode it auto-approves every Interaction Protocol prompt. See [Headless and Interactor § --yolo escape](Headless-and-Interactor#--yolo-escape) for the precise scope of `--yolo` in each mode.

---

## Interaction Protocol routing

Every IP request raised by the child session carries a `subagentId` field that the interactor MUST surface in its dialog. The shared interactor set fans out per the standard Interaction Protocol rules ([Interaction Protocol § Multiple interactors](Interaction-Protocol#multiple-interactors-q-9)).

### Cross-subagent serialization

Two subagents running concurrently may raise IP requests concurrently. The existing [Interaction Protocol](Interaction-Protocol) rules already serialize per-interactor FIFO and resolve cross-interactor by race-to-answer, but when two requests originate from different subagents at nearly the same instant, the user-visible order of prompts must be deterministic for audit and UX clarity.

**Subagent IP serialization invariant.** When the parent session has more than one running subagent, IP requests are serialized at the **parent session level** before fanning out to interactors. The serialization order is:

1. **By spawn order of the originating subagent** (lower `subagentId`'s `spawnedAt` timestamp wins ties; the wiki does not specify the ID generator beyond uniqueness within a session).
2. **By raise order within a subagent** for two requests from the same subagent.

This invariant is layered **on top of** the existing per-interactor FIFO rule; it does not replace it. From an interactor's perspective the prompts still arrive one at a time as before — the new rule only constrains the order in which core releases them when multiple subagent sources are queued.

The orchestrator session's own IP requests (e.g., approval prompts for the orchestrator's own out-of-envelope tools) are serialized into the same parent-level queue alongside subagent requests, by the same time-of-raise ordering. The orchestrator does not have priority over its children.

### Attribution in dialogs

Interactor implementations MUST display the `subagentId` (and SHOULD display a short label of the subagent's task) on every dialog raised by a child session. This is a UI requirement, not a protocol field — the protocol carries `subagentId`; the dialog presentation is the interactor's responsibility. See [Default TUI § Subagents panel](Default-TUI#subagents-panel) for the bundled UI's surface.

### `Ask` from a subagent

A subagent emitting `Ask("paste the API token")` falls under the [LLM Context Isolation](LLM-Context-Isolation) one-sanctioned-path rule: the user's typed answer is the only sanctioned channel for credential-shaped material into LLM context. The interactor MUST attribute the question to the subagent and SHOULD include a "answer is visible to subagent <id>'s model context" cue so the user is informed that the value enters the child session's transcript.

---

## Audit chain

Every record emitted from a child session carries an additional field:

| Field | Meaning |
|---|---|
| `parentSessionId` | The orchestrator session's `sessionId`. |
| `subagentId` | A session-unique identifier minted at `Requested` state. |
| `depth` | The orchestrator is at depth 0; first-level subagents are depth 1; etc. |

[Audit Trail](Audit-Trail) defines the new audit kinds (`SubagentSpawned`, `SubagentEnvelopeApproved`, `SubagentEscalated`, `SubagentCompleted`, `SubagentHalted`, `SubagentAborted`) and the actor type extension. The orchestrator's `delegate` tool call itself audits as `ToolCallApproved` / `ToolCallSucceeded` per the standard tool-call audit shape.

---

## Cancellation cascade

```mermaid
flowchart TD
    Sess[parent session cancel] -->|cascades to| Child1[child session A cancel]
    Sess -->|cascades to| Child2[child session B cancel]
    Child1 -->|cascades to| Turn1[child A turn cancel]
    Child2 -->|cascades to| Turn2[child B turn cancel]
    Turn1 -->|cascades to| Tool1[tool cancel inside child A]
    Turn2 -->|cascades to| Tool2[tool cancel inside child B]
```

[Concurrency and Cancellation](Concurrency-and-Cancellation) is the canonical specification for the cascade. Subagent-specific rules:

- A parent session cancel triggers strict cancel on every running child session before tearing down the parent.
- A child session's own `Aborted` does not propagate upward; the orchestrator's `delegate` tool call returns a typed `Subagent/Aborted` result and the orchestrator decides what to do next.
- There is no per-subagent cancel UI affordance in v1 — only session-level cancel cascades.

---

## Concurrency caps

Two caps bound subagent spawning:

| Cap | Default | Configurable | Source of truth |
|---|---|---|---|
| **Depth cap** (`maxDepth`) | 1 — a subagent cannot itself call `delegate` | Yes, via the `delegate` tool's `configSchema` | [Delegate Tool § Config](Delegate-Tool#config) |
| **Sibling cap** | The session's existing **parallel stage cap** | Yes, via session config | [Concurrency and Cancellation § Concurrency pockets](Concurrency-and-Cancellation#concurrency-pockets) |

The depth cap is enforced at `delegate` call time: a `delegate` invocation from a session whose depth is already at the cap fails with `Subagent/DepthExceeded` before any envelope approval prompt fires. The sibling cap reuses the parallel-stage cap because the user-visible bottleneck is the same: human approval bandwidth and provider concurrency.

---

## Headless behavior

Subagents follow the same uniform headless rule as everything else: any [Interaction Protocol](Interaction-Protocol) request raised by a child session in a headless parent session **emits and halts** per [Headless and Interactor § Headless emit-and-halt](Headless-and-Interactor#headless-behavior-emit-and-halt-q-7). The halt scope is the **child session's own turn** (a child session has its own turn loop; the parent's turn is unaffected at the IP layer because the parent did not raise the IP request).

The orchestrator's `delegate` tool call observes the halt as a structured return value:

```
{
  haltStatus: {
    requestKind: "approveSubagentEnvelope" | "Approve" | "Ask" | "Select" | "Confirm" | "Auth.DeviceCode" | "Auth.Password",
    correlationId: <string>,
    subagentId: <string>,
    decision: "halt",
    reason: "headless: no interactor and no --yolo escape"
  }
}
```

The orchestrator can then choose to terminate, retry under different conditions, or surface the halt to the user. `--yolo` is the only escape valve — when set on the parent, it propagates to the child and auto-approves every IP prompt.

---

## Persistence

Child sessions are **ephemeral in v1**:

- A subagent's transcript, in-flight tool-call state, and session-scoped approval cache are held in memory and discarded at terminal state.
- The parent [Session Manifest](Session-Manifest) does not record running subagents and does not persist any subagent state.
- A crash during a subagent run loses the subagent's transcript. On parent-session resume, the orchestrator's `delegate` tool call surfaces a `Subagent/Aborted` result from the [Audit Trail](Audit-Trail) (which **is** durable — every `SubagentSpawned` record persists, and resume reconstructs which subagents were in flight from the audit trail's record of which spawns lacked a corresponding `SubagentCompleted` / `SubagentHalted` / `SubagentAborted`).
- Persistent / resumable child sessions are out of v1 scope.

---

## Coexistence with attached State Machines

The parent session may have any [State Machine](State-Machines) attached. The child session does **not** attach an SM and does not enter the parent's SM `Next()` pipeline. SM precedence rules apply only to the parent's stage executions; subagents are orthogonal.

A stage's `allowedTools` envelope and a subagent's `requestedEnvelope` are distinct mechanisms with distinct trust principals (SM-author code vs. user-approved per spawn) and distinct interaction kinds (`grantStageTool` vs. `approveSubagentEnvelope`). They do not interact.

---

## Limitations (v1)

Called out so they are not rediscovered in production:

- **No per-session token / cost budget.** Concurrent subagents amplify provider cost; operators relying on cost ceilings must enforce them at the provider tier.
- **No persistent child sessions.** Crash loses in-flight subagents; resume reports them aborted.
- **No per-subagent cancel from the UI.** Only session-level cancel cascades.
- **No per-subagent provider/model selection.** Inherits from the parent at spawn.
- **No envelope amendment after spawn.** The user cannot grow or shrink the envelope mid-run; if a subagent needs a new tool, the inherited mode gate applies for that call.
- **No subagent-of-subagent in default config.** Depth cap default is 1.

Each of these is a deliberate v1 scoping decision — the design space is large and the load-bearing surface is the user-approved spawn envelope plus inherited posture. Future work may relax any limitation through a contract bump and a documented migration path; until then, the above set is closed.

---

## Related pages

- [Delegate Tool](Delegate-Tool) — the bundled tool spec
- [Subagent Delegation flow](Subagent-Delegation) — end-to-end sequence walkthrough
- [Stage Executions](Stage-Executions) — the contrast: stages run inside the orchestrator session
- [Interaction Protocol](Interaction-Protocol) — `approveSubagentEnvelope` kind
- [Headless and Interactor](Headless-and-Interactor) — emit-and-halt rule applied to subagent IP requests
- [Tool Approvals](Tool-Approvals) — subagent envelope and child-session approvals section
- [Audit Trail](Audit-Trail) — `parentSessionId`, `subagentId`, `depth` fields and `Subagent*` audit kinds
- [Event Bus](Event-Bus) — `Subagent*` event kinds
- [Concurrency and Cancellation](Concurrency-and-Cancellation) — cascade, depth and sibling caps
- [LLM Context Isolation](LLM-Context-Isolation) — child session subject to the same hard ban
- [Default TUI](Default-TUI) — Subagents panel and dialog attribution

---

## Changelog

### 1.0.0 — initial

- **A subagent is a child session opened via Host API by the bundled `delegate` tool, never a stage execution.** Stage Executions § "What extensions may still do on their own" is the originating allowance; this contract gives the pattern a normative shape.
- Lifecycle: `Requested → EnvelopeApproval → Spawned → Running → {Completed | Halted | Aborted | Rejected}`. Parent's `delegate` tool call always returns or surfaces a typed error.
- Inheritance from parent at spawn (read-only): mode, provider/model, interactor set, project trust, `--yolo`, `projectRoot`, tool manifest. SM is **not** inherited.
- **User-approved spawn envelope.** Orchestrator proposes `requestedEnvelope` (strict subset of the parent's active tool manifest); the new `approveSubagentEnvelope` Interaction Protocol kind prompts the user once at spawn. Approved envelope tools bypass the child session's mode gate for that child session's lifetime; out-of-envelope tools follow the inherited mode gate normally. `--yolo` auto-approves. No separate `grantSubagentTool` kind.
- **Subagent IP serialization invariant.** When the parent session has more than one running subagent, IP requests are serialized at the parent-session level before fanning out, ordered by spawn order of the originating subagent and raise order within a subagent. Layered on top of the existing per-interactor FIFO rule.
- Audit chain extends every child-session record with `parentSessionId`, `subagentId`, `depth`. New audit kinds: `SubagentSpawned`, `SubagentEnvelopeApproved`, `SubagentEscalated`, `SubagentCompleted`, `SubagentHalted`, `SubagentAborted`.
- Cancellation cascade extends `Session → Turn → Stage → Tool` with `Session → Child Session` at the top; parent-session cancel triggers strict cancel on every running child.
- Depth cap default 1; sibling cap reuses the existing parallel-stage cap.
- Headless rule unchanged: IP requests emit-and-halt the child's own turn; `delegate` returns a structured `haltStatus`. `--yolo` propagates to the child.
- Child sessions are ephemeral in v1; in-flight subagents do not survive a crash.
- Coexistence with attached SMs: orthogonal; subagents do not enter the SM's `Next()` pipeline.
