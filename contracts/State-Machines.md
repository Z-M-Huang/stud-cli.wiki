# State Machines

State Machine (SM) extensions are **authoritative workflow engines**. When attached, an SM drives the workflow as a **stage pipeline** — a deterministic sequence of named stages (e.g., `Plan → Build → Review`), each running as a fresh LLM transcript inside the [orchestrator session](../overview/Glossary#orchestrator-session). stud-cli's deterministic-workflow pitch rests on this contract.

> `contractVersion`: **1.0.0**
>
> **Pre-release.** No implementation exists yet. The contract may receive breaking edits in place under `1.0.0` until the first code is written. The changelog will record breaking bumps once that happens.

---

## Intent

Most coding assistants let the LLM pick the next move every turn. For workflows that must follow a fixed process — branch, write tests, implement, review, open PR — that drift is expensive: the LLM skips steps, repeats itself, or decides it is done before it is.

A State Machine is deterministic code that owns the workflow's next step. The LLM remains the **executor** — it writes code and calls tools — but the **authority** over "what happens next" sits in the SM. The SM expresses the workflow as a pipeline of **stages**, each with a narrow purpose, a fresh LLM transcript, a declared completion signal, and a `NextResult` that picks successor stages.

One SM attaches at a time. Many may be loaded and swappable between turns. See [Cardinality and Activation](Cardinality-and-Activation) for the precise definition of `attached`.

---

## Contract shape

```mermaid
classDiagram
    class StateMachineContract {
        kind : "StateMachine"
        contractVersion : SemVer
        requiredCoreVersion : SemVerRange
        configSchema : JSONSchema
        loadedCardinality : unlimited
        activeCardinality : one-attached
        stateSlot : required
        validationSeverity : conditional
        discoveryRules : DiscoveryRules
        reloadBehavior : between-turns
        pipeline : StagePipeline
    }
    class StagePipeline {
        entryStage : StageRef
        stageRegistry : Map~id, StageDefinition~
    }
    class StageDefinition {
        id : string
        name : string
        allowedTools : List~ToolName~
        completionTool : ToolName
        completionSchema : JSONSchema
        retryPolicy : RetryPolicy
        turnCap : int
        resolutionPolicy : "skip|retry-later|abort-workflow"
        body : markdown
    }
    StateMachineContract --> StagePipeline
    StagePipeline --> StageDefinition
```

A stage definition is **data** — markdown body plus frontmatter. The SM's code is the pipeline controller: what stage comes first, and what `Next()` returns after each stage. Stage-local authoring happens in the markdown frontmatter; flow authoring happens in code. See [Stage Definitions](Stage-Definitions).

---

## Stage pipeline at a glance

```mermaid
flowchart LR
    Start((entry)) --> Stage1[Plan]
    Stage1 -->|"NextResult<br/>sequential"| Stage2[Build]
    Stage2 -->|"NextResult<br/>parallel"| Fan1[Test]
    Stage2 -->|"NextResult<br/>parallel"| Fan2[Lint]
    Fan1 --> Join[Review<br/>join]
    Fan2 --> Join
    Join --> Stop((exit))
```

Each stage runs the lifecycle `Setup → Init → CheckGate → Act → Assert → Exit`, then `Next()` produces a [`NextResult`](../overview/Glossary#nextresult) that names successor stages and their execution mode (`sequential` or `parallel`) plus an optional `join` stage. The lifecycle is specified once in [SM Stage Lifecycle](SM-Stage-Lifecycle).

A stage execution runs **inside the orchestrator session** — same session manifest, same `revisionId`, same store, same interactor, same provider. Stages are **not** sessions; they are fresh-LLM-transcript blocks within the orchestrator session. This invariant is owned by [Stage Executions](../core/Stage-Executions), which also specifies extension-set inheritance, consent inheritance, and the `grantStageTool` one-shot grant flow.

The SM contract is silent on any additional sessions an extension's script may create through the [Host API](../core/Host-API) for its own purposes. Those are not stages and are not governed by this contract.

---

## Precedence invariants

These are load-bearing and repeat across the wiki where a reader may land cold:

- **SM runs first on gated tool calls.** The attached SM's stage-level policy (`allowedTools` for the current stage, plus any active one-shot `grantStageTool` grant token) is evaluated before the security-mode gate.
- **SM-approve → tool runs in any mode.** A proposal matching `allowedTools` or consuming a matching grant token is SM-approved. The security mode does not re-veto; the mode gate is bypassed. Guard hooks still run.
- **SM-deny → tool blocked in any mode.** An out-of-envelope proposal whose auto-issued `grantStageTool` returns `deny` / `defer` (or is headless auto-denied) is blocked. `yolo` does not override.
- **No SM attached → mode gate applies.** The mode gate is the fallback, not a co-equal. When an SM is attached, out-of-envelope proposals route through `grantStageTool` — **not** through `ask` / `yolo` / `allowlist`.
- **SM is orthogonal to commands.** Commands act on the orchestrator session; SM does not gate commands; commands do not gate SM. See [Command Model](../core/Command-Model).

The SM does not have a per-call "defer" verdict; there is no stage-author callback invoked per proposal. Its only levers are `allowedTools` at definition time and the interactor's response to the core-auto-issued `grantStageTool` interaction.

See [Security Modes](../security/Security-Modes) and [Tool Approvals](../security/Tool-Approvals).

---

## SM authority vs hook authority

The two surfaces are **orthogonal** and solve different problems:

| Surface | Owns | Granularity |
|---|---|---|
| SM (this contract) | Coarse workflow: which stage runs, which tools are allowed *in* that stage, whether to retry or fan out. | Stage-level. |
| Guard [hooks](Hooks) | Fine-grained per-call deny based on tool arguments, runtime state, or policy. | Per invocation. |

The SM declares `allowedTools` up front per stage. Argument-sensitive deny — "reject any `bash` call whose argv contains `rm -rf /`" — belongs in a guard hook, not in the SM. The SM contract does **not** replicate that surface.

---

## Capability requirements

Every SM contributes **`toolCalling: hard`** to the session's required capability set. The stage pipeline's completion channel — how a stage signals "done" — depends on strict tool calling the provider/model can emit deterministically and that core can parse. See [Stage Definitions — Completion channel semantics](Stage-Definitions#completion-channel-semantics) and [Capability Negotiation — Required capabilities](Capability-Negotiation#required-capabilities).

An SM may additionally contribute capabilities its stages rely on (e.g., `streaming` when hooks consume token-stream events). Capability checks fire:

- at session start, against the initial provider/model,
- on `/sm attach`,
- on `/model` or `/provider` switch while the SM is attached.

A failed check leaves the session on the previous provider/model with a diagnostic listing the missing capabilities.

---

## Configuration schema

Every SM's `configSchema` must accept:

| Field | Meaning |
|---|---|
| `enabled` | Whether this SM may be attached. |
| `autoAttach` | Whether to attach at session start if no other SM is specified. Only one SM per session may declare `autoAttach: true`. |

Plus SM-specific options (entry stage override, threshold values, workflow data).

---

## Lifecycle

| Phase | SM responsibilities |
|---|---|
| `init` | Validate config; load the stage registry from disk or code; verify stage definitions parse; verify `entryStage` resolves in the `stageRegistry`. A missing `entryStage` fails `init` — the SM cannot reach `Active`. Successor and `join` stage IDs produced at runtime by `Next()` are not checkable here; a `Next()`-returned ID that does not resolve surfaces as a `StageInitFailed` at the next stage's `Setup`. See [SM Stage Lifecycle § StageInitFailed](SM-Stage-Lifecycle#stageinitfailed--authoring-diagnostics-before-act). |
| `activate` | Engaged as an available SM in the session. **Does not become attached by activation alone.** |
| `attach` | Called when the SM becomes the attached SM. Restore state from its state slot or initialize entry state. On session resume, `attach` is ordered **after** state-slot delivery so the slot is already populated — see [Persistence and Recovery § Resume](../core/Persistence-and-Recovery#resume). |
| `detach` | Called when the SM loses attachment (user ran `/sm attach <other>` or session ends). Drain its state slot. |
| `deactivate` | Disengaged; cannot be attached. |
| `dispose` | Release resources. Idempotent. |

`attach` / `detach` are SM-specific lifecycle phases beyond the common [Extension Lifecycle](../core/Extension-Lifecycle). An SM may be attached once per session's lifetime or multiple times (swap back and forth between turns).

---

## Cardinality

Loaded: **unlimited**. Many SMs may live in the session as swappable workflow definitions.

Active: **one-attached**. At any moment zero or one SM is attached. `/sm attach <name>` between turns swaps the attached SM; `/sm detach` removes it entirely (session runs without SM authority).

Mid-turn swaps are **forbidden**. See [Cardinality and Activation](Cardinality-and-Activation).

---

## State slot

**Required.** Every SM declares a state slot. The slot typically holds:

- Current stage ID and pipeline position.
- Per-stage attempt counter (for retry policy).
- Workflow progress data (branch name, file under edit, last user decision).
- Any data that must survive a resume.

**Not stored** in the state slot:

- The in-flight stage execution's transcript or `ctx.attempts[]` — these are in-memory per execution and do not survive a crash.
- Resolved secrets (see [Secrets Hygiene](../security/Secrets-Hygiene)).

Slot version is independent of `contractVersion`. The SM owns migrations on slot version bumps. See [Extension State](Extension-State).

Critical: on resume, if the attached SM's slot cannot be migrated and the SM's `validationSeverity` is critical, the session fails to resume.

---

## Validation severity

**Conditional:**

| Situation | Severity |
|---|---|
| SM is the attached SM this session | **critical** — session cannot start without it. |
| SM is merely loaded | **optional** — failure skips with a warning. |

Config cannot relax an attached SM to optional.

---

## Discovery path

SMs live in a `sm/` folder under each [configuration scope](../runtime/Configuration-Scopes) layer:

| Layer | Location |
|---|---|
| Bundled | Ships with the package (may be none). |
| Global | `~/.stud/sm/…` |
| Project | `<cwd>/.stud/sm/…` |

A project SM typically colocates its stage-definition markdown files next to its code. The exact on-disk layout is an SM's implementation choice; the contract only requires the stage registry resolve to [Stage Definitions](Stage-Definitions).

Project-scoped SMs are the common case — a repo ships its own workflow.

---

## Ordering

SMs are **unordered**. There is no hook-like concept of "multiple SMs fire in order" — only one is attached.

---

## Reload behavior

`reloadBehavior: between-turns`. An SM cannot reload mid-turn; the pipeline controller must be stable for a stage execution's lifetime.

On reload between turns, the attached SM drains its state slot, the replacement's `attach` lifecycle runs, and core bumps the session-internal `revisionId` so subsequent events thread to the new SM identity. The reload itself surfaces via an `ExtensionsReloaded` audit event; the slim manifest does not record the reload.

---

## Cancellation

Stage executions follow **strict cancellation**:

- User-initiated cancel on the orchestrator session cancels all in-flight stage executions.
- Any stage failure aborts its siblings; the workflow ends; aborted stages do **not** run `Exit`.
- There is no finalizer phase in v1. Stage authors keep `Act` idempotent so a re-run after a crash does not double-apply side effects.

The full rules (including concurrency caps on parallel fan-out) are specified once in [Concurrency and Cancellation](../core/Concurrency-and-Cancellation).

---

## Interaction with core

An SM reads and writes only through the [Host API](../core/Host-API):

- `host.session.stateSlot(ownId)` — its own state slot (required).
- `host.events.subscribe(…)` — observe the orchestrator session.
- `host.audit` — every stage transition, gate outcome, and one-shot grant is audited.
- `host.interaction.request(…)` — an SM may drive the [Interaction Protocol](../core/Interaction-Protocol) through the orchestrator's interactor for kinds the SM category owns (e.g., `Confirm`, `Select`, `Ask`). `grantStageTool` is **not** SM-invocable: core auto-issues it when the LLM proposes a tool call that falls outside the current stage's `allowedTools`. The stage's only levers over grants are `allowedTools` at definition time and `Assert`'s view of `grants[]` after the fact.

An SM does not:

- Gate or be gated by commands.
- Read another extension's state slot.
- Bypass the event-bus projection rule.
- Replace the orchestrator's interactor with a stage-local one.

---

## Headless behavior

Headless (no-interactor) behavior for the orchestrator session, including how `allowedTools` and one-shot `grantStageTool` requests resolve without an interactor, is specified once in [Headless and Interactor](../runtime/Headless-and-Interactor).

---

## Security notes

- **SM authority is trusted code.** A malicious SM can declare `allowedTools` that include every dangerous tool. Project-scope trust (see [Project Trust](../security/Project-Trust)) is the guard.
- **SM decisions are audited, always.** Stage entry, gate outcomes, `grantStageTool` requests and responses, retry attempts, joins, and workflow exit all land in the [Audit Trail](../operations/Audit-Trail).
- **SM state slots may not store resolved secrets.** References to the env provider are the right shape; see [Secrets Hygiene](../security/Secrets-Hygiene).
- **SMs do not bypass LLM context isolation.** A stage definition's body is a system-prompt template and is subject to the same isolation rules — it cannot reach for secrets directly. See [LLM Context Isolation](../security/LLM-Context-Isolation).

---

## Related pages

- [SM Stage Lifecycle](SM-Stage-Lifecycle)
- [Stage Definitions](Stage-Definitions)
- [Stage Executions](../core/Stage-Executions)
- [Concurrency and Cancellation](../core/Concurrency-and-Cancellation)
- [Interaction Protocol](../core/Interaction-Protocol)
- [Command Model](../core/Command-Model)
- [Hooks contract](Hooks)
- [Security Modes](../security/Security-Modes)
- [Tool Approvals](../security/Tool-Approvals)
- [State Machine Workflow flow](../flows/State-Machine-Workflow)
- [Case study: Ralph](../case-studies/Ralph)
- [Case study: LLM vs SM Orchestration](../case-studies/LLM-vs-SM-Orchestration)

---

## Changelog

### 1.0.0 — initial

**Stage engine surface declared.**

TypeScript contract exports: `SMContract`, `StageDefinition`, `NextResult`, `StageContext`, `StageExecutionMode`, `StageId`, `GrantStageTool`, `GrantStageToolTuple`, `GrantStageToolVerdict`, `smConfigSchema`, `validateSMStages`.

Stage definition fields:

| Field | Type | Meaning |
|---|---|---|
| `id` | `StageId` (string) | Unique identifier within the SM's stage registry. |
| `body` | string | Markdown system-prompt template injected during Init. |
| `allowedTools?` | `ReadonlyArray<string>` | Narrows the tool manifest for this stage; absent means full tool set. |
| `turnCap` | number (>= 1) | Maximum continuation iterations before the stage ends with `capHit: true`. |
| `completionTool` | string | Tool name the LLM must call to signal stage completion. |
| `completionSchema` | JSONSchema | Validates the completion tool's arguments before handing off to Assert. |
| `next(ctx)` | `(ctx) => Promise<NextResult>` | Produces successor stages and execution mode after Exit. |

`NextResult` fields: `nextStages: ReadonlyArray<StageId>`, `execution: 'sequential' | 'parallel'`, `join?: StageId`.

Stage lifecycle sequence: **Setup → Init → CheckGate → Act → Assert → Exit → Next**.
Specified once in [SM Stage Lifecycle](SM-Stage-Lifecycle); sequential/parallel execution semantics in [Stage Executions](../core/Stage-Executions).

SM contract cardinality: `loadedCardinality: 'unlimited'`; `activeCardinality: 'one-attached'`. State slot required (non-null). Reload: `between-turns`.

Load-time invariants (enforced by `validateSMStages`): stages non-empty; stage IDs unique; `entryStage` resolves; every `turnCap >= 1`. Violation → `Validation/StageDefinitionInvalid`.

Config schema (`smConfigSchema`): `entry` (required, string — entry stage name or override), `enabled` (optional boolean), `autoAttach` (optional boolean).

Precedence invariants over the security-mode gate; orthogonality to commands and hooks preserved. First implementation.
