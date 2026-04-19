# Concurrency and Cancellation

How parallel work is managed and how cancellation propagates through stages, tools, and interactions.

---

## Concurrency pockets

A turn has a few bounded pockets of parallelism:

| Pocket | Where | Limits |
|---|---|---|
| Parallel tool calls | `TOOL_CALL` turn stage. | Bounded by the model's parallelism and the session's configured cap. |
| Parallel SM stage fan-out | A `NextResult` with `execution: "parallel"`. | Bounded by the session's **parallel stage cap** (see below); over-cap siblings run in batches. |
| Streaming token delivery | `STREAM_RESPONSE` turn stage. | Single stream per turn. |
| Sync hook fan-out | Every turn stage. | Hooks fire in ordering-manifest order; the turn stage awaits each. |
| Async observer fan-out | Every turn stage. | Dispatched on detached tasks; the turn stage does not await. See [Hooks](../contracts/Hooks). |
| UI event fan-out | Every turn stage. | Bounded queue per subscriber. |

Most of a turn is sequential. Parallelism is opt-in where it is safe and helpful; it is not a default mode.

The "parallel stage cap" is the session-configured maximum for simultaneously in-flight SM stage executions in a fan-out. Its default is modest (single-digit) because each stage execution is a full LLM transcript and the interactor's prompt bandwidth is the limiting resource. A `NextResult` that names more stages runs them in scheduler-chosen batches; the eventual join waits for all.

---

## Cancellation scopes

```mermaid
flowchart TD
    Session[session cancel] --> Turn1[turn cancel]
    Session --> Turn2[turn cancel]
    Turn1 --> Stage1[stage cancel]
    Turn1 --> Stage2[stage cancel]
    Stage1 --> Tool1[tool cancel]
    Stage1 --> Inter1[interaction cancel]
```

Four cancellation scopes, nesting upward:

| Scope | Signals |
|---|---|
| Tool | A single tool invocation. Triggered by timeout, guard-hook deny mid-call (rare), or explicit parent cancel. |
| Stage | A single SM [stage execution](Stage-Executions). Triggered by a sibling's failure, explicit strict-cancel from the orchestrator, or a parent turn cancel. |
| Turn | The current turn. Triggered by user action (`/cancel`), unrecoverable error, or session cancel. |
| Session | The entire session. Triggered by shutdown, crash, explicit `/save-and-close`. |

Cancellation at a higher scope cascades to lower scopes. A tool that handles cancellation cooperatively (checks its token between steps) exits cleanly. A tool that ignores the token is force-terminated after a grace period.

### Strict cancel for stage executions

Stage executions follow **strict cancel**. The rules:

- **User cancel on the orchestrator session cancels every in-flight stage execution.** All siblings and any cached one-shot grants are discarded.
- **Any stage failure aborts its siblings.** Siblings do not run `Exit`. The workflow ends with a failure verdict.
- **No finalizer phase in v1.** Stage authors keep `Act` idempotent so a re-run after abort or crash does not double-apply side effects. Side effects written mid-`Act` (files, locks, network calls) are **not** compensated.

This is the stage-scope's canonical specification; [State Machines](../contracts/State-Machines#cancellation) and [Stage Executions](Stage-Executions) link here rather than restate.

### Idempotency surface for stage authors

Because strict cancel does not compensate side effects and crash resume re-runs incomplete stages from `Setup`, any stage that touches external state must be written so a re-run produces the same outcome. Core exposes stable identifiers through `ctx` for use as idempotency keys:

