# Hooks

Hook extensions **attach to stages** of the message loop. They transform, observe, or block the work the stage performs.

> `contractVersion`: **1.0.0**

---

## Intent

Hooks are how an extension participates in a turn stage it did not itself own. A Context Provider picks what to contribute; a hook picks what to do with what the turn stage produced.

This page is the **normative** source for the hook shape, sub-kind semantics, firing mode, ordering, and SM orthogonality. [Hook Taxonomy](../core/Hook-Taxonomy) catalogs the stage × sub-kind matrix — which hook kinds are supported at which turn stage — and defers to this page for everything else. See also [Execution Model](../core/Execution-Model) for turn-stage ownership rules.

---

## Contract shape

```mermaid
classDiagram
    class HookContract {
        kind : "Hook"
        contractVersion : SemVer
        requiredCoreVersion : SemVerRange
        configSchema : JSONSchema
        loadedCardinality : unlimited
        activeCardinality : unlimited
        stateSlot : optional
        validationSeverity : conditional
        discoveryRules : DiscoveryRules
        reloadBehavior : between-turns
        attachment : StageAttachment
        subKind : transform | observer | guard
        firing : sync | async
        asyncTimeoutMs : number | null
    }
    class StageAttachment {
        stage : StageName
        position : pre | post
    }
    HookContract --> StageAttachment
```

A hook declares **one attachment**. An extension that wants to participate in two stages declares two hooks.

---

## Sub-kinds

A hook is one of three sub-kinds. The sub-kind determines what it can do.

| Sub-kind | Can mutate payload | Can vote | Fires if turn stage is blocked | Can be async |
|---|---|---|---|---|
| `transform` | **Yes**, in order | No | No | No |
| `observer` | No | No | No | **Yes** |
| `guard` | No | **Yes**, single deny blocks | No | No |

Mixing sub-kinds in a single hook declaration is not allowed. Observer hooks that attempt to mutate stage data are validation-rejected.

### `transform`

A transform hook receives the turn stage's payload and returns a new payload. Transforms within a turn stage run in **ordering-manifest order**; each transform sees the previous transform's output.

Transforms are synchronous from the loop's perspective. Async work is allowed; the loop awaits each transform before the next begins. Transforms are always sync-firing — the turn stage cannot proceed until the transform completes.

A transform may **not**:

- Produce no output (use a guard to block).
- Publish authoritative events to change control flow (use a guard, the SM, or an interaction request).
- Read env/settings values and splice them into payloads routed to the LLM. See [LLM Context Isolation](../security/LLM-Context-Isolation).

### `observer`

An observer fires and returns. It sees the turn stage's payload but cannot change it and cannot vote. Observers within a turn stage run concurrently with each other.

An observer may:

- Publish events on the [event bus](../core/Event-Bus).
- Append to its own state slot (see [Extension State](Extension-State)).
- Write to a [Logger](Loggers) sink.

An observer may **not**:

- Mutate shared session state. Use a [Command](../core/Command-Model) for that.
- Block the loop for user input. Use an interaction request from a tool or the SM.

