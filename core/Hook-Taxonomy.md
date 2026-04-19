# Hook Taxonomy

The attachment points extensions use to intercept the [message loop](Message-Loop). This page is the **canonical hook-point inventory** for the runtime — every hook point an extension may attach to is listed below. If a hook point is not named here, it does not exist. Sub-kind semantics (what `transform`, `observer`, `guard` can do), firing-mode rules, ordering mechanics, and SM orthogonality are specified in [Hooks (contract)](../contracts/Hooks) — this page links rather than restates.

---

## Terminology

A **hook point** is a `(turn-stage, position)` pair. A hook attaches to exactly one hook point and declares a `subKind` (transform, observer, or guard). The matrix below enumerates every hook point and the sub-kinds it supports.

Hook-point slot names follow the pattern `<turn-stage>/<position>` (e.g., `COMPOSE_REQUEST/pre`). Extensions reference slots by this name in ordering manifests.

---

## Attachment points: pre and post per turn stage

Every turn stage has two attachment points: `pre` (before the turn-stage body) and `post` (after).

```mermaid
flowchart LR
    Prev[previous turn stage] --> PreGuards[pre guards]
    PreGuards -->|approved| PreTransforms[pre transforms]
    PreTransforms --> Body[turn-stage body]
    Body --> PostTransforms[post transforms]
    PostTransforms --> PostObservers[post observers]
    PostObservers --> Next[next turn stage]
    PreGuards -->|denied| Blocked[turn stage blocked]
    PreGuards --> PreObservers[pre observers]
```

Observers at the pre point fire regardless of guard outcome (so you can observe "this was denied"). Observers at the post point fire only after the body completes. For the three sub-kinds' capabilities, see [Hooks — Sub-kinds](../contracts/Hooks#sub-kinds).

---

## Canonical hook points

The runtime exposes exactly the hook points named below. There are six turn stages, each with `pre` and `post` positions — twelve hook-point slots total. The matrix names each slot and declares which sub-kinds are valid there.

| Slot | `transform` | `guard` | `observer` | Notes |
|---|---|---|---|---|
| `RECEIVE_INPUT/pre` | Supported | Supported | Supported | Input from user or resume-queue is visible; transforms may normalize. |
| `RECEIVE_INPUT/post` | Supported | — | Supported | Post-normalization view of accepted input. Guards would fire too late to be meaningful. |
| `COMPOSE_REQUEST/pre` | Supported | Supported | Supported | Before Context Providers contribute. Transforms here reshape user input before assembly. |
| `COMPOSE_REQUEST/post` | Supported | — | Supported | Assembled request visible; transforms may strip or rewrite. |
| `SEND_REQUEST/pre` | Supported — **rare** | Supported | Supported | Last chance to intervene before wire send. Transforms are discouraged; prefer `COMPOSE_REQUEST/post`. |
| `SEND_REQUEST/post` | — | — | Supported | Wire send issued. Observer-only; nothing to transform, nothing to vote on post-send. |
| `STREAM_RESPONSE/pre` | Supported — **per-token**; proposed | Supported — **rare** | Supported | Streaming deltas. Per-token transforms are a proposed surface — subject to kernel refinement. |
| `STREAM_RESPONSE/post` | — | — | Supported | Stream complete. Final assistant message assembled. |
| `TOOL_CALL/pre` | Supported — **per-call, args-only** | Supported — **per-call** | Supported — **per-call** | The primary policy hook point. Transforms see args; guards vote; observers record. |
| `TOOL_CALL/post` | Supported — **per-call, result** | — | Supported — **per-call** | Transforms may rewrite the tool result; observers audit the outcome. Guards would fire after the side effect. |
| `RENDER/pre` | Supported | — | Supported | Pre-render transforms of the user-facing message. |
| `RENDER/post` | — | — | Supported | After the UI sees the rendered output. |

Legend:

- **"Supported"** — the sub-kind is a valid declaration at this slot.
- **"—"** — invalid; attaching a hook with that sub-kind here fails the [validation pipeline](../contracts/Validation-Pipeline) with `HookInvalidAttachment`.
- **"rare"** — allowed but discouraged; prefer an earlier slot.
- **"proposed"** — surface subject to refinement until the implementation kernel lands. Non-stable.
- **"per-call"** — the hook fires once per tool invocation within the turn stage, not once per turn.
- **"per-token"** — the hook fires once per streaming delta.

