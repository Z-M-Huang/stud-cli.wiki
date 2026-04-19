# Reload Mid-Turn

A `/reload` command issued while a turn is in-flight. The reload defers to the turn boundary and takes effect on the next turn.

---

## Setup

- Session is mid-turn: the LLM is streaming tokens; a tool call is pending.
- The user edits a project-scope extension file and runs `/reload`.
- Some extensions declare `reloadBehavior: in-turn` (loggers, the default TUI); others declare `between-turns` (hooks, context providers).

See [Extension Reloading](../runtime/Extension-Reloading) for the contract.

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant UI as TUI
    participant Core as message loop
    participant Log as logger<br/>(in-turn reloadable)
    participant Hook as hook<br/>(between-turns)

    Note over Core: turn T in progress
    User->>UI: /reload
    UI->>Core: reload command
    Core->>Core: diff extension set
    Core->>Log: reload immediately<br/>(in-turn safe)
    Log-->>Core: attached fresh
    Core->>Core: queue hook reload<br/>for turn boundary
    Core->>Core: turn T continues<br/>with old hook set
    Core->>Core: SessionTurnEnd (T)
    Core->>Hook: detach old, attach new
    Hook-->>Core: reload complete
    Core->>UI: reload-applied diagnostic
    Core->>Core: turn T+1 begins<br/>with new hook set
```

---

## Outcomes per reload-behavior

| `reloadBehavior` | Effect of mid-turn `/reload` | When change is visible |
|---|---|---|
| `in-turn` | Applied immediately. | Next record / next render. |
| `between-turns` | Queued. | At the next `SessionTurnEnd`. |

A `between-turns` extension that was edited mid-turn continues to run with its pre-edit definition for the current turn. This is an explicit architectural simplification — a mid-turn swap of a hook ordering or a CP contribution would change the turn's output in ways that depend on when the reload landed, and that is not a property the architecture permits. See [Hooks § Reload behavior](../contracts/Hooks#reload-behavior) and [Context Providers § Reload behavior](../contracts/Context-Providers#reload-behavior).

---

## Cancellation not implied

`/reload` is **not** a turn-cancellation signal. A user who wants to cancel the turn issues Ctrl-C. `/reload` alone just changes the extension set for the **next** turn.

See [Concurrency and Cancellation § Cancellation scopes](../core/Concurrency-and-Cancellation#cancellation-scopes).

---

## What `/reload` does not do

- **It does not clear message history.** That is a different command. See [Built-ins](../reference-extensions/commands/Built-ins).
- **It does not re-run [First Run](First-Run).** Extension config changes go through normal load + validate + activate, not first-run auth flows.
- **It does not change the attached SM.** Changing the SM is `/sm <name>` (detach + attach), not `/reload`. See [State Machines § Lifecycle](../contracts/State-Machines#lifecycle).
- **It does not bypass project trust.** A newly-edited project-scope extension that lands in a trusted project does not re-prompt. See [Project Trust](../security/Project-Trust).

---

## Failure modes

| Condition | Behavior |
|---|---|
| New extension fails validation | Reload rejected; old set remains active; diagnostic to the user. |
| New extension's `contractVersion` is incompatible | Same — reload rejected with a drift diagnostic per [Versioning and Compatibility](../contracts/Versioning-and-Compatibility). |
| Reload removes a hook that is currently firing mid-turn | That hook completes per its pre-edit definition; the removal lands at turn boundary. |
| Reload changes the default provider mid-turn | Provider is `reloadBehavior: between-turns`; the current turn finishes on the old provider. The replacement takes effect on the next turn. |
| Provider reload would drop a session-required capability | Reload **rejected** per [Providers § Reload behavior](../contracts/Providers#reload-behavior). The old provider stays active; the user sees a `ReloadRejected / CapabilityWouldDrop` diagnostic. |

---

## Audit

| Event | Emitted |
|---|---|
| `ReloadRequested` | When the command arrives. |
| `ReloadDeferred` | For each between-turns extension queued. |
| `ReloadApplied` | When the queued reloads complete at turn boundary. |
| `ReloadRejected` | If validation fails. |

---

## Related pages

- [Extension Reloading](../runtime/Extension-Reloading)
- [Hooks § Reload behavior](../contracts/Hooks#reload-behavior)
- [Context Providers § Reload behavior](../contracts/Context-Providers#reload-behavior)
- [Loggers § Reload behavior](../contracts/Loggers#reload-behavior)
- [Concurrency and Cancellation](../core/Concurrency-and-Cancellation)
- [Built-ins](../reference-extensions/commands/Built-ins)
