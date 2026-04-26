# Interaction Protocol

> `contractVersion`: **1.0.0**

The typed request/response channel between core and the active UI **interactor**. Used for ask-user, approval, and auth/device-code flows. Sits next to the [event bus](Event-Bus) but is a different shape.

---

## Why two channels

stud-cli splits cross-actor communication into two rails.

| Channel | Shape | Direction | Authority |
|---|---|---|---|
| [Event Bus](Event-Bus) | pub/sub | core → subscribers | **None** — projection only |
| **Interaction Protocol** | typed request → response | core ↔ active interactor | **Authoritative** — core blocks on the answer |

Events describe what happened. Interactions ask for a decision core needs before it can continue. Conflating them is how authority leaks into projection and UIs start to depend on event timing for correctness.

See [Event and Command Ordering](Event-and-Command-Ordering) for the wider ordering guarantees.

---

## Roles

```mermaid
classDiagram
    class Core {
        +requestInteraction(req) : Response
    }
    class UI {
        <<interface>>
    }
    class Subscriber {
        +onEvent(event)
    }
    class Interactor {
        +handle(req) : Response
    }
    UI <|.. Subscriber
    UI <|.. Interactor
    Core --> Interactor : fan-out requestInteraction
    Core --> Subscriber : publish events
```

A UI extension may implement either role or both.

- **Subscriber** — observes events. **Many** can coexist.
- **Interactor** — answers interaction requests. **Many** can be active concurrently (Q-9).

---

## Multiple interactors (Q-9)

Per Q-9, a session may have multiple active interactors concurrently. Each interactor receives the same prompt; the **first to respond wins** (race-to-answer). The remaining interactors dismiss their own dialogs on the broadcast `InteractionAnswered` event; late responses are rejected with a typed error.

**Per-interactor FIFO.** Each interactor serializes its own dialog queue: a single interactor will not see prompt N+1 until prompt N has been answered or cancelled at that interactor. **Cross-interactor resolution is race-to-answer**, not serialized — the prompt fans out concurrently and the first-completed wins.