Any combination not named above does not exist. There is no `CLEANUP/post`, no `LLM_RESPONSE/mid`, no `COMMAND_DISPATCH/pre`.

---

## Per-slot ordering

Within a single slot, multiple hooks fire in a **deterministic order** fixed by the [ordering manifest](../runtime/Extension-Discovery#the-ordering-manifest). Sub-kinds interleave inside the slot:

```mermaid
flowchart TD
    Slot["slot: e.g., TOOL_CALL/pre"] --> Guards[guards fire in manifest order]
    Guards -->|any deny| Deny["short-circuit: body blocked"]
    Guards -->|all approve| Transforms[transforms fire in manifest order]
    Transforms --> SyncObs[sync observers fire in manifest order]
    SyncObs --> Async[async observers dispatched<br/>in registration order,<br/>not awaited]
    Async --> Body[turn-stage body runs]
    Deny --> PreObs[pre observers still fire<br/>for the deny event]
    PreObs --> Audit["audit record: blocked"]
```

Rules visible in the flow:

1. **Guards vote first.** A single deny short-circuits the remainder of the slot's transforms and sync-observers.
2. **Transforms run after guards approve**, in manifest order. Each sees the prior transform's output.
3. **Sync observers run after transforms**, in manifest order. They cannot mutate.
4. **Async observers dispatch last and are not awaited.** They fire in registration order because they do not participate in the ordering manifest — see [Hooks § Firing mode](../contracts/Hooks#firing-mode).
5. **Pre observers still see a denied turn stage.** A guard deny does not cancel pre-slot observers — observability of "this was blocked" is the point.

The ordering manifest is per-slot (`TOOL_CALL/pre` has its own manifest; `COMPOSE_REQUEST/post` has its own). A project-scope manifest that rewrites bundled or global order emits `OrderingRewrite` and is a [control-plane action](../runtime/Extension-Discovery#the-ordering-manifest).

---

## Hook vs. SM, hook vs. command

Both orthogonality rules live in the Hooks contract:

- SM authority vs hook authority (for gated tool calls: stage `allowedTools` / grant-token consumption runs first, then guards, then body, then post hooks; for other turn stages: guards → body → post hooks, SM does not vote per turn stage) is specified in [Hooks — Orthogonality with State Machines](../contracts/Hooks#orthogonality-with-state-machines) and [State Machines — SM authority vs hook authority](../contracts/State-Machines#sm-authority-vs-hook-authority).
- Hooks sit inside a turn; [Commands](Command-Model) are outside it. A hook cannot drive the [Interaction Protocol](Interaction-Protocol); interactive approvals belong to SM stages, the mode gate, or explicitly-prompting tools.

---

## Ordering

Hook ordering within a `<turn-stage>/<position>` slot is fixed by the [ordering manifest](../runtime/Extension-Discovery#the-ordering-manifest). A project-scope ordering manifest that rewrites order emits a warning event and is a control-plane action — the mechanics live in [Extension Discovery](../runtime/Extension-Discovery) and [Hooks — Ordering](../contracts/Hooks#ordering).

---

## What hooks are not

- **Not a sandbox.** Hooks run in-process with full runtime capabilities in v1. See [Extension Isolation](../security/Extension-Isolation).
- **Not an authority mechanism.** Authority over the workflow belongs to the SM. Hooks intercept; they do not rule.
- **Not a channel for smuggling control flow through events.** Events are projection. See [Event Bus](Event-Bus).
- **Not a substitute for a Context Provider.** If an extension needs to feed data into the LLM request, it uses the [Context Providers contract](../contracts/Context-Providers), not a transform on `COMPOSE_REQUEST`.

---

## Related pages

- [Hooks (contract)](../contracts/Hooks)
- [Message Loop](Message-Loop)
- [Execution Model](Execution-Model)
- [Extension Discovery](../runtime/Extension-Discovery)
- [State Machines (contract)](../contracts/State-Machines)
