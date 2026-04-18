# Event and Command Ordering

How the event bus and the command dispatcher guarantee — and do not guarantee — ordering, and why the two surfaces are strictly distinct.

---

## Two surfaces, distinct jobs

```mermaid
flowchart LR
    Producer[producer] --> Bus[event bus]
    Bus --> S1[subscriber 1]
    Bus --> S2[subscriber 2]
    Producer2[producer] --> Disp[command dispatcher]
    Disp --> Handler[command handler]
```

| Surface | Direction | Job |
|---|---|---|
| [Event Bus](Event-Bus) | Core → subscribers | Projection. Lossy. Asynchronous. |
| [Command Model](Command-Model) | UI / script → core | Control. Durable. Synchronous. |

Events describe; commands decide. Mixing them is a source of confusing contradictions, so the wiki treats them as separate subjects.

---

## Event ordering guarantees

**Total order per session.** Every event carries a monotonically increasing per-session sequence number. Subscribers observe events in that order.

**Causality preserved.** For the same `correlationId`, a `Started` event precedes its `Succeeded` / `Failed` / `Cancelled`.

**Stage ordering.** Events within a stage fire before events of the subsequent stage for the same turn.

**Hook ordering.** Hooks on the same stage × position fire in the [ordering manifest](../runtime/Extension-Discovery#the-ordering-manifest) order; their `HookFired` events reflect that order.

**What the bus does not guarantee:**

- No cross-subscriber synchronization. Subscriber A may still be on event 5 while subscriber B has processed event 10.
- No reliable delivery per subscriber. Overflow drops with a `SubscriberOverflow` event.
- No reverse-direction flow. A subscriber cannot cause an event to be reordered or replayed by reacting to it.

---

## Command ordering guarantees

Commands are dispatched **serially per session**. Two commands submitted at the same instant line up in arrival order; the second waits for the first to complete.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Disp as Dispatcher
    participant Hnd as Handler
    User->>Disp: /provider openai
    Disp->>Hnd: execute
    Hnd-->>Disp: done
    Disp-->>User: ack
    User->>Disp: /model gpt-5.4
    Disp->>Hnd: execute
    Hnd-->>Disp: done
    Disp-->>User: ack
```

Within a command handler, events may fire (e.g., `CapabilityNegotiated`), and those events interleave with events from any concurrent turn — but commands themselves do not interleave with other commands in the same session.

**Concurrency with turns.** Commands are orthogonal to the main turn (see [Command Model](Command-Model)). A command that mutates state the turn depends on — e.g., `/model`, `/reload`, `/provider`, `/sm attach` — defers its effect until the current turn completes. Read-only commands — e.g., `/tools`, `/save`, `/status` — execute immediately. The command contract does not expose a tunable "turn-safe" flag; this classification is a property of each bundled command.

---

## The authoritative rule

Authority flows through three synchronous, durable surfaces:

- [Interaction Protocol](Interaction-Protocol) — user answers a typed request; core blocks on the answer.
- [Command Model](Command-Model) — user invokes a named action; core blocks on completion.
- [State Machines](../contracts/State-Machines) — the attached SM's stage pipeline steps (`Act`, `Assert`, `Next`) are evaluated synchronously at their stage anchor.

Any other path — especially event-arrival timing — is **non-authoritative**. An extension that derives control from event timing is non-conformant. See [Event Bus](Event-Bus).

---

## Cross-session ordering

No guarantee. Two sessions running concurrently in the same core have independent event sequences and independent command dispatchers. Cross-session ordering is the caller's responsibility (typically by design — sessions are meant to be independent).

---

## Resume and ordering

On resume, the event bus starts **fresh**. Past events are not replayed. Subscribers that need the session's historical record read the [Audit Trail](../operations/Audit-Trail), not the bus.

A resumed session's first turn emits new events — `SessionResumed` lands on the bus once, at resume time.

---

## Diagnostics and ordering

Validation diagnostics, deprecation warnings, and dependency diagnostics emit as events **during** the relevant phase (load, reload). Their order matches the validation or dependency-resolution order for the session.

Observability backfill — diagnostics for events that happened before a subscriber started — is not provided by the bus. Subscribers that need a full history read the audit trail.

---

## Related pages

- [Event Bus](Event-Bus)
- [Command Model](Command-Model)
- [Interaction Protocol](Interaction-Protocol)
- [State Machines](../contracts/State-Machines)
- [Audit Trail](../operations/Audit-Trail)
- [Execution Model](Execution-Model)
