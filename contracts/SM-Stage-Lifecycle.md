# SM Stage Lifecycle

A single [stage execution](../overview/Glossary#stage-execution) runs a fixed seven-phase sequence. After the stage exits, `Next()` runs as the seventh phase and produces a [`NextResult`](../overview/Glossary#nextresult) that the pipeline uses to schedule successors. This page is the source of truth for the sequence, the return types, the retry semantics, the gate-resolution policy, and the parallel fan-out fail-fast rule.

> **contractVersion: 1.0.0** — companion page to [State Machines contract](State-Machines). Changes to the seven-phase lifecycle, StageContext mutation rules, or grantStageTool tuple semantics are recorded in the [Changelog](#changelog) below.

---

## The seven phases

```mermaid
flowchart LR
    Setup[Setup] -->|context ready| Init[Init]
    Init -->|prompt delivered| CheckGate[CheckGate]
    CheckGate -->|proceed| Act[Act]
    CheckGate -->|defer| Defer[resolution policy]
    CheckGate -->|block| Block[resolution policy]
    Act -->|outcome| Assert[Assert]
    Assert -->|ok| Exit[Exit]
    Assert -->|retry| Act
    Assert -->|fail| Exit
    Exit -->|result| Next[Next]
```

| Phase | Purpose | Input | Output |
|---|---|---|---|
| `Setup` | Prepare the `StageContext`. Resolve `allowedTools`, look up the [stage definition](Stage-Definitions), populate the `ctx.*` reserved fields, let the SM's preamble write its own `ctx.<name>` fields. | Orchestrator session state, inherited extension set, per-stage config. | `StageContext` |
| `Init` | Interpolate the body template against the populated `StageContext` and deliver the composed system prompt to the stage's fresh LLM transcript. No tool calls yet. | `StageContext` | `Initialized` |
| `CheckGate` | Check the stage's entry condition (a code predicate). Decide whether to run, defer, or block. | `StageContext` | `proceed` \| `defer` \| `block` |
| `Act` | Run the LLM transcript until the declared `completionTool` fires or `turnCap` is reached. Tool calls are gated by `allowedTools` (narrowing the orchestrator's set) plus any one-shot `grantStageTool` grants. | `StageContext` | `StageOutcome { transcript, parsed?, parseError?, capHit }` |
| `Assert` | Validate the outcome. Receives the `StageOutcome` plus the current attempt's `grants` and the full `attempts` history (derived from `StageContext`; see the [Assert](#assert) table for the fields it actually sees). Decides `ok`, `retry`, or `fail`. | `StageOutcome` + `StageContext` | `ok` \| `retry(reason)` \| `fail(reason)` |
| `Exit` | Run teardown side effects (emit audit records, write to the SM's state slot, surface outputs to siblings). Never runs on a strict-cancel abort. | `StageOutcome`, `AssertVerdict` | `StageResult` |
| `Next` | SM pipeline-control code inspects `stageResult` and SM state; returns a `NextResult` directing the pipeline to the successor stage(s). | `StageResult`, SM state slot | `NextResult` |

`Next` is the seventh and final phase of every completed stage execution. It is the SM's pipeline-control code — core invokes it once after `Exit` succeeds.

---

## `StageContext`

`Setup` returns a `StageContext` threaded through the remaining steps. The context is bound to the name `ctx` in authoring surfaces (stage body templates, `CheckGate` code, `Assert` code). Every field is addressed as `ctx.<name>`; there is no parallel namespace outside `ctx`.

Fields split into **core-provided** (populated by the runtime for every stage, no SM authoring needed) and **SM-provided** (the SM's pipeline code writes these, typically in `Setup`'s preamble, or they are inherited from a prior stage's `Exit` output). Both live in the same `ctx` namespace; core-provided names are reserved.

### Core-provided fields (reserved names under `ctx`)

| Field | Shape | Set at | Notes |
|---|---|---|---|
| `ctx.workflowRunId` | opaque string | `Setup` | The current workflow's ID. Regenerated on a new `/sm` run. See [Idempotency surface](../core/Concurrency-and-Cancellation#idempotency-surface-for-stage-authors). |
| `ctx.stageExecutionId` | opaque string | `Setup` | Unique per run of this stage execution; does not survive a crash. |
| `ctx.attempts` | list of `{transcript, parsed?, parseError?, capHit, grants}` | `Setup` (length 1) | Grows by one slot each `Assert → retry`. The current attempt is always the last element; prior attempts are finalized. See [Assert](#assert). |
| `ctx.upstream` | list of `StageResult` (possibly empty) | `Setup` | Predecessor outputs delivered to this stage execution. Shape depends on how the stage was scheduled: empty list on the entry stage and on a parallel sibling; `[predecessorResult]` on a sequential successor; `[siblingA, siblingB, ...]` on a `join` stage (indexed in `NextResult.stages` order). See [How successors receive `StageResult`](#how-successors-receive-stageresult). |
| `ctx.host` | [Host API](../core/Host-API) surface | `Setup` | Scoped to this stage execution. Exposes `session`, `events`, `audit`, `cancellation`, and `interaction.request` for the kinds the SM category owns (`Confirm`, `Select`, `Ask`). `grantStageTool` is **not** on this surface — it is core-auto-issued. |

These names are reserved. An SM that writes `ctx.attempts` (or any other core-provided name) is an authoring error surfaced at `Setup`.

### SM-provided fields (arbitrary names under `ctx`)

| Field | Shape | Set at | Notes |
|---|---|---|---|
| `ctx.<name>` the SM writes | SM-owned, any shape | `Setup`'s preamble, or inherited from a prior stage's `Exit` output | Free naming outside the reserved set above. Read by body templates (see [Stage Definitions § Template placeholders](Stage-Definitions#template-placeholders)) and by `CheckGate`/`Assert` code. Core does not coerce, validate, or enumerate these; the SM owns the names it picks. |

### StageContext mutation rules

`StageContext` has one writer window (`Setup`) and then freezes for SM authors. Core continues to mutate reserved fields under a controlled set of rules.

#### Per-phase ctx access matrix

Core enforces these rules at phase boundaries. An out-of-phase write (or any access in `Act`) returns `Validation/ContextMutationForbidden`.

| Phase | SM access | Who may mutate reserved fields |
|---|---|---|
| `Setup` | **read + write** — SM preamble populates `ctx.<name>` outside the reserved set. Writing a reserved name fails `Setup` with `StageInitFailed`. | Core populates reserved fields (`ctx.workflowRunId`, `ctx.stageExecutionId`, `ctx.attempts`, `ctx.upstream`, `ctx.host`) in this phase. |
| `Init` | **read only** — body template interpolation reads SM-authored fields. | None (reserved fields are fixed after `Setup`). |
| `CheckGate` | **read only** — gate predicate inspects `ctx`. | None. |
| `Act` | **none** — SM-authored code does not run during `Act`; core manages the LLM turn. | Core appends to `ctx.attempts[]` on each `Assert → retry` re-entry. |
| `Assert` | **read only** — outcome validation accesses `ctx.attempts`, SM-authored fields. | Core does not mutate ctx in this phase. |
| `Exit` | **read only** — teardown reads ctx to produce `StageResult`. | None (Exit is the SM's last window before `Next`). |
| `Next` | **read only** — pipeline controller may inspect ctx to choose successors. | None. |

#### Across stage executions

| Transition | ctx behaviour |
|---|---|
| `Assert → retry` re-entry of `Act` | `ctx.attempts[]` grows by one slot; no other core-provided field is rewritten; SM-authored fields are unchanged. |
| New stage execution (sequential successor, parallel sibling, `retry-later` re-entry) | A fresh `StageContext` is built. `ctx.stageExecutionId` is new; `ctx.attempts[]` is a single empty slot; `ctx.upstream` is populated per [How successors receive `StageResult`](#how-successors-receive-stageresult); SM-authored fields are **not** inherited from the prior execution. The SM carries anything it needs across executions through its state slot. |

There is no mid-`Act` mutation channel. An SM author who wants the stage's LLM turn to see a value it did not have at `Setup` must end the stage with `Assert → retry` and re-enter — the retry surface is an extra message in the existing transcript, not a re-render of `ctx`.

### Parallel-fan-out visibility

Each stage execution owns its own `StageContext`. Under a parallel fan-out (see [`NextResult.execution = "parallel"`](#next)):

| Relationship | What the stage sees in `ctx` |
|---|---|
| Sibling ↔ sibling | **No visibility.** Parallel siblings run with independent `StageContext` values. `ctx.upstream` is an empty list for each sibling (the pre-fan-out predecessor's `StageResult` is not forwarded into siblings in v1). A sibling that needs a shared input reads it from the SM's state slot as it stood at the start of the compound turn — peer siblings' in-flight writes are not visible. See [Stage Executions § Turn boundary and persistence](../core/Stage-Executions#turn-boundary-and-persistence) and [Extension State § Visibility inside a parallel fan-out](Extension-State#visibility-inside-a-parallel-fan-out-compound-turn). |
| Sibling → `join` | The `join` stage's `ctx.upstream` receives every sibling's `StageResult` in `NextResult.stages` order. Under v1 strict-cancel, the `join` runs only if every sibling reached `Exit` with `verdict: "ok"`. |
| Predecessor → sequential successor | `ctx.upstream = [predecessorResult]` on the successor. The reduced `StageResult` (typed fields plus optional `output`) is what crosses the boundary — the predecessor's transcript does not. |

`ctx.host.cancellation` tokens scope to the stage execution. A sibling failure strict-cancels the remaining siblings; their in-flight `Act` is aborted and `Exit` does not run — so nothing those siblings wrote to their `ctx` is observable after the fact. See [Concurrency and Cancellation](../core/Concurrency-and-Cancellation).

### Template resolution

`Setup` populates the `StageContext`; `Init` interpolates the body template against it (with `ctx` bound to the whole context object) and sends the composed system prompt. A placeholder that names a missing field fails at `Init` with an authoring diagnostic; see [StageInitFailed — authoring diagnostics before Act](#stageinitfailed--authoring-diagnostics-before-act). Resolution never reaches into env, settings, or session message history; see [Stage Definitions § What does not enter the body](Stage-Definitions#what-does-not-enter-the-body).

---

## Setup

`Setup` is where the stage becomes addressable. The step:

1. Emits `StageEntered` to the audit trail — this is the **first** record for the stage execution, regardless of whether Setup later succeeds or fails.
2. Looks up the [stage definition](Stage-Definitions) by ID in the SM's `stageRegistry`. An ID that does not resolve raises `StageInitFailed` (see [StageInitFailed](#stageinitfailed--authoring-diagnostics-before-act)) — this covers a misconfigured `entryStage` that somehow slipped past SM `init` validation as well as a `Next()`-returned ID that names an unregistered stage.
3. Resolves `allowedTools` against the orchestrator's live tool set. Names that the orchestrator did not already resolve at session start are **not** re-resolved here — shadow resolution happens once, at session start. A name missing from the live set is an authoring error surfaced by `Init` (see below).
4. Populates the `StageContext` — core fills the reserved `ctx.*` fields (`ctx.workflowRunId`, `ctx.stageExecutionId`, `ctx.attempts` initialised to a single empty slot, `ctx.upstream` populated per [How successors receive `StageResult`](#how-successors-receive-stageresult), `ctx.host`); the SM's preamble writes any SM-owned `ctx.<name>` inputs. If the SM writes a reserved name, `Setup` fails with `StageInitFailed`. The body template is not interpolated yet; `Init` renders it against this populated context.
5. If the stage declares `inputsSchema`, validates each element of `ctx.upstream` against it. A validation failure raises `StageInitFailed`; see [StageInitFailed](#stageinitfailed--authoring-diagnostics-before-act).

`Setup` does not call the LLM and never blocks on the user. On a `retry-later` re-entry, `Setup` runs from scratch — `ctx.attempts[]` is a fresh one-slot list and prior-attempt grants are discarded. The SM's state slot is the only channel that carries information from one stage execution to the next.

---

## Init

`Init` interpolates the body template against the populated `StageContext`, sends the composed system prompt to the orchestrator's provider under a **fresh transcript**, and injects the completion channel into the tool manifest. "Fresh transcript" means the stage has no visibility into prior stages' transcripts; successors see only their predecessors' reduced `StageResult` (the typed fields plus the optional SM-authored `output`), delivered via `ctx.upstream`. No channel — neither the state slot nor `ctx.upstream` — carries a full transcript across the stage boundary. See [Stage Definitions § What does not enter the body](Stage-Definitions#what-does-not-enter-the-body).

`Init` runs **once per stage execution**. `Assert → retry` re-enters `Act` in the existing stage transcript without re-rendering the body template; the retry signal is an extra message in that transcript rather than a new rendered system prompt. A `retry-later` re-entry, by contrast, creates a fresh stage execution and therefore runs a fresh `Setup → Init` against the new `StageContext`. See [Retry and attempts](#retry-and-attempts) and [Two retry budgets](#two-retry-budgets).

### `StageInitFailed` — authoring diagnostics before Act

Setup and Init collectively validate the stage's ability to enter `Act`. Any of the following fails the stage with a `StageInitFailed` authoring diagnostic:

| Phase | Failure cause |
|---|---|
| Setup | The stage ID (from `entryStage`, `NextResult.stages[]`, or `NextResult.join`) does not resolve in the SM's `stageRegistry`. A mistyped successor or an SM that forgot to register a stage surfaces here. `entryStage` registry membership is also validated at SM `init` (see [State Machines § Lifecycle](State-Machines#lifecycle)); a `Next()`-produced unknown ID fails at the next `Setup` as a runtime authoring diagnostic. |
| Setup | A reserved `ctx.*` name was written by SM code (e.g., the SM's preamble overwrote `ctx.attempts`). |
| Setup | The stage declares `inputsSchema` and an element of `ctx.upstream` does not satisfy it (see [Stage Definitions § Optional fields](Stage-Definitions#optional-frontmatter-fields)). |
| Init | An `allowedTools` name fails to resolve against the live tool set. |
| Init | A body template placeholder names a `StageContext` field that is not populated. |
| Init | The `completionTool` name collides with a registered tool in the live tool set. The completion channel uses a reserved per-stage namespace; see [Stage Definitions — Completion channel](Stage-Definitions#completion-channel-semantics). |
| Init | The provider/model in force does not satisfy the SM's required capabilities (`toolCalling: hard`); see [Capability Negotiation](Capability-Negotiation). |

### Scheduler outcome on `StageInitFailed`

`StageInitFailed` is an **authoring error**, not a runtime `Act` failure. The author must fix the stage definition (or the SM code that populates `ctx`) before the workflow can succeed. The scheduler handles it uniformly:

1. `CheckGate`, `Act`, `Assert`, and `Exit` do **not** run. The stage never entered `Act`, so no transcript, no attempt history, and no `StageResult` exist.
2. `Next()` does **not** run for this stage. An SM cannot recover from an authoring bug at runtime; the SM's own code is the thing that is broken.
3. The workflow terminates with a `WorkflowExit` event whose terminal verdict is `fail` and whose `reason` cites the `StageInitFailed` diagnostic.
4. The failure does **not** consume any `retryPolicy.maxAttempts` budget (Assert-retry budget is untouched) and does **not** advance any SM-owned `retry-later` counter (no stage-execution "attempt" happened).
5. Audit sequence: `StageEntered → StageInitFailed → WorkflowExit`. No `StageExited` is emitted — `Exit` is reserved for stages that completed `Assert`.

A `StageInitFailed` on a `retry-later` re-entry follows the same rule: the workflow aborts on the re-entry, the prior successful entries remain in the audit trail, and the SM's state slot retains whatever was last written to it.

---

## CheckGate

`CheckGate` runs code that returns one of three outcomes:

| Outcome | Meaning |
|---|---|
| `proceed` | Run `Act`. The common case. |
| `defer` | Skip this stage; re-enter later without error. How "later" is defined comes from the stage's `resolutionPolicy`. |
| `block` | Stop this stage branch; signal a structured failure upward. The pipeline's `Next()` does not run for this stage. |

### Resolution policy

Every stage definition declares `resolutionPolicy`, which tells the SM what `defer` and `block` mean for that stage:

| Policy | `defer` semantics | `block` semantics |
|---|---|---|
| `skip` | Treat as `ok` outcome with an empty result; `Next()` runs. | Fail the workflow. |
| `retry-later` | Re-enter the stage as a **new stage execution** (fresh `stageExecutionId`, fresh `ctx.attempts[]`, no inherited grants). Does **not** count against `retryPolicy.maxAttempts`; the re-entry budget is SM-owned. See [Two retry budgets](#two-retry-budgets). | Fail the workflow. |
| `abort-workflow` | Fail the workflow. | Fail the workflow. |

`resolutionPolicy` is a **required** frontmatter field ([Stage Definitions § Required frontmatter fields](Stage-Definitions#required-frontmatter-fields)); there is no omitted-field default. Authoring guidance for which value fits which shape of stage:

| Value | Fits stages that… |
|---|---|
| `retry-later` | Wait on an external condition (e.g., a long build finishing, an async artifact appearing). |
| `skip` | Are optional — the workflow proceeds whether or not they run. |
| `abort-workflow` | Encode a safety check on the gate — failing the gate means the workflow must not continue. |

The policy is part of the stage definition; it is not runtime-switchable.

---

## Act

`Act` runs the stage's LLM transcript under two bounds:

1. **Completion.** The loop ends successfully the first time the LLM calls the stage's injected completion channel (named by `completionTool`) with a payload the `completionSchema` accepts. Parse failure and plain-text replies do not end the loop — core returns a structured error or steering message and `Act` continues. See [Stage Definitions — Completion channel semantics](Stage-Definitions#completion-channel-semantics) for the five Act-ending branches.
2. **Turn cap.** `turnCap` is a required hard limit on LLM turns inside Act. If the cap fires first, Act ends with `capHit: true` and Assert receives the raw transcript with no parsed payload.

Tool calls inside Act that target a registered tool (not the completion channel) are gated first by `allowedTools`, then by [SM precedence](State-Machines#precedence-invariants) and the security-mode gate per the normal path. A tool the LLM proposes that is not in `allowedTools` and has no matching one-shot grant is denied before the security-mode gate sees it. The completion channel is **not** a registered tool — it always reaches the model and always bypasses `allowedTools`, mode gate, and guard hooks.

### One-shot tool grants and grantStageTool tuple binding

When the LLM proposes a tool call that is not in the stage's `allowedTools` and not covered by an already-minted grant token for the current attempt, **core auto-issues a `grantStageTool` interaction request** against the orchestrator's interactor. The stage author does not invoke this directly; it is not a Host-API surface available to SM code. A granted token is single-use, scoped to the proposal (bound to `{stageExecutionId, attempt, proposalId, tool, argsDigest}`), and does not outlive the current attempt. Consuming a matching token is an SM-approve decision — the security-mode gate is bypassed, guard hooks still run. There is no session-scoped or sibling-set variant in v1. See [Interaction Protocol § `grantStageTool`](../core/Interaction-Protocol#grantstagetool) and [Stage Executions § one-shot tool grants](../core/Stage-Executions#one-shot-tool-grants).

#### Tuple binding

Every grant token is bound to the five-field tuple `{stageExecutionId, attempt, proposalId, tool, argsDigest}`. Core derives a **deterministic, single-use token key** encoding all five fields. Changing any field — including the attempt number — produces a different key.

Key properties:
- **Deterministic**: equal tuples always produce the same key.
- **Single-use**: once core records a key as consumed in the grant registry, no second consumption is allowed for the lifetime of the stage execution.
- **Attempt-scoped**: keys from attempt `N` are not valid in attempt `N+1`. A `retry` starts with clean grant state; any out-of-envelope proposal in the new attempt triggers a fresh `grantStageTool` interaction request.
- **Not session-persisted**: grant registries are in-memory. On crash resume, all grants from prior executions are discarded.

Issuance and consumption of each token are recorded in the audit trail, referencing the full tuple. See [security/Tool-Approvals.md](../security/Tool-Approvals).

### Retry and attempts

Inside a single stage execution, `Act` may be re-entered via an `Assert → retry` verdict. Each re-entry appends a new slot to `ctx.attempts[]`; during attempt `N` (1-based) the current slot is `ctx.attempts[N-1]` and finalized prior attempts are `ctx.attempts[0..N-2]`. Each slot carries `{transcript, parsed?, parseError?, capHit, grants}` for its own attempt. One-shot grant tokens are single-use **within their own attempt only**; a retry starts attempt `N+1` with clean grant state and any out-of-envelope proposal triggers a fresh `grantStageTool` request even if the arguments are identical. See [Stage Executions — One-shot tool grants](../core/Stage-Executions#one-shot-tool-grants).

`retryPolicy` is per-stage and enforces the cap (`maxAttempts`) and backoff rules. Exceeding `maxAttempts` converts a `retry` verdict into a `fail`. This is the **Assert-retry** budget; the orthogonal `retry-later` re-entry budget is specified in [Two retry budgets](#two-retry-budgets).

### Two retry budgets

`Assert → retry` and `CheckGate → defer` (under `resolutionPolicy: retry-later`) are **separate re-entry budgets** driving different re-entry shapes. Do not conflate them.

| Budget | Scope | Trigger | Counter | `retryPolicy.backoff` | Persists across |
|---|---|---|---|---|---|
| **Assert-retry** | Within one stage execution. | `Assert → retry(reason)`. | `retryPolicy.maxAttempts`; exceeding converts the verdict to `fail`. | Applies between attempts. | In-memory only, on `ctx.attempts[]`. Does not survive a new `Setup` or a crash. |
| **retry-later** | Across stage executions. | `CheckGate → defer` with `resolutionPolicy: retry-later`. | SM-owned. The runtime does not bound it; the SM's state slot records how many times it has re-entered and when. | Does **not** apply. `retry-later` cadence is SM-authored (the SM reads its state slot in `CheckGate` and returns `defer` until the condition is right, then `proceed`). | The SM's state slot (the runtime's `ctx.attempts[]` resets to length 1 at each new stage execution). |

Each `retry-later` re-entry is a full new stage execution — a new `stageExecutionId`, a fresh `StageEntered` audit record, a fresh one-element `ctx.attempts[]`, and no inherited one-shot grant tokens from prior executions. An observer cannot distinguish the first entry of a stage from a `retry-later` re-entry except by the SM state slot and the prior audit records.

An SM that wants to bound `retry-later` re-entries writes the bound into its state slot and returns `block` from `CheckGate` once the bound is exceeded. There is no `retry-laterPolicy.maxAttempts` frontmatter field in v1.

---

## Assert

`Assert` is stage-author code. It receives:

| Field | Meaning |
|---|---|
| `parsed` | The parsed payload if `completionSchema` accepted it; otherwise absent. |
| `parseError` | The schema-validation error if `parsed` is absent; otherwise absent. |
| `transcript` | The full Act transcript for this attempt. |
| `capHit` | True if `Act` ended because `turnCap` fired rather than `completionTool`. |
| `grants` | This attempt's one-shot grant history: an ordered list of `{proposalId, tool, argsDigest, outcome, note?}` entries. `outcome` is `approve`, `deny`, or `defer`; `note` is the optional text the user attached. Populated only with grants issued during the current attempt — grants do not carry over from prior attempts. |
| `attempts` | All attempts in this stage execution **including the current one** as the last element. `attempts[attempts.length - 1]` mirrors this attempt's top-level fields (`{transcript, parsed?, parseError?, capHit, grants}`); `attempts[0..attempts.length - 2]` are finalized prior attempts. |

Assert returns one of:

| Verdict | Effect |
|---|---|
| `ok` | Proceed to `Exit`. |
| `retry(reason)` | Re-enter `Act` as a new attempt. Subject to `retryPolicy.maxAttempts`. |
| `fail(reason)` | Proceed to `Exit` with verdict `fail`. The failed `StageResult` is handed to `Next()`, giving the SM a chance to route to a recovery stage; in parallel fan-out, strict cancel aborts the surviving siblings and the workflow fails. See [Control flow matrix](#control-flow-matrix). |

`completionSchema` is a **parse gate, not a truth gate**. The schema confirms the LLM returned a well-shaped payload; `Assert` is where semantic correctness is checked. A stage that cares about correctness beyond shape must Assert on `parsed`.

---

## Exit

`Exit` runs exactly once per stage execution, if the stage execution completed (Assert produced `ok` or `fail`). It:

1. Writes the stage's output to the SM's state slot per the SM's schema.
2. Emits `StageExited` to the audit trail with the verdict and attempt count.
3. Produces the stage's `StageResult` (see below) for `Next()` and for any downstream `join`.

**`Exit` does not run on strict-cancel abort.** If any sibling fails, the orchestrator cancels the remaining siblings; those siblings do not run `Exit`. See [Concurrency and Cancellation](../core/Concurrency-and-Cancellation) for the full semantics and the reason `Act` side effects must be idempotent.

### StageResult

`Exit` produces a `StageResult` that the pipeline hands to `Next(stageResult)` and, on fan-out joins, composes into the join stage's `ctx.upstream`.

| Field | Type | Source | Meaning |
|---|---|---|---|
| `stageId` | string | frontmatter | The stage's `id`. |
| `stageExecutionId` | opaque string | runtime | Mirrors `ctx.stageExecutionId`. |
| `verdict` | `ok` \| `fail` | Assert | The verdict at Exit time. |
| `reason` | string (absent on `ok`) | Assert | The reason string from `Assert`'s `fail(reason)`. |
| `parsed` | any (absent on `fail` or `capHit`) | Act | The parsed `completionTool` payload on the `ok` success path. |
| `capHit` | boolean | Act | Mirrors `Act`'s outcome. Informs the successor whether the final transcript was truncated. |
| `attemptCount` | non-negative integer | runtime | `ctx.attempts.length` at Exit (includes the final attempt). `0` on a `skip`-synthetic `StageResult` because Act never ran; otherwise at least 1. |
| `output` | SM-authored shape (optional) | Exit code | Optional SM-authored payload the stage's `Exit` writes (e.g., a validated plan, a summarised diff). Successors read it via `ctx.upstream[i].output`. |

Only `output` is SM-authored; the other fields are populated by the runtime. `StageResult` **never** carries the full transcript — honour [LLM Context Isolation](../security/LLM-Context-Isolation) by reducing transcripts to structured payloads at Exit.

### How successors receive `StageResult`

Every stage execution starts with `ctx.upstream` populated as a list of `StageResult`. The list may be empty; its length depends on how the stage was scheduled:

| Stage shape | `ctx.upstream` contents |
|---|---|
| Entry stage (the pipeline's first stage) | Empty list `[]`. |
| Sequential successor | `[predecessorResult]` — a one-element list holding the predecessor's `StageResult`. |
| Parallel sibling | Empty list `[]`. v1 does not forward any sibling's pre-fan-out predecessor into its parallel siblings; siblings that need a **shared input** read it from the SM's state slot as it stood at the start of the compound turn. Peer siblings' in-flight writes are **not** visible — the compound turn's visibility rule defers every sibling's write to the snapshot at compound-turn end. See [Stage Executions § Turn boundary and persistence](../core/Stage-Executions#turn-boundary-and-persistence) and [Extension State § Visibility inside a parallel fan-out](Extension-State#visibility-inside-a-parallel-fan-out-compound-turn). |
| Parallel join | `[siblingA, siblingB, ...]` at the join's `Setup`, indexed in `NextResult.stages` order. Under v1 strict-cancel, the join runs only if every sibling reached `Exit` with `verdict: "ok"` — any `fail` aborts the rest and the join does not run. |

`inputsSchema` on a stage definition (see [Stage Definitions](Stage-Definitions#optional-frontmatter-fields)) validates each element of `ctx.upstream` individually. A stage with an empty `ctx.upstream` is vacuously valid. Validation runs at `Setup`; a failure raises an authoring diagnostic surfaced as `StageInitFailed` (see [Init](#init)).

---

## Next

After `Exit`, the SM's pipeline controller calls `Next(stageResult)` and returns a `NextResult`:

```mermaid
classDiagram
    class NextResult {
        stages : List~StageRef~
        execution : "sequential" | "parallel"
        join? : StageRef
    }
```

| Field | Meaning |
|---|---|
| `stages` | The successor stage IDs. Empty list → workflow done. |
| `execution` | `sequential` runs successors one after another; `parallel` fans them out with the platform's concurrency cap. |
| `join` | If present, runs once after **all** parallel siblings reach `Exit` with `ok`. Receives aggregated sibling outputs. If any sibling fails, the join does not run (strict cancel applies). |

`Next()` is the natural home for workflow branching. It inspects the `StageResult` and any SM state to choose successors.

### v1 parallel = fail-fast all-success barrier (Q-4)

Parallel fan-out in v1 is **fail-fast and all-success**. Any sibling failure immediately aborts the compound turn with `ExtensionHost/ParallelSiblingFailure` — surviving siblings are strict-cancelled and their `Exit` phase does not run. The join stage runs only if every sibling reaches `Exit` with verdict `ok`. There is no `failurePolicy`, no `joinPolicy`, and no way for the SM to opt into best-effort, any-of, quorum, or first-success aggregation inside a single `NextResult`.

The abort outcome surfaces with `ok: false` and a typed error:

| Field | Value |
|---|---|
| `error.class` | `"ExtensionHost"` |
| `error.code` | `"ParallelSiblingFailure"` |
| `error.failedSibling` | `stageId` of the first sibling to fail |

`join` receives a `ParallelJoinResult` keyed by stage ID only when all siblings succeed.

Authors who need partial-success semantics in v1 must express it outside the parallel fan-out — for example, by having each branch's `Assert` coerce a recoverable failure into an `ok` verdict whose `StageResult` payload records the error, and letting the join's stage logic classify those payloads.

Richer join policies are **planned, not in v1**:

| Planned field | Semantics (future) |
|---|---|
| `failurePolicy: abort \| continue` | `continue` would let siblings keep running after one fails. |
| `joinPolicy: bestEffort \| anyOf \| quorum(n) \| firstSuccess` | Alternate barriers to the current all-success default. |

These are reserved vocabulary. Until a future contract bump lands them, `Next()` authors should assume the strict all-success barrier.

---

## Control flow matrix

Which steps run, what `StageResult` (if any) is produced, whether `Next()` runs, and whether the workflow terminates — for every exit path. This is the single normative source; the earlier step-level tables cross-link here.

| Trigger | `Act` runs? | `Assert` runs? | `Exit` runs? | `StageResult` produced? | `Next()` runs? | `WorkflowExit` fires? |
|---|---|---|---|---|---|---|
| `CheckGate → proceed` → `Assert → ok` (happy path) | yes | yes | yes (verdict `ok`) | real, built by Exit | yes | only if `Next()` returns no successors |
| `CheckGate → proceed` → `Assert → retry` (within cap) | yes, re-entered as attempt `N+1` | yes (after re-entry) | no (not yet) | none (stage execution continues) | no | no |
| `CheckGate → proceed` → `Assert → retry` (cap exceeded) | runtime converts the verdict to `fail` | yes | yes (verdict `fail`) | real, built by Exit, `verdict: fail` | yes | only if `Next()` returns no successors *and* terminal verdict is `fail` |
| `CheckGate → proceed` → `Assert → fail` | yes | yes | yes (verdict `fail`) | real, built by Exit, `verdict: fail` | yes | only if `Next()` returns no successors *and* terminal verdict is `fail` |
| `CheckGate → defer` under `resolutionPolicy: skip` | no | no | no | **synthetic** (see [Synthetic `skip` `StageResult`](#synthetic-skip-stageresult)) | yes, with the synthetic `StageResult` | only if `Next()` returns no successors |
| `CheckGate → defer` under `resolutionPolicy: retry-later` | no | no | no | none | no — a new stage execution begins (fresh `stageExecutionId`); see [Two retry budgets](#two-retry-budgets) | no |
| `CheckGate → defer` under `resolutionPolicy: abort-workflow` | no | no | no | none | no | yes (terminal verdict `fail`, reason cites the gate) |
| `CheckGate → block` (any `resolutionPolicy`) | no | no | no | none | no | yes (terminal verdict `fail`, reason cites the gate) |
| `StageInitFailed` (Setup or Init authoring diagnostic) | no | no | no | none | no | yes (terminal verdict `fail`, reason cites the diagnostic; see [Scheduler outcome on StageInitFailed](#scheduler-outcome-on-stageinitfailed)) |
| Strict cancel (user cancel or sibling failure) | possibly partial, then aborted | no | no | none; the runtime emits `StageCancelled` in place of `StageExited` | no for the cancelled stage | yes (terminal verdict `fail`); see [Concurrency and Cancellation](../core/Concurrency-and-Cancellation) |

A few consequences worth calling out:

- `Exit` runs **only** when `Assert` produced a verdict (`ok` or `fail`). Every non-Assert exit path either synthesises a `StageResult` (skip) or produces none (retry-later, block, abort-workflow, StageInitFailed, strict cancel).
- `Next()` runs **only** when a `StageResult` exists — either built by `Exit` or synthesised by `skip`. This is the only rule the SM author has to remember about when its `Next()` code will be invoked.
- `WorkflowExit` with a `fail` verdict can arise from any of: a `fail`-verdict terminal stage, a `CheckGate → block`, a `defer` under `abort-workflow`, a `StageInitFailed`, or strict cancel.

### Synthetic `skip` `StageResult`

When `CheckGate → defer` resolves under `skip`, the runtime synthesises a `StageResult` so downstream stages can treat skipped and successful predecessors uniformly:

| Field | Value on a `skip` synthesis |
|---|---|
| `stageId` | The skipped stage's `id`. |
| `stageExecutionId` | The current execution's ID (the stage execution existed; it simply did not Act). |
| `verdict` | `ok`. |
| `reason` | absent. |
| `parsed` | absent. |
| `capHit` | `false`. |
| `attemptCount` | `0`. |
| `output` | absent. |

Downstream successors cannot distinguish a `skip`-synthesised result from an `ok`-verdict real result purely by `verdict`; they must consult `attemptCount === 0` or `parsed` absence if the distinction matters. An SM that wants the distinction visible in its `Next()` can record it in the SM's state slot at `CheckGate`.

---

## SM attach-after-slot-delivery

The SM category adds an `attach` phase after the standard `init → activate` extension lifecycle sequence. The ordering guarantee is:

```
init → activate → [state-slot delivery] → attach
```

On a resumed session, the extension lifecycle manager delivers state slots before firing `attach`. This means `attach` always sees the fully populated slot — it is safe for SM code in `attach` to read the slot and resume workflow state from a prior session.

On a fresh session (no prior slot), `attach` fires with the slot's initial-state shape (as declared in `stateSlot.schema`).

The SM contract declares an optional `attach(host)` lifecycle hook (returning a promise) — see the contract shape diagram in [State Machines](State-Machines).

See [Session-Lifecycle](../core/Session-Lifecycle) § Resumed and [Extension-Lifecycle](../core/Extension-Lifecycle).

---

## Crash resume

Stage execution state is in-memory. On crash resume, any incomplete stage executions re-run from `Setup`. `ctx.attempts[]` does not survive restart. This is why the SM's state slot must record enough per-stage progress that re-entry is safe and idempotent — not the transcript itself.

Stages that touch external state should use `ctx.workflowRunId` / `ctx.stageExecutionId` as idempotency keys so a re-run after crash or abort is a no-op at the external system. See [Idempotency surface for stage authors](../core/Concurrency-and-Cancellation#idempotency-surface-for-stage-authors) and [Persistence and Recovery](../core/Persistence-and-Recovery).

---

## Summary of return types

| Step | Returns |
|---|---|
| `Setup` | `StageContext`, or fails the stage with a `StageInitFailed` authoring diagnostic. |
| `Init` | `Initialized`, or fails the stage with a `StageInitFailed` authoring diagnostic. |
| `CheckGate` | `proceed` \| `defer` \| `block` |
| `Act` | `StageOutcome` |
| `Assert` | `ok` \| `retry(reason)` \| `fail(reason)` |
| `Exit` | `StageResult` |
| `Next` | `NextResult` |

---

## Related pages

- [State Machines contract](State-Machines)
- [Stage Definitions](Stage-Definitions)
- [Stage Executions](../core/Stage-Executions)
- [Concurrency and Cancellation](../core/Concurrency-and-Cancellation)
- [Interaction Protocol](../core/Interaction-Protocol)
- [Persistence and Recovery](../core/Persistence-and-Recovery)

---

## Changelog

### 1.0.0 — initial

- Seven-phase stage-execution sequence (`Setup → Init → CheckGate → Act → Assert → Exit → Next`).
- Per-phase `ctx` access matrix: write access is Setup-only; read access for Init, CheckGate, Assert, Exit, and Next; Act has no SM access. An out-of-phase write (or any access in `Act`) returns `Validation/ContextMutationForbidden`.
- One-shot `grantStageTool` tokens bound to the five-field tuple `{stageExecutionId, attempt, proposalId, tool, argsDigest}`. Deterministic, single-use, attempt-scoped, not session-persisted.
- SM attach-after-slot-delivery: extension lifecycle delivers state slots before firing `attach`, so `attach` always sees the populated slot.
- Parallel fan-out is fail-fast all-success: any sibling failure aborts the rest with `ExtensionHost/ParallelSiblingFailure`; join only runs on total success. Siblings start from the frozen pre-spawn ctx snapshot; per-sibling session turn boundaries are suppressed inside the compound turn; the join reports `joinReady: false` on failure.