An observer may declare `firing: async`. Core dispatches it on a detached task and the turn stage does not await. Async observers carry `asyncTimeoutMs` and audit `HookAsyncFailed` / `HookAsyncTimedOut` on failure. The full rules are in the [Firing mode](#firing-mode) section below.

### `guard`

A guard returns `approve` or `deny`. Guards within a turn stage run in ordering-manifest order and short-circuit on first deny. A denied turn stage does not run its body and does not run its post hooks.

A guard may **not**:

- Mutate payload (use a transform).
- Emit side effects beyond the audit event of its decision (this is by design — guards should be cheap and pure).

Guards are always sync-firing — the turn stage body cannot proceed until the guard's vote is in.

Guards are cheap and pure for a reason: they are the last line of defense between the loop and something that should not happen. Expensive or stateful gating belongs in an SM stage (workflow-level) or a Command.

---

## Firing mode

Every hook declares a firing mode. **Async firing is an observer-only affordance.** The constraints precede the affordance on purpose — async is not an escape hatch.

| `firing` \ `subKind` | `transform` | `observer` | `guard` |
|---|---|---|---|
| `sync` (default) | Allowed | Allowed | Allowed |
| `async` | **Rejected** — validation-pipeline error, severity `critical` | Allowed | **Rejected** — validation-pipeline error, severity `critical` |

Transforms must complete before the next transform or the stage body runs. Guards must return a vote before the stage body decides. Neither is compatible with async firing.

Async-observer rules:

- **Attachment.** Valid at both `pre` and `post` positions. Async-ness governs whether the stage awaits, not when the hook starts.
- **Execution.** Core schedules the observer on a detached task. The stage continues without awaiting.
- **Timeout.** An async hook must declare `asyncTimeoutMs`. Core cancels the task when the timeout elapses. The value is bounded and configurable per hook.
- **Cancellation.** Turn-level cancellation (`host.cancel.turn`) propagates to outstanding async observers. Session-close awaits a bounded draining window, then hard-cancels anything remaining.
- **Failure handling.** An async observer's error never affects the turn. Core audits `HookAsyncFailed` with the extension ID, stage, correlation ID, and error class. An error budget may be enforced per hook; repeated failures deactivate the hook.
- **Ordering.** Async observers do not participate in the ordering manifest for their stage/position slot. Ordering applies only to hooks the stage awaits. Async observers fire in registration order.
- **Capabilities.** Async observers may do everything a sync observer may do — publish events, write to their own state slot, write to a Logger sink. They may **not** publish authoritative events that gate control flow, read another extension's state slot, or drive the [Interaction Protocol](../core/Interaction-Protocol).

---

## Configuration schema

Every hook's `configSchema` must accept:

| Field | Meaning |
|---|---|
| `enabled` | Whether the hook is active this session. |
| `severity` | `critical` or `optional` (see validation severity below). |

Plus any hook-specific options.

---

## Lifecycle

| Phase | Hook responsibilities |
|---|---|
| `init` | Validate config; claim any resources. |
| `activate` | Register attachment with the stage; announce via the event bus. |
| `deactivate` | Finish any in-flight invocations; refuse new firings. |
| `dispose` | Release resources. Idempotent. |

Sync hooks fire inline within the stage; the stage awaits each. A slow sync hook blocks its stage. Async hooks — observer-only — fire on a detached task; the stage does not await. See [Firing mode](#firing-mode) for the full rules.

---

## Cardinality

Loaded: **unlimited**. Many hooks may be loaded.

Active: **unlimited**. Every loaded hook participates. The [ordering manifest](#ordering) fixes the order in which same-stage same-position hooks fire.

---

## State slot

Optional. Typical uses:

- Debounce counters for observer hooks that fire often.
- Window aggregates (rolling counts, last-seen timestamps).
- Guard-hook decision caches.

See [Extension State](Extension-State).

---

## Validation severity

**Conditional.** A `guard` hook attached to a critical stage (e.g., `TOOL_CALL` pre-guard) is **critical by default** — its failure to load would silently weaken the session's security posture, so hard-fail is the safe behavior. An `observer` or `transform` hook on a non-critical stage is **optional by default**.

Config may escalate an optional hook to critical; config may never demote a critical-by-default guard to optional.

---

## Discovery path

Hooks live in a `hooks/` folder under each [configuration scope](../runtime/Configuration-Scopes) layer, organized by stage:

| Layer | Location |
|---|---|
| Bundled | Ships with the package. |
| Global | `~/.stud/hooks/<stage>/…` |
| Project | `<cwd>/.stud/hooks/<stage>/…` |

---

## Ordering

Hooks are an **ordered** category. Each `<turn-stage>/<position>` folder carries an ordering manifest that fixes the firing order for that slot. The layering mechanics — how bundled/global/project combine, what emits the `OrderingRewrite` warning event, and why a project reorder is a control-plane action — are specified once in [Extension Discovery — the ordering manifest](../runtime/Extension-Discovery#the-ordering-manifest) and [Configuration Scopes](../runtime/Configuration-Scopes). Trusting a project implicitly trusts any ordering it ships; see [Project Trust](../security/Project-Trust).

---

## Reload behavior

`reloadBehavior: between-turns`. Hooks reload only between turns. Changing hook order mid-turn would make stage output depend on when the reload landed — that is not a property the architecture permits.

---

## Interaction with core

A hook reads and writes only through the [Host API](../core/Host-API):

- `host.events` for emission.
- `host.audit` for durable records (guard decisions **must** audit). Core itself audits `HookAsyncFailed` and `HookAsyncTimedOut` for async observers; the hook does not author these events.
- `host.cancel.turn` — hooks observe but do not trigger turn cancellation directly. Turn cancellation propagates to outstanding async observers.
- `host.session.stateSlot(extId)` for their own slot.

A hook may not:

- Call a tool directly (tools are invoked by the message loop, gated by SM and mode).
- Drive the [Interaction Protocol](../core/Interaction-Protocol) (interactive approvals belong to SM, mode, or explicitly-prompting tools).
- Read another extension's state slot.

---

## Orthogonality with State Machines

Hooks and SMs solve different problems and run on different surfaces:

- **The SM owns coarse workflow.** Which stage runs, which tools that stage allows, whether to retry or fan out. The SM's gate at a tool call is "is this tool in the current stage's `allowedTools`, or covered by an active one-shot grant?" — coarse and declarative.
- **Guard hooks own per-call argument-sensitive policy.** "Reject any `Bash` call whose argv contains `rm -rf`" is a guard, not an SM concern.
- **Precedence.** On a tool call: stage-level SM policy resolves first ([SM precedence](State-Machines#precedence-invariants)). If it approves or the mode gate fills in, guard hooks run next; a guard deny blocks the tool independently. If guards approve, the turn stage body runs and post hooks fire on the result.

See [State Machines — SM authority vs hook authority](State-Machines#sm-authority-vs-hook-authority).

---

## Security notes

- **Guard hooks must audit every deny.** Silent blocking is unauditable and dangerous. `host.audit` is not optional in a guard hook's deny path.
- **Transform hooks must be deterministic.** A transform that depends on wall-clock or randomness breaks replay determinism; declare such hooks `observer` and emit an event instead.
- **Hooks do not bypass LLM context isolation.** A transform hook on `COMPOSE_REQUEST` that inlines env values is a violation of [LLM Context Isolation](../security/LLM-Context-Isolation). Env surfacing to the LLM must go through a Context Provider with a declared capability.
- **Sync observers are not free.** They still block the stage. Heavy sync-observer work belongs behind a Logger sink or an async observer, not inside the sync body.
- **Async observers inherit the same constraints as sync observers.** Non-blocking is not more permissive. Env / Interaction Protocol / context-isolation rules apply identically. The detached task does not widen capability.

---

## Related pages

- [Hook Taxonomy](../core/Hook-Taxonomy)
- [Execution Model](../core/Execution-Model)
- [Message Loop](../core/Message-Loop)
- [State Machines](State-Machines)
- [Configuration Scopes](../runtime/Configuration-Scopes)
- [Hook Interception flow](../flows/Hook-Interception)

---

## Changelog

### 1.0.0 — initial
- Hook contract as documented above. Three sub-kinds (transform, observer, guard); one attachment per hook; ordering via ordering-manifest.
