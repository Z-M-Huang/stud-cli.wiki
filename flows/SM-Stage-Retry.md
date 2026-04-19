# SM Stage Retry

An SM stage whose `Assert` returns `retry` loops back to `Act` within the same turn. This flow shows the transcript, the `ctx.attempts[]` accumulation, and the bounded-retry stop condition.

---

## Setup

- Session has an SM attached.
- Current stage declares `retryPolicy: { max: 3, backoffMs: 0 }`.
- `Act` invokes the LLM with a request; `Assert` checks whether the LLM's output satisfies a constraint declared by the stage.

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Core as message loop
    participant Stage as SM stage
    participant LLM as provider adapter
    participant Audit as audit trail

    Core->>Stage: Setup + Init
    Stage->>Stage: attempt 1 begins
    Stage->>LLM: Act — compose request
    LLM-->>Stage: response (stage-local transcript)
    Stage->>Stage: Assert — check constraint
    Stage-->>Core: "Assert returns retry<br/>reason: ConstraintNotMet"
    Core->>Audit: StageRetryScheduled(attempt=1, reason)
    Stage->>Stage: attempt 2 begins<br/>ctx.attempts[] has 1 entry
    Stage->>LLM: Act — compose request<br/>(ctx.attempts[] visible)
    LLM-->>Stage: response
    Stage->>Stage: Assert
    Stage-->>Core: Assert returns pass
    Core->>Audit: StagePassed(attempts=2)
    Stage->>Stage: Exit
    Core->>Core: turn boundary<br/>snapshot
```

---

## What `ctx.attempts[]` sees

| Attempt | `ctx.attempts[]` contents at `Act` | `ctx.attempts[]` contents at `Assert` |
|---|---|---|
| 1 | `[]` | `[]` (populated only on retry) |
| 2 | `[{ reason: "ConstraintNotMet", at: attempt1 }]` | same |
| 3 | `[{ ... }, { ... }]` | same |

`Act` can read the array to compose a retry-aware request: "on attempt 2, mention the constraint that failed." See [SM Stage Lifecycle § StageContext](../contracts/SM-Stage-Lifecycle#stagecontext).

---

## When retries are exhausted

```mermaid
flowchart LR
    Attempt3[attempt 3 fails Assert] --> Check{attempts <<br/>retryPolicy.max?}
    Check -->|no| Exhausted[retries exhausted]
    Exhausted --> Emit[emit StageFailed]
    Emit --> Next[Next — per on-fail transition]
    Next --> Halt[stage halts or transitions<br/>per stage definition]
```

Retry policy is bounded. On exhaustion the stage emits `StageFailed` and consults `Next()` for the on-fail transition. A stage without a declared on-fail transition halts the workflow; see [State Machines § Exit conditions](../contracts/State-Machines).

---

## What does not persist across attempts

- Stage-local `Act` transcript between attempts within one stage execution does **not** enter session message history. Only the **final** successful attempt's output lands in history at `Exit`.
- `ctx.attempts[]` is in-memory and is discarded at stage `Exit`.

A mid-retry crash loses the current stage execution entirely and resumes from the prior stage's `Exit` snapshot per [Persistence and Recovery § What survives a snapshot](../core/Persistence-and-Recovery#what-survives-a-snapshot-and-what-does-not).

---

## Audit trail

Every retry is auditable:

| Event | When |
|---|---|
| `StageEntered` | On `Setup`. Once per stage execution. |
| `StageAttemptStarted` | Per attempt. Carries attempt index. |
| `StageRetryScheduled` | Assert returned `retry`. Carries reason + attempt index. |
| `StagePassed` | Assert returned `pass`. |
| `StageFailed` | Retries exhausted. |
| `StageExited` | On `Exit`. Once per stage execution. |

---

## Related pages

- [State Machines](../contracts/State-Machines)
- [SM Stage Lifecycle](../contracts/SM-Stage-Lifecycle)
- [Stage Executions](../core/Stage-Executions)
- [Persistence and Recovery](../core/Persistence-and-Recovery)
- [State Machine Workflow](State-Machine-Workflow)
