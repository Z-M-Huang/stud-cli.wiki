# Default Chat

The simplest end-to-end flow: user types, model answers, no SM, no tools called. Baseline mental model for the message loop.

---

## Setup

- Default TUI as the active interactor and event subscriber.
- No SM attached.
- Security mode: `ask` (default).
- Bundled tools active but not invoked in this flow.
- Bundled Context Providers active; they may contribute.

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant TUI as Default TUI
    participant Core
    participant CPs as Context Providers
    participant Hooks as pre/post hooks
    participant Provider as active Provider
    User->>TUI: type 'what is a state machine?'
    TUI->>Core: user input
    Core->>Core: RECEIVE_INPUT
    Core->>Hooks: pre-RECEIVE_INPUT
    Hooks-->>Core: pass
    Core->>Hooks: post-RECEIVE_INPUT
    Hooks-->>Core: pass
    Core->>Core: COMPOSE_REQUEST
    Core->>CPs: onAssemble
    CPs-->>Core: contributions
    Core->>Hooks: pre/post COMPOSE_REQUEST
    Core->>Provider: SEND_REQUEST
    Provider-->>Core: token stream
    Core->>TUI: ProviderTokensStreamed (each chunk)
    TUI->>User: render text
    Provider-->>Core: ProviderRequestCompleted
    Core->>Core: RENDER
    Core->>Hooks: pre/post RENDER
    Core->>Core: SessionTurnEnd
    Core->>TUI: turn complete
```

---

## What's happening at each stage

| Stage | Role |
|---|---|
| RECEIVE_INPUT | Core normalizes user input. |
| COMPOSE_REQUEST | Core builds the request with history + system + tools + Context Provider contributions. |
| SEND_REQUEST | Adapter sends to the provider. |
| STREAM_RESPONSE | Streams tokens back; TUI renders live. |
| TOOL_CALL | Not invoked here. |
| RENDER | Final formatting / post-response hooks. |

See [Message Loop](../core/Message-Loop).

---

## What doesn't happen

- No tool call → no SM-level tool-gate, no mode gate, no guard hooks for tools.
- No interaction request → interactor is idle after input.
- No compaction → context well below threshold.
- No provider retry → assume 200-OK stream.

---

## Observability

The event bus sees:

- `SessionTurnStart`
- `ProviderRequestStarted`
- `ProviderTokensStreamed` (many)
- `ProviderRequestCompleted`
- `SessionTurnEnd`

Audit for this turn is minimal — no approvals, no switches, no trust decisions. Just the turn lifecycle. See [Audit Trail](../operations/Audit-Trail).

---

## Persistence

The Session Store snapshots at turn end. The turn is now durable; crash recovery would resume cleanly with this exchange in history. See [Persistence and Recovery](../core/Persistence-and-Recovery).

---

## Related pages

- [Message Loop](../core/Message-Loop)
- [Execution Model](../core/Execution-Model)
- [Context Assembly](../context/Context-Assembly)
- [Default TUI](../reference-extensions/ui/Default-TUI)
- [Tool-Call-Cycle](Tool-Call-Cycle)
