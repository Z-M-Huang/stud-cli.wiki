# Hook Taxonomy

The attachment points extensions use to intercept the [message loop](Message-Loop). This page catalogs the stage × sub-kind matrix and the attachment-point layout. Sub-kind semantics (what `transform`, `observer`, `guard` can do), firing-mode rules, ordering, and SM orthogonality are specified in [Hooks (contract)](../contracts/Hooks) — this page links rather than restates.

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

## Stage × sub-kind matrix

The table below lists the **currently supported** attachment combinations. Individual hook points marked "proposed" are not stable; they will be specified concretely when the kernel exists. This matrix is the catalog surface — specific hook-point names are not.

| Turn stage | `pre` transform | `pre` guard | `pre` observer | `post` transform | `post` observer |
|---|---|---|---|---|---|
| `RECEIVE_INPUT` | Supported | Supported | Supported | Supported | Supported |
| `COMPOSE_REQUEST` | Supported | Supported | Supported | Supported | Supported |
| `SEND_REQUEST` | Supported — **rare** | Supported | Supported | — | Supported |
| `STREAM_RESPONSE` | Supported — **per-token**; proposed | Supported — **rare** | Supported | — | Supported |
| `TOOL_CALL` | Supported — **per-call, args-only** | Supported — **per-call** | Supported — **per-call** | Supported — **per-call, result** | Supported — **per-call** |
| `RENDER` | Supported | — | Supported | — | Supported |

Notes:

- "Supported" means the kind is allowed at that point.
- "—" means not supported; attaching a hook here is a validation error.
- "proposed" means the attachment point is under specification and subject to change until the kernel lands.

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