| `ctx` field | Meaning | Stable across |
|---|---|---|
| `ctx.workflowRunId` | The ID of the current workflow execution (the SM's `attach → Workflow*` lifetime). | All stages in this workflow, including sibling fan-outs and retries. Regenerated on a new `/sm` run. |
| `ctx.stageExecutionId` | The ID of the current stage execution. | All attempts and re-entries of this single stage execution (does not include a re-run triggered by crash resume). |
| `ctx.attempts.length` | 1-based attempt number within this stage execution. | Within the current stage execution. |

A stage calling an external system should pass `ctx.workflowRunId` (or `workflowRunId + stageExecutionId`) as an idempotency key so a repeat call after abort or retry is a no-op at the service. Natural-idempotency patterns (content-addressed writes, `PUT` with stable keys, check-then-act against durable marks) are preferred over best-effort compensation.

### Safe envelope for parallel fan-out

Parallel siblings are bundled with the optional `join` into one **compound session turn** ([Stage Executions — Turn boundary and persistence](Stage-Executions#turn-boundary-and-persistence)). Visibility inside that compound turn is deliberately narrow:

- **Siblings read pre-fan-out state only.** Each sibling reads the SM's state slot as it stood at the compound turn's start. A peer sibling's state-slot write is buffered; it does **not** become visible to other siblings while the compound turn is in flight, even after that sibling's `Exit` runs.
- **Siblings read siblings only through the join.** The join stage receives every sibling's reduced [`StageResult`](../contracts/SM-Stage-Lifecycle#stageresult) via `ctx.upstream`. Siblings themselves see an empty `ctx.upstream`.
- **State-slot writes commit atomically at compound-turn end in a deterministic order.** Core applies the buffered sibling writes in `NextResult.stages[]` index order, then — if declared — the `join` stage's write last. Each write replaces the entire slot payload; the final write in the sequence wins. Without a `join`, siblings writing the same slot mutually clobber, so the canonical way to combine sibling outputs is to declare a `join` whose body reads the reduced `ctx.upstream` and writes the single authoritative payload.

Authoring guidance follows from the rule:

- **Prefer read-only parallel siblings.** Fan-out is cheapest and safest when the branch's purpose is to gather information (scan, classify, extract).
- **If a sibling must mutate external state, keep the scope tiny and terminal.** Small, naturally-idempotent writes (e.g., appending to a distinct key in a keyed store, creating a branch with a name derived from `stageExecutionId`) survive strict cancel without a reverse action. Broad mutations belong in a sequential stage after the join.
- **Never rely on a sibling's in-flight side effect.** If a later stage needs a sibling's output, it either reads the reduced `StageResult` through the join's `ctx.upstream`, or waits for a sequential stage that follows the compound-turn snapshot commit and reads the SM's state slot then.

These are authoring recommendations on top of the visibility rule, not gates. Core does not reject stages that mutate external state in parallel; it records the risk in the audit trail via the normal `StageEntered` / `StageExited` records and the stage-author's declared sensitivity tags. See [Stage Definitions](../contracts/Stage-Definitions#authoring-guidance) and [Extension State — Visibility inside a parallel fan-out](../contracts/Extension-State#visibility-inside-a-parallel-fan-out-compound-turn).

---

## Cancellation tokens

Extensions receive cancellation tokens through the [Host API](Host-API):

| Token | Granted to |
|---|---|
| `host.cancel.tool` | Tool executions. |
| `host.cancel.stage` | Stage-execution code (Setup, Init, CheckGate, Act, Assert, Exit). Superset of tool. |
| `host.cancel.turn` | Hooks, Context Providers, stage executions, tool executions (as a superset of stage). |
| `host.cancel.session` | Any long-lived resource (loggers, session store, remote clients). |

Tokens are **observed**, not driven, by extensions. An extension that wants to trigger a cancel does so through the appropriate API (`host.cancel.turn.request(reason)`), not by mutating a token.

---

## Parallel tool calls

```mermaid
sequenceDiagram
    autonumber
    participant Core
    participant ToolA
    participant ToolB
    Core->>ToolA: call A
    Core->>ToolB: call B
    par
        ToolA-->>Core: result A
    and
        ToolB-->>Core: result B
    end
    Core->>Core: merge results
```

Constraints on parallel calls:

- **Independence.** Tools are called in parallel only when the model proposes them as parallel-safe. Serial dependencies are serialized.
- **Approval serialization.** Approvals go through a single active [Interaction Protocol](Interaction-Protocol) interactor; see [Parallel Tool Approvals flow](../flows/Parallel-Tool-Approvals). Approvals are FIFO in tool-call order; the tool does not execute until its approval lands.
- **Cancellation fairness.** A cancel applies to all in-flight parallel calls at once.

---

## Backpressure

Core applies backpressure at three points:

| Point | Mechanism |
|---|---|
| Event bus to subscribers | Each subscriber has a bounded queue; overflow drops with a warning event, never blocks the producer. |
| Interaction protocol | Requests block the calling stage until the interactor answers. No timeout on user answers by default (configurable). |
| Tool execution | Per-tool `timeoutMs`; per-turn aggregate cap. |

The event bus is explicitly non-authoritative (see [Event Bus](Event-Bus)). A slow subscriber does not slow the turn — it loses events instead. Extensions that require reliable delivery subscribe as loggers (see [Loggers](../contracts/Loggers)).

---

## Reentrancy

Turn stages are not reentrant within a turn. A hook that tries to fire another hook on the same turn stage of the same turn is rejected. Cross-turn reentrancy is fine — a hook that records state and fires on the next turn is normal.

State Machines drive workflow progression via SM-stage `Next()` transitions that schedule subsequent SM stages, not by reentering the current turn stage. See [State Machines](../contracts/State-Machines) and [SM Stage Lifecycle](../contracts/SM-Stage-Lifecycle).

---

## Hook ordering under concurrency

Sync hooks fire **in order** at each stage boundary, per the [ordering manifest](../runtime/Extension-Discovery#the-ordering-manifest) for that stage × position — the stage awaits each one. Parallel tool calls do not fire their post-hooks in parallel — each tool's result threads through the post-`TOOL_CALL` hooks in tool-call-start order.

Async observers (see [Hooks](../contracts/Hooks)) do not participate in this ordering. Core dispatches them on detached tasks in registration order and does not await them; they may interleave freely with later stages of the same turn.

See [Hook Taxonomy](Hook-Taxonomy).

---

## Cancel grace periods

| Layer | Grace |
|---|---|
| Tool | 2 × `timeoutMs` before forced termination; a tool that does not cooperate is killed. |
| Interaction | No implicit cancel — an in-flight interaction request cancels via an explicit signal from the caller. |
| Turn | No hard cap; waits on the longest in-flight tool or interaction. |

Graces are **defaults**. Configuration may tighten; loosening them past safety is rejected by validation.

---

## Extension lifecycle on cancel

- A tool in-flight on cancel returns a typed `Cancelled` error from its promise; it does not observe a separate lifecycle callback.
- A sync hook in-flight on cancel is allowed to complete — sync hooks are short by contract.
- An async observer in-flight on cancel receives turn-level cancellation; session-close drains a bounded window, then hard-cancels outstanding tasks. See [Hooks](../contracts/Hooks).
- An extension being `deactivate`d drains its in-flight work respecting the cancel — see [Extension Lifecycle](Extension-Lifecycle).

---

## Related pages

- [Execution Model](Execution-Model)
- [Message Loop](Message-Loop)
- [Hook Taxonomy](Hook-Taxonomy)
- [Interaction Protocol](Interaction-Protocol)
- [Event Bus](Event-Bus)
- [Host API](Host-API)
- [Error Model](Error-Model)
- [Stage Executions](Stage-Executions)
- [State Machines contract](../contracts/State-Machines)
- [Parallel Tool Approvals flow](../flows/Parallel-Tool-Approvals)