**`InteractionAnswered` event.** Core emits this event on the event bus immediately after the winning response is accepted. Payload: `{ correlationId, status, value?, extId }` (the answering interactor's `extId` is included so observers can attribute the decision). It is a **core-emitted** event, not a subscriber-emitted one — interactors do not synthesize it themselves.

**`Session/InteractionAlreadyAnswered`.** The typed error a late-arriving interactor's response receives. Interactors must handle this gracefully: release any held UI state, dismiss the dialog, and treat the error as a normal race outcome. It is not a bug. The expected handler shape is "submit response → on `InteractionAlreadyAnswered`, dismiss the dialog and return; on any other error, propagate."

---

The headless behavior (no active interactor) lives in [Headless and Interactor](../runtime/Headless-and-Interactor).

---

## Request kinds

The protocol is typed. Core and the interactor share a fixed schema.

| Kind | Prompts for | Blocks stage | Notes |
|---|---|---|---|
| `Ask` | Free-form text from user | Yes | Used by the `Ask-User` [reference tool](../reference-extensions/tools/Ask-User) |
| `Approve` | Tool-call approval | Yes | Per-call; serialized in parallel batches |
| `Select` | Choice from a list | Yes | Used by commands that require disambiguation |
| `Auth.DeviceCode` | Auth flow completion | Yes | Provider or MCP server auth |
| `Auth.Password` | Password/secret | Yes | Enters the value via secure input; never logged |
| `Confirm` | Yes/no with default | Yes | Used by destructive operations |
| `grantStageTool` | One-shot tool grant inside an SM stage | Yes | Stage-scoped; see below |

Response payloads are typed per kind (approval has an `allowOnce` flag, `Select` has an `index`, etc.). The shapes are normative — extensions speak through the contracted shape and nothing else.

New request kinds are added via a minor contract bump. Removing a kind is a major bump. See [Versioning and Compatibility](../contracts/Versioning-and-Compatibility).

### `grantStageTool`

**Trigger.** Core auto-issues a `grantStageTool` request during stage `Act` when the LLM proposes a call to a tool that is neither in the stage's `allowedTools` nor covered by an already-active grant. The request is **not** an API the stage author invokes ad-hoc; it is the system's deterministic response to an out-of-envelope proposal. A proposal denied by `allowedTools` never reaches the security-mode gate or guard hooks until a matching grant has been issued.

**Binding to exact proposal identity.** A grant is bound to the specific proposal that triggered it — not to a `(stage, tool)` pair. Rebinding to a different invocation is rejected, so the LLM cannot launder one approval into subsequent calls with different arguments.

| Request field | Meaning |
|---|---|
| `stageExecutionId` | The stage execution's ID (unique per run, not shared across restarts). |
| `attempt` | The 0-based index of the current attempt in `ctx.attempts[]` (equal to `ctx.attempts.length - 1` for the duration of the attempt). |
| `proposalId` | The opaque ID core assigned to the LLM's specific tool-call proposal. |
| `tool` | The tool flat-name. |
| `argsDigest` | An **opaque, implementation-defined** deterministic digest of the raw proposed arguments. Core computes it from a canonicalized form of the proposal's arguments at mint time and compares by equality at consumption time (and only by equality). Stage authors, SMs, and extensions treat it as an equality-only blob — they may store, surface, or compare it, but must not parse it, reconstruct arguments from it, or rely on any specific algorithm or canonicalization. The wiki fixes only the equality semantic; the algorithm is a core implementation detail that may change without a contract bump. |
| `argsSummary` | A redacted, human-readable summary for the interactor to display. The raw args are held in core and used at call time; only the digest and summary cross the interaction boundary. |
| `reason` | Optional author-provided explanation attached to the proposal (via the stage's `Act` author-supplied reason logic, if any). Free-text. |

| Response field | Meaning |
|---|---|
| `outcome` | `approve`, `deny`, or `defer`. |
| `note` | Optional text the user can attach. Surfaces to `Assert` on the matching `ctx.attempts[i].grants[j]` entry (and on the top-level `grants` view for the current attempt). See [SM Stage Lifecycle — Assert](../contracts/SM-Stage-Lifecycle#assert). |

**Consumption semantics.**

- `approve` → core mints a single-use grant **token** bound to `{stageExecutionId, attempt, proposalId, tool, argsDigest}`. When the stage's next tool call matches all five, the token is consumed. Consuming the token is equivalent to an SM-approve decision: **the security-mode gate is bypassed**; guard hooks still run (guard-deny wins in any mode, per [Hooks](../contracts/Hooks)). A token whose `argsDigest` no longer matches at call time is rejected and the call is denied as if no grant existed.
- `deny` → the call is refused before the mode gate sees it. A `denied-tool-call` tool-call result is synthesized back to the LLM on the same transcript so `Act` can continue or terminate.
- `defer` → equivalent to `deny` for this proposal; the stage's `Assert` may still return `retry` (subject to `retryPolicy.maxAttempts`), and the LLM may re-propose on the next attempt. A deferred grant does not accumulate a pending-review queue — every attempt starts clean.

**Grant scope.** A minted token is single-use and scoped to the proposal it was issued for. It does not apply to sibling stages, **does not outlive the current attempt**, and does not survive a crash (stage state is ephemeral; see [Persistence and Recovery](Persistence-and-Recovery)). A retry (`Assert → retry`) starts the next attempt with a clean grant state — any out-of-envelope proposal the LLM makes in attempt `N+1` triggers a fresh `grantStageTool` request with a fresh `proposalId`, even if the arguments are identical. This is intentional: retries reflect a changed model state and the user's prior approval should not leak across that boundary.

**Why not SM-attached callbacks?** The SM contract does not expose a per-call author callback that could auto-approve proposals; per-call argument-sensitive policy lives in guard hooks (see [State Machines — SM authority vs hook authority](../contracts/State-Machines#sm-authority-vs-hook-authority)). `grantStageTool` is the sole channel that lets an interactor widen a stage's tool envelope for a single call.

The retry-persistence rule and headless fallback are specified in [Stage Executions](Stage-Executions#one-shot-tool-grants) and [Headless and Interactor](../runtime/Headless-and-Interactor#headless-behavior-per-interaction-kind).

---

## Core blocks; the first interactor to respond wins

```mermaid
sequenceDiagram
    autonumber
    participant Stage as Message loop stage
    participant Core
    participant Intx as Interaction protocol
    participant UI1 as Interactor A
    participant UI2 as Interactor B

    Stage->>Core: need decision (e.g., tool approval)
    Core->>Intx: Request(kind, payload, correlationId)
    Intx->>UI1: handle(request) [concurrent]
    Intx->>UI2: handle(request) [concurrent]
    UI1-->>Intx: Response(accepted, correlationId)
    Note over Intx: UI1 wins — broadcast InteractionAnswered
    Intx-->>Core: Response
    Core-->>Stage: continue / deny / etc.
    UI2-->>Intx: (late) Response
    Note over Intx: Session/InteractionAlreadyAnswered
```

Core does not time out by default. An [attached SM](../contracts/State-Machines) may impose a timeout through Host API cancellation. A cancelled interaction request completes with `cancelled`; each interactor should release its held UI state.

For the `InteractionAnswered` event payload and the `Session/InteractionAlreadyAnswered` error, see [§ Multiple interactors](#multiple-interactors) above — the canonical definition lives there to avoid drift.

---

## Headless and SM behavior

Interaction-request resolution when no interactor is attached — including the `grantStageTool` auto-deny rule — is specified in [Headless and Interactor](../runtime/Headless-and-Interactor#headless-behavior-per-interaction-kind). Parallel tool-call approvals serialize through the interactor in proposal order; see [Tool Approvals](../security/Tool-Approvals) for the full precedence stack.

---

## Correlation and observability

Every request carries a `correlationId` that matches the turn's correlation ID. Responses propagate it. [Audit Trail](../operations/Audit-Trail) records every interaction's request kind, correlation ID, outcome, and wall-clock times.

Secrets collected via `Auth.Password` or similar are **never** recorded in the audit trail as cleartext. See [Secrets Hygiene](../security/Secrets-Hygiene).

---

## What the protocol is not

- **Not an event bus.** Subscribers do not see interaction requests; interactors do not see projection events through this channel.
- **Not a general RPC.** Kinds are enumerated; extensions may not smuggle arbitrary request types.
- **Not extensible by arbitrary extensions.** Only core originates interaction requests. An extension that wants to ask the user uses a known kind (e.g., a tool uses `Ask`). New kinds go through contract bumps.
- **Not a sandbox.** Like everything else in v1, the active interactor runs in-process. See [Extension Isolation](../security/Extension-Isolation).

---

## Changelog

### 1.0.0 — initial

- Typed request/response channel between core and one or more active interactors; seven request kinds (`Ask`, `Approve`, `Select`, `Auth.DeviceCode`, `Auth.Password`, `Confirm`, `grantStageTool`); per-request correlation ID.
- **Multiple interactors may be active concurrently** (race-to-answer; first response wins; late responses receive `Session/InteractionAlreadyAnswered`).
- `InteractionAnswered` core event with payload `{ correlationId, status, value?, extId }` — `extId` attributes the winning interactor for audit.
- Per-interactor FIFO: each interactor serializes its own dialog queue; cross-interactor resolution is concurrent.
