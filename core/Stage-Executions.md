# Stage Executions

A **stage execution** is a single running instance of an SM [stage](Glossary#stage) — a fresh LLM transcript block inside the [orchestrator session](Glossary#orchestrator-session). This page is the source of truth for how stage executions relate to sessions, what they inherit from the orchestrator, how the one-shot `grantStageTool` flow works, how fan-out and joins schedule, and how strict cancellation applies.

---

## The in-session rule

**Every stage execution runs inside the orchestrator session.** That is a contract, not an implementation detail. Specifically:

- Same [Session Manifest](Session-Manifest). No separate manifest, no manifest tree. The session-internal `revisionId` is unchanged across stages within the same session — stages do not bump it.
- Same active [Session Store](Session-Store). The stage's durable output lands in the SM's state slot; see [Turn boundary and persistence](#turn-boundary-and-persistence) below.
- Same active [interactor](Glossary#interactor) set. Every `ctx.host.interaction.request(...)` from inside a stage routes through the orchestrator session's active interactors (for example, the bundled TUI plus any other enabled interactor-capable UI).
- Same provider and model. A stage inherits the orchestrator's choices at the moment the stage starts.
- Same [security mode](Security-Modes). Mode is session-fixed (safety-critical invariant) — stages never reset it.

A stage is **not** a session. It is a fresh LLM transcript inside the orchestrator session, scoped by a [Stage Definition](Stage-Definitions) and driven by the [SM Stage Lifecycle](SM-Stage-Lifecycle).

### What extensions may still do on their own

This contract governs the **pipeline** the attached SM runs. An extension's implementation may, on its own responsibility, call the [Host API](Host-API) to open additional stud-cli sessions for its own purposes — for example, a script that orchestrates a sub-agent in a separate session. Those are **not** stage executions and are not governed by the SM contract; the SM contract neither blocks nor defines them. The SDK's job is to make the pipeline work; extension-authored sessions outside the pipeline are the extension author's business.

The bundled [`delegate` tool](Delegate-Tool) takes that allowance and gives it a contracted shape — a [child session](Subagent-Sessions) whose IP requests, audit chain, and cancellation cascade are linked to the parent session. See [Subagent Sessions](Subagent-Sessions) for the full child-session spec; that page is normative for subagents and stands alongside, not on top of, this stage-execution contract. Extension-opened sessions that do **not** go through `delegate` remain ungoverned by the wiki — they are the extension author's responsibility.

---

## Scope: stage-local, inherited, ambient

Everything a stage can observe or mutate falls into one of three scopes. The scope determines lifetime, visibility across stages, and what a crash preserves.

```mermaid
flowchart LR
    Orch[orchestrator session] -->|exposes| Amb[ambient / session-wide]
    Orch -->|snapshots at start| Inh[inherited at stage start]
    Inh -->|narrows via allowedTools| SL[stage-local]
    SL -->|lifetime ends| Gone[discarded at Exit or abort]
    Amb -->|visible to| Shared[every stage]
```

| Surface | Scope | Narrowing in stage | Source of truth |
|---|---|---|---|
| Stage-local LLM transcript (rendered body + `Act` messages) | Stage-local | — | [Stage Definitions](Stage-Definitions) |
| `ctx.attempts[]` (per-slot `{transcript, parsed?, parseError?, capHit, grants}`) | Stage-local | — | [SM Stage Lifecycle](SM-Stage-Lifecycle) |
| One-shot `grantStageTool` tokens | Stage-local | — | [One-shot tool grants](#one-shot-tool-grants) |
| `ctx.stageExecutionId`, `ctx.workflowRunId` | Stage-local / inherited (read-only) | — | [Idempotency surface](Concurrency-and-Cancellation#idempotency-surface-for-stage-authors) |
| Tool set | Inherited at start | Yes — `allowedTools` narrows; names never re-resolved | [Stage Definitions](Stage-Definitions) |
| Extension set | Inherited at start | No — stages do not enable additional extensions | [Session Manifest](Session-Manifest) |
| Trust decisions | Inherited at start | No — project trust etc. are session-scoped | [Project Trust](Project-Trust) |
| Interactor set | Inherited at start | No — stages use the orchestrator session's active interactors | [Interaction Protocol](Interaction-Protocol) |
| Provider / model | Inherited at start | No in v1 — stage-level selection is out of scope | [Providers](Providers) |
| Security mode | Inherited at start | No — mode is session-fixed | [Security Modes](Security-Modes) |
| Provider prompt cache, rate-limit counters | Ambient / session-wide | — | provider-specific |
| Hook registrations + hook state slots | Ambient / session-wide | — | [Hooks](Hooks) |
| Audit trail, event bus, command queue | Ambient / session-wide | — | [Execution Model](Execution-Model) |
| Session Store (state-slot writes) | Ambient / session-wide | — | [Session Store](Session-Store) |

**Stage-local** surfaces are created at `Setup` and discarded at `Exit` (or abort). **Inherited** surfaces are read-only during the stage — the stage sees whatever the orchestrator resolved at session start. **Ambient** surfaces are shared across every stage and every turn in the session; a stage mutating an ambient surface (e.g., writing its state slot) is visible to later stages and to session-level consumers **after the mutation's turn snapshot commits**. Inside a parallel fan-out compound turn, per-sibling state-slot writes buffer and do not become visible to peer siblings — see [Turn boundary and persistence](#turn-boundary-and-persistence) and [Extension State — Visibility inside a parallel fan-out](Extension-State#visibility-inside-a-parallel-fan-out-compound-turn).

Shadow resolution for tool names happens **once**, at orchestrator session start. A stage's `allowedTools: ["Bash"]` refers to whichever `Bash` the orchestrator resolved. Stages never re-resolve names.

---

## Stage-local transcript — what the LLM sees

Each stage execution's LLM request is composed of:

- **System prompt:** the stage's rendered body template (with `ctx` placeholders substituted).
- **History:** the stage's own `Act` messages so far — LLM turns, tool calls, and tool results within this stage execution.
- **Tool manifest:** the orchestrator-session tool set narrowed by `allowedTools`, plus the injected completion channel named by `completionTool` (see [Stage Definitions — Completion channel](Stage-Definitions#completion-channel-semantics)).
- **Context Provider contributions** targeting `COMPOSE_REQUEST` per their normal contract. See [Context Assembly — SM and assembly](Context-Assembly#sm-and-assembly).

**Session message history is not automatically replayed into the stage's transcript.** Prior stages' transcripts are not visible unless the SM explicitly placed their output into `ctx`. Isolation is by construction — implicit replay would defeat the stage's declared `completionSchema` and `allowedTools` bounds.

Compaction pressure is measured and applied per transcript, independently:

- The stage-local transcript compacts against the provider's model context window within `turnCap`.
- Session message history (cross-turn, user-visible exchanges) has its own compaction strategy and does not include stage transcripts.

See [Compaction and Memory](Compaction-and-Memory) for the unified compaction model.

---

## Turn boundary and persistence

When an SM is attached, stage executions map onto session-lifecycle turns under two cases. A session turn is still **non-overlapping** ([Execution Model § Reentrancy](Execution-Model#reentrancy)); parallel fan-out preserves that invariant by bundling all siblings + the optional join into a single compound turn rather than treating each sibling as its own turn.

### Sequential stages

Each sequential stage execution is its own session turn:

- `SessionTurnStart` fires at the stage execution's `Setup`.
- `SessionTurnEnd` fires at the stage execution's `Exit`.
- `Exit` triggers the turn snapshot — the SM's state-slot write plus any other per-extension state-slot writes pending since the previous turn boundary land durably.
- The stage-local transcript is **not** persisted in session message history. Only the SM's state-slot output, per-extension state writes, and audit events survive `Exit`.
- A mid-`Act` crash loses that stage's transcript and `ctx.attempts[]`; the previous stage's `Exit` snapshot is the restoration point.
- Crash resume re-runs the incomplete stage from `Setup`. Completed prior stages are not re-run because their outputs are in the state slot. See [Persistence and Recovery](Persistence-and-Recovery).

### Parallel fan-out (+ optional join) as a compound turn

When `Next()` returns `execution: "parallel"`, the fan-out group — every sibling plus the optional `join` stage — runs as **one compound turn**:

- `SessionTurnStart` fires **once**, when the scheduler begins spawning siblings.
- Each sibling's `StageEntered` / `StageExited` audit events still fire per execution and are totally ordered by `{timestamp, stageExecutionId}`; they are not session turn events.
- `SessionTurnEnd` fires **once**, after the last sibling's `Exit` (no join declared) or after the `join` stage's `Exit` (join declared).
- The turn snapshot commits at that single `SessionTurnEnd`. Per-sibling state-slot writes buffer in the stage execution and atomically land at the compound-turn snapshot alongside the join's state-slot write (if any). **Commit order is deterministic**: core applies buffered sibling writes in `NextResult.stages[]` index order, then — if declared — the `join` stage's write last. Each state-slot write replaces the entire slot payload (see [Extension State § Serialization](Extension-State#serialization)), so the final write in this sequence wins. Authors who need to combine sibling outputs therefore declare a `join` whose body reads the reduced `ctx.upstream` and writes the canonical payload — without a join, siblings writing the same slot mutually clobber and the last sibling by index wins.
- **Read visibility.** Every sibling reads the state slot as it stood at the start of the compound turn (the pre-fan-out snapshot). A peer sibling's in-flight write is **not** visible to other siblings, even after that sibling's `Exit` runs — the commit is deferred to compound-turn end. A `join` stage reads each sibling's reduced [`StageResult`](SM-Stage-Lifecycle#stageresult) via `ctx.upstream`; it does **not** see siblings' state-slot writes either until after the compound-turn snapshot commits and a subsequent sequential stage reads them. See [Extension State — Visibility inside a parallel fan-out](Extension-State#visibility-inside-a-parallel-fan-out-compound-turn).
- A mid-fan-out crash loses every in-flight sibling's transcript and `ctx.attempts[]`. Because no `SessionTurnEnd` fired, the compound-turn snapshot is the pre-fan-out `Exit`; the whole fan-out group re-runs from the scheduler's spawn step. See [Persistence and Recovery](Persistence-and-Recovery).
- A user cancel mid-fan-out is strict ([Concurrency and Cancellation](Concurrency-and-Cancellation)): every live sibling cancels, no `SessionTurnEnd` fires for this turn, and the session reverts to the pre-fan-out snapshot.

### Non-stage turns

Default chat without an attached SM, and user-facing turns that bypass the pipeline (e.g., interactive commands that the user issues mid-session), retain their existing turn-boundary semantics per [Execution Model § Turn stages](Execution-Model#turn-stages). They do not interact with the compound-turn model above.

---

## One-shot tool grants

During stage `Act`, the LLM may propose a tool call that is not in `allowedTools`. **Core auto-issues a `grantStageTool` interaction request** through the orchestrator session's active interactors; the stage author does not invoke this directly. The request is the system's deterministic response to an out-of-envelope proposal.

```mermaid
sequenceDiagram
    autonumber
    participant LLM as LLM (in Act)
    participant Core as core
    participant Interactor as active interactors
    LLM->>Core: tool call outside allowedTools
    Core->>Core: "mint proposalId +<br/>argsDigest"
    Core->>Interactor: "grantStageTool request<br/>(stageExecId, attempt,<br/>proposalId, tool, argsDigest,<br/>argsSummary)"
    Interactor-->>Core: approve | deny | defer
    alt approve
        Core->>Core: "mint grant token<br/>bound to {stageExecId,<br/>attempt, proposalId,<br/>tool, argsDigest}"
        Core->>Core: "consume token =<br/>SM-approve decision<br/>(mode gate bypassed)"
        Core->>Core: "guard hooks still run"
        Core-->>LLM: tool result
    else deny | defer
        Core-->>LLM: denied-tool-call result
    end
```

Key rules:

- **Binding is to proposal identity, not `(stage, tool)`.** Tokens cover `{stageExecutionId, attempt, proposalId, tool, argsDigest}`. A later proposal with different arguments — even for the same tool in the same stage — does not consume a prior token; core auto-issues a fresh `grantStageTool` request. This prevents laundering one approval into different calls.
- **Consumption = SM-approve.** Consuming a valid grant token skips the security-mode gate. [Guard hooks](Hooks#guard-hooks) still run and may deny the call (guard-deny wins in any mode; safety-critical invariant).
- **Scope is one call.** The token is single-use. There is no session-scoped or sibling-set variant in v1.
- **No cross-attempt persistence.** A token is single-use within its own attempt only. A retry (`Assert → retry`) starts attempt `N+1` with clean grant state; any out-of-envelope proposal in the retry is assigned a fresh `proposalId` and triggers a fresh `grantStageTool` prompt, even if the arguments are identical. Tokens do not leak across stage executions and do not survive a crash (stage state is ephemeral).
- **Headless behavior.** With no interactor, the request resolves per [Headless and Interactor](Headless-and-Interactor).

The `InteractionRequest.kind = "grantStageTool"` payload shape, the full field list, and the auto-issue trigger are specified in [Interaction Protocol — `grantStageTool`](Interaction-Protocol#grantstagetool).

---

## Fan-out, fan-in, joins

`NextResult { execution: "parallel", stages: [...], join? }` fans out siblings; the optional `join` stage runs once after every sibling reaches `Exit` with `ok`.

```mermaid
flowchart TD
    Start((parent exit)) -->|fan-out| Schedule["scheduler: spawn siblings"]
    Schedule -->|bounded by<br/>concurrency cap| A[sibling A]
    Schedule -->|spawn| B[sibling B]
    Schedule -->|spawn| C[sibling C]
    A -->|Exit verdict| WaitAll{all ok?}
    B -->|Exit verdict| WaitAll
    C -->|Exit verdict| WaitAll
    WaitAll -->|yes + join declared| Join[join stage]
    WaitAll -->|yes + no join| Done((pipeline continues))
    WaitAll -->|no: any failed| Cancel[strict cancel<br/>of remaining siblings]
    Cancel -->|all cancelled| WorkflowExit((WorkflowExit verdict=fail))
    Join -->|continues| Done
```

### Concurrency cap

Parallel fan-out is bounded by the session's **parallel stage cap**, specified in [Concurrency and Cancellation](Concurrency-and-Cancellation). If a `NextResult` names more stages than the cap, the scheduler runs them in batches; all siblings must still complete before the join.

### Join input

A declared `join` stage's `Setup` receives each sibling's `StageResult` as `ctx.upstream[i]`, indexed in `NextResult.stages` order. The join's own `Act` runs in a fresh transcript under the join stage's own `allowedTools` and `turnCap`.

### v1 join semantics

The join is a barrier with **fail-fast all-success** semantics per Q-4 — if any sibling fails, strict cancel aborts the rest and the workflow fails with `ExtensionHost/ParallelSiblingFailure`; the join does not run. `failurePolicy` / `joinPolicy` richer barriers (`bestEffort`, `anyOf`, `quorum`, `firstSuccess`) are reserved vocabulary for a future contract bump and are not in v1. See [SM Stage Lifecycle — v1 parallel = fail-fast all-success barrier (Q-4)](SM-Stage-Lifecycle#v1-parallel--fail-fast-all-success-barrier-q-4).

---

## Strict cancellation

**Strict cancel** is the cancellation semantics for stage executions:

- **User cancel on the orchestrator session cancels every in-flight stage execution.** All siblings, any join, and any cached grants are discarded.
- **Any stage failure aborts its siblings.** Siblings do not run `Exit`. The workflow ends.
- **No finalizer phase in v1.** Stage authors keep `Act` idempotent. Side effects written mid-`Act` (files on disk, external API calls, acquired locks) are not compensated.

The cancellation cascade (session → turn → stage → tool) is specified in [Concurrency and Cancellation](Concurrency-and-Cancellation). This page is the source of truth for the **stage** scope's rules; upstream scopes own their own.

### Why strict, not compensating

Compensation would require every stage to ship a reverse-action definition and would change the cost model for writing a stage from "author a prompt" to "author a prompt plus a reverse-script." That is the wrong ergonomic trade for v1, especially given that most failure cases are recoverable by the user simply re-running the workflow. The cost is explicit: uncompensated side effects survive abort. Mitigation: idempotent `Act`, tight `allowedTools`, and surface diagnostics in audit.

---

## State and persistence

All stage-local state — `ctx.attempts[]`, in-flight tool-call state, active `grantStageTool` tokens — is ephemeral. The only stage output that survives a crash is the SM's state-slot write during `Exit`. See [Turn boundary and persistence](#turn-boundary-and-persistence) above, the SM [State slot](State-Machines#state-slot) section, and [Persistence and Recovery](Persistence-and-Recovery) for the unified rule.

---

## Audit

Every stage-execution boundary emits an audit record, correlated by orchestrator session ID, turn ID, and stage-execution ID:

| Event | When |
|---|---|
| `StageEntered` | Stage execution begins — emitted as the first step of `Setup`, before any validation. A Setup-phase `StageInitFailed` emits after `StageEntered`. |
| `StageCheckGateResult` | `CheckGate` returns. Records the outcome and the policy. |
| `StageGranted` | A `grantStageTool` round trip resolves. Records the request fields, the winning interactor's verdict (`approve`, `deny`, `defer`), and the minted token ID on approve. |
| `StageAssertOutcome` | Assert returns (`ok`, `retry`, or `fail`). A `retry` re-enters Act; earlier attempts are preserved on `ctx.attempts[i]`. |
| `StageExited` | `Exit` runs. Records verdict, attempt count, transcript digest. |
| `StageCancelled` | Strict cancel fired before Exit. Records the cause (user cancel, sibling failure). |
| `WorkflowExit` | The pipeline has no more stages to schedule. Records the terminal verdict. |

See [Audit Trail](Audit-Trail).

---

## Related pages

- [State Machines contract](State-Machines)
- [SM Stage Lifecycle](SM-Stage-Lifecycle)
- [Stage Definitions](Stage-Definitions)
- [Session Lifecycle](Session-Lifecycle)
- [Session Manifest](Session-Manifest)
- [Concurrency and Cancellation](Concurrency-and-Cancellation)
- [Interaction Protocol](Interaction-Protocol)
- [Host API](Host-API)
- [Headless and Interactor](Headless-and-Interactor)
- [Persistence and Recovery](Persistence-and-Recovery)
